# [RFC]: [SubMaster] 通过 VSegment 条带化实现单份内存副本的并行读写（中文审阅版）

> 本文是 [SubMaster 英文 RFC #68](https://github.com/LinQuickDev/Mooncake/issues/68) 的子 RFC。父 RFC 的中文审阅版见 [#69](https://github.com/LinQuickDev/Mooncake/issues/69)。本文与[子 RFC 英文稿](RFC-VSegment-Issue.md)的章节和图号一致，设计以英文稿为准。

### 提案概要

- **状态**　草案，拟提交 `kvcache-ai/Mooncake` 讨论。
- **范围**　说明 SubMaster 内的 VSegment 子模块如何将一份内存副本放置在多个 Mooncake Store 实例上，以及 C++ 客户端如何并行读写这份副本。
- **依赖**　分区归属、路由、请求准入、元数据复制和恢复沿用父 RFC 的设计。对外保留现有 Put 和 Get 接口。
- **评审重点**　副本如何分配，主节点返回哪些描述信息，条带如何映射到物理段，以及主节点交接时需要保留哪些状态。

## 1. 概述

分区的主节点负责决定每份副本的存放位置。借助 **VSegment**，主节点可以为一份副本分配一段连续的逻辑空间，底层的物理内存来自多台主机。客户端根据主节点返回的布局，并行传输这份副本的不同部分。

VSegment 是 SubMaster 的子模块。键所属的分区决定了哪个 SubMaster 有权分配空间、可从哪些已注册的 Segment 分配，以及备节点要恢复哪些分配记录。Transfer Engine 在客户端和各 Store 之间直接传输对象数据。

本提案首期仅涉及内存副本的条带化。条带化保留原有副本数，不增加冗余。其他存储介质、纠删码和故障修复不在本次设计范围内。

## 2. 动机

目前，Mooncake Store 将每份普通内存副本存放在一个物理段内。读写这份副本时，所有数据都由同一台存储主机收发。即使其他主机还有空闲带宽，这台主机的带宽仍可能成为大对象读写的瓶颈。

我们的目标是让一次 Put 或 Get 能够聚合多台存储主机的带宽，在不增加副本数的情况下缩短大对象的读写时间。

## 3. 术语

| 术语 | 本文中的含义 |
| --- | --- |
| 分区（Partition） | 父 RFC 定义的路由、归属和恢复单位。共有 1024 个分区。图中的 PT 512 表示分区 512。 |
| 主节点 / 备节点（owner / standby） | 主节点处理该分区的元数据请求。备节点回放该分区的 OpLog，维护可供接管的元数据。 |
| 物理段（Segment）/ 物理区间（extent） | Store 注册的一段物理内存称为 Segment。物理区间是其中的一段连续空间。 |
| 分区配额 | 控制面在各个 Segment 上划给一个分区、供该分区分配的物理区间。 |
| VSegment | 由一个分区管理的逻辑地址空间。它的布局按固定顺序记录一组等长的物理区间。 |
| 成员（member） | 布局中的一个物理区间。成员从零开始编号。示例中的成员 m0 占用 64 MiB。 |
| 条带（stripe） | 一段固定大小的逻辑空间，映射到某个成员内的一小段连续空间。一个 64 MiB 的成员可容纳 32 个 2 MiB 条带。 |
| 副本 / 传输片段 | 副本保存一份完整的值。读写 VSegment 时，每个传输片段都落在一个条带和一个本地缓冲区切片内。 |

## 4. 架构

### Mooncake Store 部署视图

![左侧为单活 Master 部署。右侧的 SubMaster 按分区管理 VSegment，Mooncake Store 客户端将传输请求拆分后交给 Transfer Engine。](vsegment-subrfc/deployment.zh-CN.png)

*图 1　沿用[父 RFC 的部署视图](https://github.com/LinQuickDev/Mooncake/issues/69)。右上方的 SubMaster 通过 VSegmentService 选择分区对应的 VSegmentManager。右下方的客户端通过 VSegmentTransferPlanner 按条带生成传输计划，再由 TransferSubmitter 向 Transfer Engine 提交请求。*

在 `submaster` 模式下，每个 `mooncake_master` 进程内都嵌入一个 CVM，由主 CVM 发布分区归属。图中 M1 是分区 512 的主节点，M3 是该分区的备节点。M3 同时可以担任其他分区的主节点。三个 Store 分别运行在三台主机上。

| 进程 | 模块和职责 |
| --- | --- |
| Mooncake Store 客户端 | `Client` 通过 `MasterClient` 获取元数据，`PartitionRouter` 在本地查找主节点。`VSegmentTransferPlanner` 生成传输计划，`TransferSubmitter` 将计划提交给 Transfer Engine。 |
| SubMaster M1 | `MasterService` 检查该分区能否处理请求。`VSegmentService` 找到分区 512 对应的 `VSegmentManager`，后者管理布局、成员预留和逻辑区间分配。 |
| SubMaster M3 | 回放分区 512 的对象和 VSegment 变更。完成父 RFC 规定的交接和就绪检查后，才能对外服务该分区。 |
| Store A、B、C | 注册各自的 Segment，通过 Transfer Engine 端点提供数据访问。控制面依据已注册的 Segment 划分各分区的配额。 |

### 请求的逻辑视图

![左侧从键经分区 512 的主节点 M1 定位到 VSegment 2 和三个物理段。右侧展示一个对象跨越的条带如何分布在 m0、m1、m2 上。](vsegment-subrfc/mapping-overview.zh-CN.png)

*图 2　左侧橙色区间是 VSegment 2 的三个成员。右侧按成员给对象跨越的条带着色。对象在逻辑上连续，数据分布在 A、B、C 三台主机上。*

1. 对默认租户，`CRC32C("kv-527")` 等于 `0x15816e00`，取低 10 位得到 `partition_id = 512`。其他租户的哈希输入为 `tenant_id + NUL + key`。
2. `MasterClient` 在本地路由表中查询分区 512 的主节点，向 M1 发送元数据 RPC。路由缓存命中时，这一步无需访问 etcd。
3. 写入时，M1 在分区 512 的 VSegment 中预留逻辑区间。读取时则查询已提交的副本。两种情况下，响应都包含副本位置和访问相应 Store 所需的布局。

## 5. 副本描述符与布局

两种放置方式都沿用 `Replica`。`ReplicaType::MEMORY` 的描述符直接指向物理区间，`ReplicaType::VSEGMENT` 的描述符标识 VSegment 内的一段逻辑区间。

**`VSegmentDescriptor` 和 `VSegmentLayoutEntry` 均保留 `partition_id`。** 描述符记录副本在哪个分区分配。主节点发生变化时，副本所属的分区及其存放位置可以保持不变。

| 结构 | 字段 | 用途 |
| --- | --- | --- |
| `Replica::Descriptor` 中的 `VSegmentDescriptor` | `partition_id`、`vsegment_id`、`logical_offset`、`length`、`operation_id` | 定位分区内的一份副本，并将本次写入与空间预留关联起来。 |
| `VSegmentLayoutEntry` | `partition_id`、`vsegment_id`、`stripe_size`、`logical_capacity`、`mapping_algorithm`、`checksum`、`members` | 描述同一 VSegment 内多个副本共用的映射关系。 |
| `VSegmentLayoutMember` | `segment_id`、`base_offset`、`length`、`endpoint`、`base_address` | 描述成员预留的物理区间，以及主节点解析出的当前访问信息。 |

图 2 用数字表示示例中的编号。C++ 描述符以字符串保存 `partition_id` 和 `vsegment_id`。批量响应中，每个 VSegment 的布局只需返回一次。客户端按 `vsegment_id` 找到布局，再核对布局和描述符中的 `partition_id`。布局缺失、分区不一致或布局校验失败时，客户端必须在提交传输前终止操作。VSegment 存续期间，成员顺序和物理区间固定。主节点从当前的 Segment 挂载视图中取得访问端点。

分区 `epoch` 用于判断写入权限。带路由上下文的接口按父 RFC 校验该字段。计算条带位置只需要布局和逻辑偏移，主节点身份和分区 epoch 均不参与计算。

## 6. 分区内的空间分配

### 创建 VSegment

主节点根据分区的 Segment 视图和配额确定可分配的物理区间。多个分区共享一个 Segment 时，划给不同分区的物理区间必须互不重叠。在本例中，分区 512 的管理器从 A、B、C 各预留一个 64 MiB 的物理区间。三个成员全部预留成功后，才发布 VSegment 2 的布局。任一预留失败，就释放本次创建过程中已经预留的区间。

分区 512 可以拥有多个 VSegment。收到写入请求时，管理器先在已有 VSegment 中寻找合适的逻辑空间。找不到时，可以在分区配额内按需创建新的 VSegment。写入分区 512 时不能使用划给分区 511 的物理区间，即使日后这两个分区由同一个 SubMaster 负责。

### 物理预留与逻辑可用空间

三个成员共提供 192 MiB 逻辑容量。假设创建 VSegment 2 时恰好用完分区配额中剩余的物理空间。若该 VSegment 的前 3 MiB 已占用，在 `[3, 13)` MiB 写入一份 10 MiB 的副本后，仍有 179 MiB 逻辑空间可用于后续写入。

安全回收这份副本后，可用逻辑空间恢复到 189 MiB，成员预留的物理区间仍然保留。即使 VSegment 变空，管理器也可以将它留待复用。只有 VSegment 退役后，成员占用的物理区间才归还所属分区。

## 7. 条带映射

[图 2](vsegment-subrfc/mapping-overview.zh-CN.png) 右上方的表格中，每一列代表一轮。将每列按 m0、m1、m2 的顺序从上到下展开，再从左到右依次连接各轮，就得到 VSegment 2 的逻辑空间。

以 2 MiB 条带为例，第一轮的条带 0、1、2 分别位于 m0、m1、m2。第二轮从条带 3 开始。它紧接在 m0 的条带 0 之后，成员内偏移为 2 MiB，逻辑偏移为 6 MiB。

设 `L` 为 VSegment 内的逻辑字节偏移，`S` 为条带大小，`N` 为成员数，`base[i]` 为成员 `i` 在所属物理段内的起始偏移。按轮转方式映射时，先确定条带编号和成员，再计算该字节在物理段内的位置。

```text
stripe        = floor(L / S)
member        = stripe mod N
memberOffset  = floor(stripe / N) * S + (L mod S)
segmentOffset = base[member] + memberOffset
```

## 8. Mooncake Store 中的 Put 和 Get

### 在主节点上预留空间

下列时序图以单副本写入为例，展示主要 C++ 模块之间的调用。示例假设主节点未命中布局缓存，图中省略了 RPC 封装层和部分参数。

```mermaid
sequenceDiagram
    participant C as Client::Put
    participant MC as MasterClient
    participant MS as MasterService (M1)
    participant VS as VSegmentService
    participant VM as VSegmentManager (PT 512)
    C->>MC: PutStart(kv-527)
    MC->>MC: PartitionRouter 查到分区 512 的主节点为 M1
    MC->>MS: PutStart
    MS->>MS: 检查分区归属与就绪状态
    MS->>VS: StartPutReplicasOwned
    VS->>VM: StartPut
    VM-->>VS: 在 VSegment 2 中预留逻辑区间
    VS-->>MS: VSegmentDescriptor
    MS->>VS: LoadView
    VS-->>MS: 分区 512 中 VSegment 2 的视图
    MS-->>MC: 包含布局的 PutStart 结果
    MC-->>C: 副本描述符与布局
```

此时对象数据尚未写入。主节点保留空间预留记录，读取方此时还看不到这份副本。

### 传输数据与完成写入

```mermaid
sequenceDiagram
    participant C as Client::Put
    participant P as VSegmentTransferPlanner
    participant S as TransferSubmitter
    participant T as Transfer Engine
    participant MC as MasterClient
    C->>P: Plan
    P->>P: 校验 partition_id 和布局
    alt 描述符或布局无效
        P-->>C: 在提交传输前返回错误
        C->>MC: PutRevoke
    else 传输计划有效
        P-->>C: 包含端点和偏移的传输片段
        C->>S: submitVSegment
        S->>T: submitTransfer
        S-->>C: TransferFuture
        Note over S,T: 并行写入物理段 1、2、3
        C->>C: 等待传输结果
        alt 全部片段传输成功
            C->>MC: PutEnd
        else 任一必需片段失败
            C->>MC: PutRevoke
        end
    end
```

`MasterClient` 将完成写入的 RPC 路由到主节点。`MasterService` 调用 `VSegmentService::CommitPutOwned` 或 `VSegmentService::AbortPutOwned` 提交或撤销预留。数据传输成功后，副本仍须经主节点提交才可见。传输失败时，部分写入的值不能对读取方可见。

### 读取副本

沿用第 6 节的例子，`kv-527` 的 10 MiB 副本从逻辑偏移 3 MiB 处开始，占用条带 1 的后 1 MiB、条带 2 到 5 的全部空间和条带 6 的前 1 MiB。一次 Get 可以并行从 A、B、C 分别读取 3 MiB、3 MiB 和 4 MiB。Put 使用相同的布局，传输方向相反。

`Client` 通过 `MasterClient::GetReplicaList` 取得已提交副本的描述符和布局。传输规划器在条带边界和本地缓冲区边界处拆分请求。`TransferSubmitter` 将读请求提交给 Transfer Engine。每个片段都有对应的缓冲区偏移，可以按任意顺序完成。全部必需片段到达后，客户端才能返回成功。如果某个必需成员不可用，且存在其他完整副本，客户端可改从该副本重试读取。

## 9. 分区主节点交接

假设 M3 从 M1 接管分区 512，期间各 Store 及其注册的内存均保持正常。分区 511 的归属不变。写屏障、旧主隔离、日志回放和路由发布沿用父 RFC 的流程。

| `kv-527` 的相关状态 | 交接前 | M3 就绪后 |
| --- | --- | --- |
| 元数据 RPC 目标 | M1 | M3 |
| 分区及其 epoch | 分区 512，`e` | 分区 512，更新的 epoch |
| 已提交副本 | VSegment 2，`[3, 13)` MiB | VSegment 2，`[3, 13)` MiB |
| 完整读取 `kv-527` | A · 3 MiB，B · 3 MiB，C · 4 MiB | A · 3 MiB，B · 3 MiB，C · 4 MiB |

M3 在恢复键的元数据时，一并恢复该分区的 VSegment 布局、成员预留和逻辑分配记录。确认底层 Segment 有效后，M3 可以返回原有的副本位置和当前的访问信息。此次交接无需搬迁对象数据。即使 M1 的提交或释放操作延迟到交接后才到达，也不能改变已移交的状态。

## 10. 故障、恢复与回收

分区 OpLog 和快照必须能将对象元数据和 VSegment 状态恢复到同一个一致性点。仅靠键索引，无法还原已经预留物理区间但尚未存放对象的空 VSegment。

| 事件 | 预期行为 |
| --- | --- |
| 路由过期或分区正在交接 | 按父 RFC 刷新路由或退避。若写入可能已经提交，先确认结果再决定是否重试。 |
| 进程重启或备节点接管 | 开放物理分配前先恢复成员预留。复用逻辑空间前，核对存活的逻辑区间和待完成的写入。无法确认的区间保持不可用。 |
| Store 失效或被替换 | 遵循 Store 隔离规则。相同端点名不足以确认原有 Segment 实例。若数据已经丢失，仅回放元数据无法恢复对象内容。 |
| 淘汰或写入失败 | 阻止后续访问旧位置。只有在途传输已完成或无法再触及该区间，空间才能复用。 |
| VSegment 退役 | 释放成员区间前，清理所有引用和预留。冷重置沿用父 RFC 的世代管理和回收规则。 |

### 故障影响范围

如果把 `kv-527` 的整份副本放在 A 上，完整读取只依赖 A。图 2 中该副本的条带分布在 A、B、C 上，任意一台主机不可用，客户端就无法从这份副本读出完整的值。

![仅主机 A 不可用时，普通放置下有 100 个对象无法完整读取，条带化后 300 个对象均无法完整读取。](vsegment-subrfc/failure-blast-radius.zh-CN.png)

*图 3　每行以一个对象为例，展示该组 100 个对象的放置方式。右侧的多个 VSegment 使用相同的三台主机。每份 6 MiB 副本恰好占一轮，共三个 2 MiB 条带。*

两种放置方式下，A 都存放了 600 MiB 数据。A 不可用时，左侧有 100 个对象无法完整读取，右侧有 300 个。具体比例取决于各 VSegment 使用的主机组合和每份副本跨越的条带。

**配额策略与故障域。** 分区 511 和 512 即使使用同一物理段内互不重叠的区间，该段失效也可能同时影响两个分区。控制面可以在划分配额时，将整个物理段划给分区 512 独占。若仅该段失效，影响就限于分区 512，代价是其他分区无法使用该段的空闲容量。若要限制整机故障波及的分区数，划分配额时还需一并考虑这台主机上的所有物理段。

让不同的 VSegment 使用不同的主机组合，可以减少共同依赖某台主机的对象数。同一对象的多份副本即使放在不同的 VSegment 上，也可能依赖同一台主机。例如，两份副本的条带分别分布在 A、B、C 和 A、D、E 上，A 故障时，两份副本都无法完整读取。

## 11. 部署与兼容性

按父 RFC 部署 SubMaster。所有可能成为主节点或备节点的进程都能恢复分区状态，且所有读取方都能解析描述符和布局后，再启用条带化。已有普通内存副本继续沿用原有的访问方式。

| 参数 | 示例值 | 含义 |
| --- | --- | --- |
| 成员数 | 3 | 本例需要三台不同主机上的三个可用 Segment。 |
| 成员区间大小 | 64 MiB | 每个 Segment 在分区 512 的配额内都需要提供一段连续的 64 MiB 空间。 |
| 条带大小 | 2 MiB | 每个成员容纳 32 个条带。成员长度必须是条带大小的整数倍。 |

以上参数仅用于说明布局。停止向 VSegment 放置新副本后，已有副本必须仍可读取。降级到不支持 VSegment 的版本前，需要先清空或转换这些副本及其恢复状态。

## 12. 与现有工作的关系

| 参考 | 关系 |
| --- | --- |
| [SubMaster #68](https://github.com/LinQuickDev/Mooncake/issues/68) · [中文 #69](https://github.com/LinQuickDev/Mooncake/issues/69) | 父 RFC 规定分区路由、归属、Segment 注册、旧主隔离和恢复流程。本子 RFC 说明如何在该框架内分配和传输一份内存副本。 |
| [分区元数据平面与条带化 #5446](https://github.com/kvcache-ai/Mooncake/issues/5446) | 早期提案阐述了跨主机放置的动机与布局。本文示例采用父 RFC 的逐分区归属模型。 |

## 13. 交付、验证与待讨论问题

### 建议的验证顺序

1. 在一个分区内，验证配额边界、预留回滚和 VSegment 状态恢复。
2. 通过 C++ 客户端验证完整的 Put 和 Get 流程，覆盖提交传输时和传输完成时的失败。
3. 在主节点交接和 Store 隔离场景中重复验证。在相同副本数和网络拓扑下比较普通放置与条带化放置。

### 验收标准

| 验证方法 | 预期结果 |
| --- | --- |
| 在默认租户下路由 `kv-527`。 | 客户端计算出分区 512，初始元数据 RPC 发往 M1。对象数据直接传输到已注册的 Segment。 |
| 将分区 512 的描述符与分区 511 的布局放在一起。 | 传输规划失败，未向 Transfer Engine 提交请求。 |
| 耗尽分区 512 的配额，或让最后一个成员的预留失败。 | 不占用分区 511 的空间。没有残缺布局或泄漏的预留区间。 |
| 对第 8 节的 10 MiB 对象执行 Put 和 Get。再让本地缓冲区边界落在条带内部，重复验证。 | 读回的值与写入值逐字节一致。读写时 A、B、C 分别传输 3 MiB、3 MiB 和 4 MiB。 |
| 让一个传输片段失败，或在同一端点替换 Store。 | 部分写入的副本不可见。旧布局不能用于访问替换后的内存。 |
| 按图 3 隔离主机 A，保持 B、C 和元数据服务正常。 | 普通放置下有 100 个对象的完整 Get 失败，条带化后有 300 个。客户端不得将部分结果作为完整值返回。 |
| 保留一份有效副本、一个空 VSegment 和一次待完成的写入，让 M3 接管。 | M3 保留已核实的副本位置，逐一核对全部预留。M1 无法再释放这些区间。在途写入不能破坏已复用的空间。 |

**性能验证。** 先将并发度设为 1，分别测量 Put 和 Get，再逐步提高并发度。分别测试落在单个条带内的对象和跨多轮条带的大对象。报告单对象带宽、总吞吐量、p99 延迟、主节点 CPU 耗时、元数据字节数和 VSegment 内的闲置容量。创建开销与稳态性能分别统计，评估并行传输的收益何时能抵消拆分请求和等待最慢片段完成的开销。

### 待讨论问题

1. 由调用方明确指定条带化，还是由主节点根据对象大小和放置策略决定？
2. 分区内剩余的可用逻辑空间降至多少时，应在配额内预建下一个 VSegment？
3. 首版每次响应中每个 VSegment 只下发一份布局是否足够？重复读取的开销是否值得引入带明确失效机制的客户端布局缓存？

### 实现参考

下表沿用[父 RFC 所引用的 C++ 实现](https://github.com/LinQuickDev/Mooncake/tree/d7267916fb0a54d3bce4fce7d46be92ad4d6c07f/mooncake-store)中的模块名。上述验收条件是拟议的验证计划。

| 主题 | `mooncake-store/` 下的入口 |
| --- | --- |
| 路由与主节点 RPC | `src/master_client.cpp`、`src/partition/partition_router.cpp`、`src/master_service.cpp` |
| 分区内分配 | `src/vsegment/vsegment_service.cpp`、`src/vsegment/vsegment_manager.cpp` |
| 描述符与布局 | `include/replica.h`、`include/rpc_types.h` |
| 映射与提交传输 | `src/client_service.cpp`、`src/vsegment/vsegment_transfer.cpp`、`src/vsegment/vsegment_runtime.cpp`、`src/transfer_task.cpp` |
