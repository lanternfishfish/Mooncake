# SubMaster 与 VSegment 如何配合

> **中文评审稿** · 设计内容以[英文原文](SubMaster-and-VSegment.md)为准。

*本文是 [SubMaster RFC](RFC-SubMaster.zh-CN.md) 与 [VSegment RFC](RFC-VSegment.zh-CN.md) 的配套设计提议。*

SubMaster 让多个 Master 分担元数据请求。VSegment 让一次 Put 或 Get 可以同时利用多台主机的带宽。假设 M3 从 M1 接管了一组分区，客户端改向 M3 查询元数据。**它还能从原来几台主机的相同位置读到数据吗？**

可以。我们建议启用 SubMaster 时，**每个 KV 分区对应一个资源池（Pool）**。按分区选池，按分组找管理这个池的主节点。交接时，主节点发生变化，池、卷和成员占用的物理区间都保持原样。

> **模块化验收标准**　开启或关闭 SubMaster、改变配额策略、调整资源池的组织方式，都不应要求修改 VSegment 的客户端数据传输协议。

## 核心数据模型

Store 提供物理段（**psegment**）。控制面根据**配额策略（Quota policy）**把整段或互不重叠的区间划给各个资源池。配额规定一个池可以使用哪些物理区间，池记录其中哪些空间已经被占用。每个物理字节最多属于一个池。

```mermaid
classDiagram
    direction TB
    class KVPartition {
        partition_id
    }
    class PartitionGroup {
        current_primary
    }
    class ResourcePool {
        pool_id
        granted_ranges
    }
    class VSegment {
        vsegment_id
        medium
        stripe_size
        ordered_members
    }
    class Replica {
        +type() ReplicaType
    }
    KVPartition "1..*" --> "1" PartitionGroup : 按组找主节点
    KVPartition "0..1" --> "1" ResourcePool : 按分区选池
    ResourcePool "0..1" --> "0..*" Replica : MEMORY · 物理区间
    ResourcePool "1" --> "0..*" VSegment : 每卷占 N 个物理区间
    VSegment "0..1" --> "0..*" Replica : VSEGMENT · 逻辑区间
```

图中的箭头表示数据放置关系。一个**物理区间（extent）**是物理段内的一段连续空间，由段实例、起始偏移和长度确定。

- **分区与分组。** 启用分区时，每个 KV 分区对应一个池。多个分区可以共用一个主节点，各自保留独立的池。单 Master 可以直接使用默认池，无需分区映射表。
- **池与卷。** 池中还没有卷时，就可以分配普通副本。一个 VSegment 从同一个池中取得一组有序的物理区间作为成员。卷通过池归属于分区。
- **副本。** 图中的每份 `Replica` 只走一条路径。直接占用物理内存区间时，类型为 `ReplicaType::MEMORY`。占用卷内逻辑区间时，类型为 `ReplicaType::VSEGMENT`，即使卷的成员全部来自内存也一样。最后一份副本被淘汰后，卷仍可保留。

## 配额策略如何影响建卷

假设主机 A、B、C 各注册两个大小相同的物理段。池 P 可以使用全部六个段，也可以在每台主机上独占一个整段，或与池 Q 各用每个段的一半。后两种策略给 P 的总容量相同。整段独占能保留更大的连续空间。分块共享则让多个池都能用到同一台主机的资源，即使它只注册了一个段。

**划分配额后**，绿色和蓝色分别表示 P、Q 获配的区间。整段独占和分块共享都可以采用静态配额。此时还没有建卷。

![默认池包含六个完整的物理段。划分为两个池时，P 可以独占三个物理段，也可以在每个段上各占一半。](zh-CN/quota-plan.svg)

**建卷后**，A0、B0、C0 上的三个金色区间组成池 P 中的一个卷。池的边界保持不变。

![三种配额策略下，VSegment 都从池 P 在三台主机上各取一个连续区间。](zh-CN/resource-pool.svg)

**配额策略决定哪些区间可用，卷规格决定成员数量、成员长度和条带大小。** Master 把限定在选定池和介质内的分配器交给卷管理器。上图三种情况下，卷管理器都通过它在 A、B、C 上各取一个物理区间，拿齐三个成员后才发布卷。卷管理器无需知道分区号或主节点是谁。

一个池可以包含多种介质，**一个卷只使用一种介质**。VSegment RFC 首先讨论内存（MEM）。将来若支持 NVMe over Fabrics（NoF），当只有两台主机提供 NoF 存储时，不能用第三台主机的空闲内存补齐一个三成员 NoF 卷。

## 一个池里有两种空闲空间

沿用 SubMaster RFC 的 1024 个分区。键 `y` 和 `w` 都落在 PT 512。这个分区属于分组 1，当前主节点是 M1。三台主机各提供一个 16 GiB 的物理段。逐段均分后，PT 512 的池在**每台主机上各有 16 MiB**。即使 M1 同时负责 PT 511，也不能把 PT 511 的空闲空间借给 PT 512。

**普通副本和卷成员共享同一份物理占用记录。** 每次分配都要避开之前已经占用的区间。

1. 在 B 上分给 PT 512 的 16 MiB 中，M1 用前 10 MiB 存放 `y` 的普通副本。
2. M1 从 A、B、C 各取 6 MiB 建卷 V。卷内有 18 MiB 逻辑空间，条带大小为 2 MiB。
3. `w` 的副本占用 V 内的前 10 MiB。后续写入可以继续使用剩余的 8 MiB，无需再分配物理空间。

![PT 512 在 A 和 C 上各有 10 MiB 空闲空间，B 上已无空闲空间。回收 w 后，V 内的 18 MiB 全部可用，三个 6 MiB 的成员仍由卷持有。](zh-CN/pool-and-volume.svg)

**淘汰 `w` 后，M1 能在 B 上再放一个 6 MiB 的普通副本吗？** 不能。等在途传输结束后，V 内有 18 MiB 空闲，但池在 B 上的空闲空间仍为 0 MiB。图中上下两部分从不同层次描述同一批字节。

保留卷的好处是下一次写入可以直接复用它，代价是普通副本要等卷退役才能使用这些物理区间。因此，池可以根据需求逐步建卷。

## 主节点交接时，什么必须保持不变？

现在把分组 1 从 M1 交给 M3。M3 开始写入前，必须先收回 M1 修改分配状态的权限。只要原有段实例仍然可用，交接只需转移管理状态，无需搬动对象数据。

### 卷为空时

如果只恢复键索引，M3 会看到 `y`，却完全看不到 V。M3 还要从同一个恢复点还原池内的物理占用、V 的布局和卷内逻辑分配状态。即使卷内已没有存活对象，M3 恢复后也应看到**这个池在 B 上的空闲空间仍为 0 MiB**。

### 卷里仍有副本时

这次保留 `w` 再做交接。Master 通过 `VSegmentReplicaData` 保存 `w` 的副本描述符 `VSegmentDescriptor`。客户端通过卷 ID 将描述符和布局关联起来。M3 返回的映射与 M1 相同。

| 记录 | 客户端读取 `w` 需要的信息 |
| --- | --- |
| `VSegmentDescriptor` | `vsegment_id` = V，`logical_offset` = 0，`length` = 10 MiB |
| `VSegmentLayoutEntry`，同卷副本共享 | 介质 MEM、条带大小 2 MiB、映射版本和按 A、B、C 排列的成员。每个成员指明段实例及其占用的物理区间。 |

客户端读取 `w` 的 `[3, 7)` MiB。条带按 A、B、C 的顺序轮转。这次读取从 B 上第一个条带的中点开始，到 A 上第二个条带的中点结束。

```mermaid
flowchart TB
    R["读取 w · 3–7 MiB"] --> V["卷 V · 条带 2 MiB · A、B、C"]
    V -->|"3–4 MiB"| B["B · 成员内偏移 1 MiB"]
    V -->|"4–6 MiB"| C["C · 成员内偏移 0"]
    V -->|"6–7 MiB"| A["A · 成员内偏移 2 MiB"]
    B -->|"1 MiB"| D["按请求内的顺序得到 4 MiB"]
    C -->|"2 MiB"| D
    A -->|"1 MiB"| D
```

B 上的卷成员紧接在 `y` 之后。客户端只需在布局给出的成员起点上加 1 MiB，无需知道 `y` 占了多少空间，也无需查询 PT 512 从哪里开始。

## 关键设计变化

| 边界 | 设计提议 |
| --- | --- |
| 物理分配 | 引入 `QuotaPolicy`，为各个 `ResourcePool` 划分区间。`VSegmentManager` 只依赖池提供的 `ExtentAllocator`，无需内建分区分配器。 |
| 布局与归属 | `pool_id` 和分区管理权限留在控制面。卷 ID 跨池唯一。改变成员区间、成员顺序、介质或条带映射时，使用新的卷 ID。 |
| 客户端传输 | 新版副本描述符和卷布局都去掉 `partition_id`，均不增加 `pool_id`。每份布局记录一次 `medium` 和 `mapping_version`，每个成员增加 `segment_generation`。当前访问位置与固定布局分开维护。 |

旧记录仍按原有规则解码和校验。协议格式按客户端能力选择。本提议不要求在线切换配额方案或部署模式。

**验收方法**　用同一版客户端传输代码，分别测试默认池、整段独占池和分块共享池。固定卷布局时，上面的局部读必须命中相同的三个物理区间，返回逐字节一致的数据。如果新卷建在其他位置，同一版客户端应能根据返回的副本描述符和新布局完成读取。

## 四种部署组合

纵向看同一列，变化的是元数据路由。横向看同一行，变化的是副本布局。启用 VSegment 后，池仍可分配普通副本。

| 元数据服务 | `y`（`MEMORY`） | `w`（`VSEGMENT`） |
| --- | --- | --- |
| 单 Master | 默认池中的一个物理区间 | 默认池中的卷 |
| 多个 SubMaster | 分区池中的一个物理区间 | 分区池中的卷 |

以下四张图是相互独立的例子。绿色边框圈出选中的池，金色标出普通副本或卷成员占用的物理空间。

### 单 Master · 未启用 VSegment

![Master 在默认池的主机 B 上为 y 分配连续的 10 MiB，A 和 C 仍空闲。](zh-CN/layouts/ordinary-without-submaster.svg)

### 启用 SubMaster · 未启用 VSegment

![M1 从 PT 512 的池中为 y 分配 B 上的 10 MiB，PT 511 的空间保持空闲。](zh-CN/layouts/ordinary-with-submaster.svg)

### 单 Master · 启用 VSegment

![VSegment 1 的三个成员都取自默认池，A、B、C 各提供一个。](zh-CN/layouts/pool-layout-without-submaster.svg)

### 启用 SubMaster 和 VSegment

![M1 同时负责两个分区。VSegment 1 的三个成员都来自 PT 512 的池。](zh-CN/layouts/pool-layout-with-submaster.svg)
