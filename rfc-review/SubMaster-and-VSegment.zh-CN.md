# SubMaster 与 VSegment 如何配合

> **中文评审稿** · 设计内容以[英文原文](SubMaster-and-VSegment.md)为准。

*本文是 [SubMaster RFC](RFC-SubMaster.zh-CN.md) 与 [VSegment RFC](RFC-VSegment.zh-CN.md) 的配套讨论稿。*

SubMaster 让多个进程分担元数据请求。VSegment 让一次 Put 或 Get 可以同时利用多台主机的带宽。**有了资源池，两项能力既可以独立使用，也可以组合使用。**

> **模块化设计的验收标准。** 开启或关闭 SubMaster、改变 Quota 策略、调整资源池的组织方式，都不应要求修改 VSegment 的 Client 侧数据传输协议。

例如，客户端可能需要向另一台 Master 查询某个键的存储位置。只要卷布局没有变化，读取同一段数据时，客户端就应当访问相同主机上的相同物理区间。

代码评审可以直接看[类的变更清单](#类的变更清单)、[Master 侧字段变更](#master-侧字段变更)和 [RPC 侧字段变更](#rpc-侧字段变更)。

## 资源池如何让 SubMaster 与 VSegment 解耦

Store 提供存储资源，**控制面**负责将这些资源组织成**资源池（Pool）**。对于已注册的物理段（**psegment**），控制面可以根据**配额策略（Quota policy）**将整段划给一个池，也可以将其中互不重叠的区间分别划给多个池。下图以内存段为例。

单 Master 部署下，控制面可以把所有符合条件的存储资源划入一个默认池。启用 SubMaster 后，控制面为每个 KV 分区建立独立的资源池。分区的**配额（Quota）**明确了哪些物理区间属于这个池。

### 配额策略如何划分物理段

假设主机 A、B、C 各注册两个物理段，六个段大小相同。下面两种划分方式都能让 P、Q 两个池各获得一半容量。

- **整段独占。** 每个物理段完整地归一个池使用。在每台主机上，第一个段划给 P，第二个段划给 Q。
- **分块共享。** 多个池分别使用同一物理段内互不重叠的区间。当前的静态配额策略把每个符合条件的物理段均分给各分区。在这个例子里，P 和 Q 各占每个段的一半。

**划分配额后**，每一行代表一个物理段。绿色区间归池 P，蓝色区间归池 Q。此时还没有为 VSegment 预留空间。

![默认池包含六个完整的物理段。划分为两个池时，P 可以独占三个物理段，也可以在每个段上各占一半。](zh-CN/quota-plan.svg)

**建卷后**，A0、B0、C0 上的金色区间分别成为卷的三个成员 `m0`、`m1`、`m2`。这些区间仍归池 P，各池的边界保持不变。

![三种配额策略下，VSegment 都从池 P 在三台主机上各取一个连续区间。](zh-CN/resource-pool.svg)

两种策略都可以采用**静态配额**。池内空间的使用情况随时可以变化，各池的范围保持固定。整段独占能保留较大的连续空间。分块共享让多个池都能使用同一台主机的内存，即使它只注册了一个物理段。无论采用哪种策略，每个物理字节最多属于一个池。

### VSegment 需要知道什么

上图三种情况下，Master 都选中了池 P。Master 交给卷管理模块的分配器（`ExtentAllocator`）只能在 P 内申请连续的物理区间（**extent**）。要建出图中的卷，卷管理模块只需在 A、B、C 上各申请一个区间，无需知道配额如何划分、当前主节点是谁。采用分区部署时，**卷通过资源池归属于分区**。

普通副本和卷成员共享同一份物理空闲空间。如果普通副本已经占用了池 P 在 B 上的前 10 MiB，分配器为卷选择成员时就必须排除这段空间。卷建好后，向卷内写入对象只需预留逻辑空间，无需再向池申请成员。

### 一个池能否容纳多种存储介质？

建议**每个分区对应一个池，池内按介质分别设置分配器**。单 Master 的默认池也可以采用相同的组织方式。Master 选定池和介质后，把相应的物理区间分配器交给卷管理模块。这样，VSegment 无需依赖资源池的其他管理接口。

同一个池可以同时容纳内存（MEM）和 NVMe over Fabrics（NoF）存储。**一个卷只使用一种介质。** 如果池 P 中只有两台主机提供 NoF 存储，要建一个跨三台主机的 NoF 卷，就不能用内存补足第三个成员。同一池中的两个 MEM 卷即使条带大小不同，也要从同一份内存空闲空间中分配成员。

[VSegment RFC](RFC-VSegment.zh-CN.md) 首先讨论内存。这里用 NoF 说明如何扩展到另一种介质。支持 NoF 还需要处理设备寻址、对齐检查和 I/O 提交。

## 谁负责这个键，可以使用哪个池？

SubMaster RFC 提议采用 1024 个 KV 分区，编号为 PT 0–1023。本例中每台主机各提供一个 16 GiB 的物理段。均分后，PT 512 在每台主机上各有一段连续的 16 MiB 空间。键 `y` 和 `w` 都哈希到 PT 512。客户端根据分区所在的分组找到当前有权更新该键的主节点。主节点再根据分区本身选择资源池。

```mermaid
flowchart TB
    PT["PT 512 · 键 y 和 w"] -->|"属于"| G["分组 1"]
    G -->|"由主节点服务"| M["M1，交接后为 M3"]
    PT -->|"选定"| P["PT 512 的资源池"]
    M -.->|"有权从中分配"| P
    P -->|"一个物理区间"| Y["y 的普通副本"]
    P -->|"三个成员区间"| V["VSegment V"]
    V -->|"一个逻辑区间"| W["w 的条带化副本"]
```

分组 1 从 M1 交给 M3 时，从池 512 分配空间的权利也随之转移。池和其中的卷保持原样。即使 M1 同时负责 PT 511，池 512 中的卷也不能向池 511 借用成员。

## 各自启用一项能力会改变什么

| 元数据服务 | 普通副本 | 条带化副本 |
| --- | --- | --- |
| 单 Master | 从默认池预留一个区间。 | 在默认池中创建或复用 VSegment，无需分区映射表。 |
| 多个 SubMaster | 从键所在分区的池中预留一个区间，无需建卷。 | 在同一个分区池中创建或复用 VSegment。 |

**纵向看同一列**，比较客户端如何找到主节点，以及主节点如何选池。副本格式和传输逻辑保持不变。**横向看同一行**，副本布局变了，同一个键的元数据请求仍然发往同一个进程。

以下四个例子相互独立，每台主机各注册一个 psegment。绿色边框圈出选中的资源池。前两张图中，金色标出普通副本 `y` 在 B 上占用的连续区间。后两张图中，金色标出 `w` 所用卷在 A、B、C 上的三个成员。启用 VSegment 后，池仍可分配普通副本。

### 单 Master · 未启用 VSegment

![Master 在默认池的主机 B 上为 y 分配连续的 10 MiB，A 和 C 仍空闲。](zh-CN/layouts/ordinary-without-submaster.svg)

### 启用 SubMaster · 未启用 VSegment

![M1 从 PT 512 的池中为 y 分配 B 上的 10 MiB，PT 511 的空间保持空闲。](zh-CN/layouts/ordinary-with-submaster.svg)

### 单 Master · 启用 VSegment

![VSegment 1 的三个成员都取自默认池，A、B、C 各提供一个。](zh-CN/layouts/pool-layout-without-submaster.svg)

### 启用 SubMaster 和 VSegment

![M1 同时负责两个分区。VSegment 1 的三个成员都来自 PT 512 的池。](zh-CN/layouts/pool-layout-with-submaster.svg)

## 一个池里有两种空闲空间

现在把两个副本先后放入同一个池。M1 先在 B 上为 `y` 的普通副本分配 10 MiB。此时，PT 512 的池在 A、B、C 上分别还剩 16、6、16 MiB。

VSegment RFC 的单 Master 示例中，每个成员都有 64 MiB，这里放不下。本例改为**每个成员 6 MiB**，条带大小仍为 2 MiB。收到 `w` 的条带化写请求后，M1 从同一个池中取出三个物理区间作为卷 V 的成员，再从 V 的 18 MiB 逻辑空间中预留起始的 10 MiB。

![PT 512 在 A 和 C 上各有 10 MiB 空闲空间，B 上已无空闲空间。回收 w 后，V 内的 18 MiB 全部可用，三个 6 MiB 的成员仍由卷持有。](zh-CN/pool-and-volume.svg)

*上半部分表示物理空间的占用情况，下半部分展示同一个卷在两个时刻的逻辑空间。上下两部分从不同层次描述同一批内存。*

淘汰 `w`，再等在途传输全部结束。**M1 现在能在 B 上再放一个 6 MiB 的普通副本吗？** 不能。V 依然持有三个成员。下一次条带化写入可以复用 V 内全部 18 MiB，但只有 V 退役后，成员占用的物理区间才会回到池中。资源池可以从零个卷起步，逐步增建卷，并保留空卷供后续复用。

## 卷 V 为空时，把分组交给 M3

假设分组 1 此时从 M1 交给 M3。如果只复制键索引，M3 会知道 `y` 的存在，却看不到 V。M3 可能把 V 在 B 上持有的 6 MiB 误认为空闲空间，分给一个普通副本。

| 职责 | 交接时必须保留的状态与约束 |
| --- | --- |
| SubMaster | 分组内各键的元数据、尚未完成的操作和租约保护。切换完成后，只有新主节点可以提交变更或释放空间。 |
| 资源管理 | 分区的物理区间和段实例保持不变。必须保留 `y` 的占用记录，以及 V 的全部三个成员的占用记录。 |
| VSegment | 即使卷内已没有有效的键，也要保留 V 的标识、介质、成员顺序、条带大小和逻辑分配状态。 |

SubMaster 协调交接，各模块分别恢复自己管理的状态。M3 接管后，只有 M3 能在该分组的各个池中分配或释放空间。只要原物理段仍然可用，就无需搬动对象数据，下一次写入可以复用 V。

## 客户端读取 `w` 需要知道什么？

再做一次交接，这次**把 `w` 留在卷 V 中**。客户端改向 M3 查询副本。拿到响应之后，客户端能否在不查询分区表和资源池目录的情况下读出 `w`？

客户端通过 PT 512 和分组 1 找到 M3。M3 校验自己是否有权处理请求，并记录 V 属于哪个池。**对于数据传输，建议返回以下两份信息。** 同一次响应中，位于卷 V 上的多个副本可以共享一份布局。

| 信息 | 以 `w` 为例 | 客户端如何使用 |
| --- | --- | --- |
| 副本描述符（`VSegmentDescriptor`） | 卷 V、逻辑偏移 0、长度 10 MiB | 客户端确定 `w` 位于卷内的哪个区间。 |
| 卷布局（`VSegmentLayoutEntry`） | 卷 V、介质 MEM、条带大小 2 MiB、映射版本，以及按 A、B、C 排列的成员。每个成员给出段实例、起始偏移和长度。 | 客户端把请求映射到各成员，再按介质选择 I/O 路径。 |

**建议从 VSegment 的副本描述符和卷布局中移除 `partition_id`，两者都不新增 `pool_id`。** 客户端通过 `vsegment_id` 关联这两份信息，因此卷 ID 必须跨池唯一。介质只在布局中记录一次。响应中带有各段实例当前的访问端点。分组交接时，卷 ID 和布局保持不变。更换成员、条带大小或介质时，分配新的卷 ID。

对于已经携带分区号的旧格式，需要分版本迁移。读端仍须按原有规则校验旧布局。使用哪个协议版本取决于读端的能力，与 SubMaster 是否开启无关。

### 用一次跨三台主机的局部读验证

在[上面的混合分配示例](#一个池里有两种空闲空间)中，`w` 在卷 V 内从偏移 0 开始。现在读取 `w` 的 `[3, 7)` MiB。前三个条带依次落在 A、B、C 上，第四个回到 A。这次读取从 B 上第一个条带的中点开始，到 A 上第二个条带的中点结束。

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

图中箭头上的三个区间以 `w` 的起点为基准，主机方框中的偏移以各成员的起点为基准。在 B 上，`y` 占用了 PT 512 的前 10 MiB，所以这次读取从**相对分区起点偏移 11 MiB** 的位置开始。客户端只需在布局给出的成员起点上加 1 MiB。它无需查询 PT 512 从哪里开始，也无需知道 `y` 占了多少空间。

### 怎样验收协议是否解耦？

用同一版客户端传输代码完成以下检查。可以分别部署各组配置，无需在线切换部署模式。

| 改变什么 | 预期结果 |
| --- | --- |
| 分别使用单 Master 默认池和 SubMaster 分区池 | 元数据请求的路由可以变化。客户端用相同的逻辑解析副本描述符和卷布局，无需查询资源池即可发起读取。 |
| 改用整段独占、分块共享，或调整资源池的组织方式 | 物理布局相同时，读取命中相同的段实例和字节区间。若新卷建在其他位置，同一版客户端应能根据新布局读出数据。 |
| 保留 `w`，把分组 1 从 M1 交给 M3 | 本例中只改变元数据请求的目的地。客户端仍从 B 读 1 MiB、从 C 读 2 MiB、从 A 读 1 MiB。返回的 4 MiB 数据应逐字节一致。 |

**如果客户端在计算这三个物理地址时还需要分区号、池 ID 或配额策略，说明模块之间仍然存在耦合。**

## 代码设计草案

M1 为 `y` 预留了 10 MiB。建卷时，怎样保证这段空间不会再分给 V？这个问题决定了谁持有分配器，也决定了交接时要恢复哪些状态。下面的类名和字段类型是接口建议，图中省略了错误类型和部分参数。

### 类的变更清单

以下对照 `mooncake-store` 的 `4c23fe21`。**新增**表示本方案引入新类型，**改造**表示保留已有类型并调整职责，**复用**表示沿用表中涉及的接口。字段增删以所在结构为准。图中 `interface` 标识两个新增接口，其他类型用 `new`、`adapt`、`reuse` 标注。UML 中的 `+` 和 `-` 分别表示公有和私有成员。

| 变更 | 类或接口 | 在新设计中的职责 |
| --- | --- | --- |
| **新增接口** | `QuotaPolicy`、`ExtentAllocator` | 控制面通过前者规划各池的获配区间。卷管理模块通过后者申请连续的物理区间。 |
| **新增类** | `ResourcePoolManager`、`ResourcePool`、`PoolAccess` | 分别负责安装配额方案、持有池内资源、向已获授权的调用方提供有生命周期限制的访问句柄。 |
| **新增类** | `MediumAllocator` | 在同一池、同一介质上，为普通副本和卷成员提供共享占用记录的两种分配接口。 |
| **改造** | `PartitionQuotaPlanner`、`MasterService` | 用已有规划器实现 `QuotaPolicy` 的静态切分策略。Master 进入任一分配路径前先取得选定的池。 |
| **改造** | `VSegmentService`、`VSegmentManager`、`VSegmentStateCommitter` | 把归属查找移出卷管理器，向管理器注入分配器，持久化时校验当前权限。 |
| **改造** | `VSegmentTransferPlanner` | 按协商的版本校验布局，根据介质选择 I/O 路径。复用条带计算逻辑。 |
| **复用** | `PartitionRouter`、`AllocatorManager`、`AllocationStrategy`、`LogicalRangeAllocator` | 依次负责元数据路由、提供池内候选分配器、为普通副本选址、分配卷内逻辑区间。 |
| **退出新路径** | `PartitionQuotaAllocator` | `VSegmentManager` 不再内建它。迁移期间保留旧实现。引入资源池时无需直接删除任何旧类。 |

以上共新增 **4 个类、2 个接口**。新增的数据结构在下面的字段表中单列。控制面新增的资源池标识类型叫 `ResourcePoolId`。已有的 `PoolId` 标识 CacheLib 内部的池。建议新增 `Medium` 作为 MEM 或 NoF 的选择类型。卷规格中的 `required_medium` 已经存在。

**直接查看字段变更** · [Master 侧](#master-侧字段变更) · [RPC 侧](#rpc-侧字段变更) · [迁移顺序](#迁移顺序)

### 每个池按介质设置分配器

控制面划分容量时调用 `QuotaPolicy::Plan`。`ResourcePoolManager::Install` 对照已注册的段实例检查每个区间，发现重叠就拒绝该方案。检查通过后才允许从池中分配。一个获配区间可以覆盖整个物理段，也可以只覆盖其中一部分。建池时无需建卷。

```mermaid
classDiagram
    direction TB
    class QuotaPolicy {
        <<interface>>
        +Plan() QuotaPlan
    }
    class ResourcePoolManager {
        <<new>>
        -QuotaPlan plan_
        +Install(plan)
        +Acquire() PoolAccess
    }
    class ResourcePool {
        <<new>>
        +ResourcePoolId pool_id
        +GetAllocator(medium)
    }
    class MediumAllocator {
        <<new>>
        -Medium medium_
        +allocators() AllocatorManager
        +extents() ExtentAllocator
    }
    class ExtentAllocator {
        <<interface>>
        +medium() Medium
        +AllocateExtent(request) ExtentHandle
    }
    class AllocatorManager {
        <<reuse>>
    }
    class AllocationStrategy {
        <<reuse>>
        +Allocate()
    }
    class VSegmentManager {
        <<adapt>>
        -shared_ptr~ExtentAllocator~ allocator_
        +Create(profile)
        +StartPut()
        +CommitPut()
        +AbortPut()
    }
    ResourcePoolManager ..> QuotaPolicy : 规划
    ResourcePoolManager "1" *-- "0..*" ResourcePool
    ResourcePool "1" *-- "0..*" MediumAllocator : 每种介质一份
    MediumAllocator *-- AllocatorManager
    MediumAllocator ..|> ExtentAllocator
    AllocationStrategy ..> AllocatorManager
    VSegmentManager ..> ExtentAllocator
```

实心菱形表示持有关系。`MediumAllocator` 实现 `ExtentAllocator` 接口，同时为普通副本提供 `AllocatorManager`。两条路径通过**同一组底层分配器**预留物理空间。如果只按段名筛选，两个共享同一物理段的池仍有可能分配到相同的字节。

分区部署时，`PartitionRouter` 根据键找到主节点。`MasterService` 校验自己是否有权处理请求，再选择资源池。单 Master 可以直接选择默认池。下面用 C++ 伪代码展示一份 MEM 副本如何选择分配路径。

```cpp
auto access = pools.Acquire(pool_id, authority);
auto mem = access.pool().GetAllocator(Medium::MEM);

if (layout == Layout::Ordinary) {
    auto replicas = strategy.Allocate(mem->allocators(), bytes, 1);
} else {
    auto& volumes = access.GetOrCreateManager(mem->extents());
    auto reservation = volumes.StartPut(operation_id, bytes, profile);
}
```

`PoolAccess` 保证访问期间选中的池仍然有效。同一池内，每种介质按需创建一个 `VSegmentManager`。创建时注入 `ExtentAllocator`。如果规格要求的 `required_medium` 与分配器的介质不匹配，卷管理模块就拒绝该请求。条带大小不同的规格可以共用这个管理器。每个卷有独立的 `LogicalRangeAllocator`。只要已有卷能放下 `w`，本次写入就无需再分配物理空间。

### Master 侧字段变更

#### 各类的成员变量

| 所属类 | 变更 | 字段及去向 |
| --- | --- | --- |
| `MasterService` | **新增字段** | 新增 `pool_manager_` 作为资源池入口。保留 `segment_manager_`、`nof_segment_manager_`、`allocation_strategy_`、`vsegment_service_`。 |
| `ResourcePoolManager` | **新增** | `plan_` 保存当前 `QuotaPlan`。`pools_` 按 `pool_id` 索引资源池。`volume_index_` 按 `vsegment_id` 查找池和介质，可从卷记录重建。 |
| `ResourcePool` | **新增** | `pool_id`、`allocators_`、`managers_`。后两张表均按介质索引。 |
| `PoolAccess` | **新增** | `pool_` 和 `authority_` 绑定本次请求使用的池和授权上下文。 |
| `MediumAllocator` | **新增** | `medium_`、`grants_`、`allocators_`。申请卷成员的接口与 `allocators()` 共享物理占用记录。 |
| `VSegmentService` | **迁出** | 将 `quota_snapshot_`、`partition_configs_`、`partition_ids_` 移出卷分配路径，由控制面提供绑定关系和获配区间。原先按分区查 `partitions_`，改为在选定池内查 `managers_`。 |
| `VSegmentManager` | **替换** | 删除内建的 `PartitionQuotaAllocator physical_allocator_`。改为注入 `std::shared_ptr<ExtentAllocator> allocator_`，只管理选定池中一种介质的物理区间。 |
| `VSegmentManager` | **迁出** | 把 `partition_id_`、`route_epoch_`、`owned_` 移到外层归属检查。根据 `PoolBinding` 和当前权限判定。发布、提交、释放前均须复核，后台任务也一样。 |
| `VSegmentManager` | **迁出** | `config_generation_`、`quota_configs_` 归池规划层。`quota_bytes_` 由池统计。`capacity_bytes_` 按规格估算，共享同一空间的规格不能把估算值相加。 |
| `VSegmentManager` | **保留** | `default_profile_`、`profiles_`、`vsegments_`、`operation_vsegments_`。保留持久化接口 `committer_`，由外层提供归属上下文。 |
| `ManagedVSegment` | **新增字段** | 新增有序的 `member_handles`。保留 `profile_name`、`lifecycle`、`view` 和 `logical_allocator`。持久化时将运行时句柄转换为分配标识。 |

#### 配置与恢复记录

偏移和长度均以字节为单位（`uint64`）。`(segment_id, segment_generation)` 共同标识一个段实例。段名称相同时，代次用于区分前后两次注册。

| 记录 | 字段变更 | 含义 |
| --- | --- | --- |
| **新增** `PoolBinding` | `partition_id`（可选）、`pool_id`、`primary_id`、`route_epoch` | 这是查询结果。分组确定主节点和归属代次，分区确定池。默认池无需分区号。 |
| **新增** `QuotaPlan` | `config_generation`、`policy_digest`、`grants[]` | 沿用 `PartitionPhysicalQuotaSnapshot` 的配置版本和策略摘要。把 `quotas[]` 转为池的获配区间。`profile_specs` 和 `default_profile` 留给卷配置。 |
| **新增** `QuotaGrant` | `pool_id`、`medium`、`segment_id`、`segment_generation`、`base_offset`、`length` | 每项描述一个区间。通过绑定关系将旧配额的 `partition_id` 解析到池。去掉 `profile_name`，避免两个规格各自管理同一份空闲空间。 |
| **新增** `ExtentRequest` | `length`、`alignment`、`excluded_segments`、`excluded_hosts` | 建卷 V 时，每选定一个成员，就把所在主机加入下一次申请的排除列表。 |
| **新增** `ExtentHandle` | `allocation_id`、`segment_id`、`segment_generation`、`base_offset`、`length`、`reserved_length` | 句柄持有一份物理预留，只能移动。记录完整的占用范围，包括对齐填充。 |
| **新增** `VolumeRecord` | 新增 `pool_id`、有序的 `member_allocation_ids[]`。沿用 `profile_name` 和 `lifecycle`。原 `VSegmentStateSnapshot.view` 对应 `layout`，`logical_allocation` 对应 `logical_state`。 | 沿用 `vsegment_id` 作记录键，值与 `layout.vsegment_id` 一致。分配标识与成员按下标一一对应。空卷仍持有成员。 |
| **改造** `VSegmentView` | 删除 `partition_id`。新增 `medium` 和 `mapping_version`。保留 `vsegment_id`、`mapping_algorithm`、`stripe_size`、`logical_capacity`、`members[]` 和 `checksum`。 | 持久化布局的稳定部分。校验范围随字段调整。 |
| **改造** `PSegmentExtent` | 新增 `segment_generation`。保留 `segment_id`、`base_offset`、`length`。 | 恢复时核对原来的段实例。 |
| **不变** `VSegmentProfile` | 保留 `name`、`required_medium`、`member_count`、`member_extent_size`、`stripe_size`、`io_alignment`、`initial_vsegment_count`。 | V 有三个 6 MiB 的 MEM 成员，每个成员容纳三个 2 MiB 条带。 |
| **不变** `ReservationRecord` | 保留 `operation_id`、`range.offset`、`range.length`。 | 分别记录待提交的写入和已提交的区间。淘汰对象后，等在途访问结束再释放逻辑区间。 |

**交接仍需保留归属信息。** 分区部署的外层交接记录继续保留 `PartitionVSegmentSnapshot.partition_id`、`route_epoch` 和 `config_generation`。恢复时，逐卷核对所在池与分区的绑定关系。默认池恢复卷时无需虚构分区号。

M3 接管时先恢复各池的获配区间，再恢复普通副本和所有尚未退役的卷所占用的物理空间。各卷的逻辑状态也必须来自同一恢复点。恢复完成后才能开放分配。以空卷 V 为例，恢复后应当是 **B 上可用 0 MiB，V 内可用 18 MiB**。M1 销毁旧句柄时不得释放已交给 M3 的空间。

### RPC 侧字段变更

**只在新版格式中删除 `partition_id`，副本描述符和卷布局均不增加 `pool_id`。** 写操作标识和响应中的布局表已经存在。

| 结构 | 新增 | 删除或迁移 | 保留 |
| --- | --- | --- | --- |
| `VSegmentDescriptor` | 无 | 删除 `partition_id`。 | `vsegment_id`、`logical_offset`、`length`、`operation_id` |
| `VSegmentLayoutEntry` | `medium`、`mapping_version` | 删除 `partition_id`。 | `vsegment_id`、`stripe_size`、`logical_capacity`、`mapping_algorithm`、`members[]`、`checksum` |
| `VSegmentLayoutMember` | `segment_generation`、`access` | `endpoint` 移到 `access.endpoint`。MEM 的 `base_address` 移到 `access.params.base_address`。 | `segment_id`、`base_offset`、`length` |
| **新增** `MemberAccess` | `endpoint`、`params` | 承接 MEM 原有的两项访问信息。 | 原来无此结构 |
| **新增** `AccessParams` | MEM 使用 `base_address`。未来支持 NoF 时可增加 `namespace_id` 和 `block_size`。 | 根据布局中的 `medium` 选择参数类型。 | 原来无此结构 |
| `PutStartResult`、`GetReplicaListResponse` | 顶层无新增 | 顶层无删除 | `replicas` 和 `vsegment_layouts`，每个卷仍只返回一份布局。`PutStartResult.operation_id` 也保留。 |
| `CopyStartResponse`、`MoveStartResponse` | 顶层无新增 | 顶层无删除 | 保留 `source`、复制的 `targets` 或移动的 `target`，以及 `vsegment_layouts`。嵌套的传输结构按上表调整。 |

卷 ID、写操作 ID、段 ID 和端点仍用字符串表示。这里的 `segment_id` 与 Store 其他位置使用的整数 `SegmentId` 是两种类型。`mapping_version` 标识条带映射版本，RPC 格式版本另行协商。

#### 新版 RPC 类图

每份副本返回一条描述符。同一次响应中，每个卷只返回一份布局。下图列出新版格式的建议字段。`MemberAccess` 随成员返回，访问位置刷新时无需改变卷布局。

```mermaid
classDiagram
    direction TB
    class VSegmentTransferPlanner {
        <<adapt>>
        +Plan(replica, slices, layouts) VSegmentTransferPlan
    }
    class VSegmentDescriptor {
        <<adapt>>
        +string vsegment_id
        +uint64 logical_offset
        +uint64 length
        +string operation_id
    }
    class VSegmentLayoutEntry {
        <<adapt>>
        +string vsegment_id
        +Medium medium
        +uint64 stripe_size
        +uint64 logical_capacity
        +uint32 mapping_algorithm
        +uint32 mapping_version
        +uint32 checksum
    }
    class VSegmentLayoutMember {
        <<adapt>>
        +string segment_id
        +uint64 segment_generation
        +uint64 base_offset
        +uint64 length
    }
    class MemberAccess {
        <<new>>
        +string endpoint
        +AccessParams params
    }
    VSegmentTransferPlanner ..> VSegmentDescriptor : 读取范围
    VSegmentTransferPlanner ..> VSegmentLayoutEntry : 按卷 ID 查找
    VSegmentLayoutEntry "1" *-- "1..*" VSegmentLayoutMember : members
    VSegmentLayoutMember "1" *-- "1" MemberAccess : access
```

- **标识。** `vsegment_id` 跨池唯一，永不复用。`operation_id` 沿用已有的写操作标识。计算条带位置只使用逻辑范围和卷布局。
- **校验。** `checksum` 覆盖卷 ID、介质、条带大小、逻辑容量、映射算法及版本，以及按顺序排列的段实例和成员区间。运行时访问参数不参与校验。若布局缺失或冲突、段实例已失效，或映射版本无法识别，在提交 I/O 前报错。
- **寻址。** MEM 的 `params` 提供 `base_address`。在基址上加上成员在段内的 `base_offset` 和成员内偏移，同时检查边界与溢出。未来支持 NoF 时，`params` 可以提供 `namespace_id` 和 `block_size`，先检查对齐，再把字节换算为块。

本例中，PT 512 的配额起点为 `512 × 16 MiB = 8 GiB`。B 上的成员在物理段内从 `8 GiB + 10 MiB` 开始。第一个片段又从成员内偏移 1 MiB 处开始。因此，传输规划器在 B 上得到的地址是 `base_address + 8 GiB + 11 MiB`。描述符中无需包含 `y` 的信息或配额划分方式。

### 向卷 V 写入第一个对象

下图展示建卷成功后，写入可能出现的两种结果。提交或撤销前，Master 要再次检查自己是否仍有权限。也可以提前建卷，这样写入时就跳过建卷步骤。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant M as Master
    participant V as 卷管理
    participant E as 物理分配器
    participant H as 主机 A、B、C
    C->>M: PutStart(w, 10 MiB)
    M->>M: 校验权限，选池 512 的 MEM
    M->>V: StartPut
    opt 已有卷放不下
        loop 每台主机取一个成员
            V->>E: AllocateExtent(6 MiB)
            E-->>V: ExtentHandle
        end
        V->>V: 三个成员齐备后发布 V
    end
    V->>V: 在 V 内预留 10 MiB
    V-->>M: 预留记录与布局
    M-->>C: 副本描述符与布局
    C->>H: 并行写入各片段
    H-->>C: 各片段完成结果
    alt 所有片段成功
        C->>M: PutEnd
        M->>V: CommitPut
        M-->>C: 发布副本后确认
    else 失败或超时
        C->>M: PutRevoke
        M->>V: AbortPut
        V->>V: 等在途访问结束后再复用
    end
```

**两种失败，回收的空间不同。** 如果 C 无法提供成员，就归还 A、B 上尚未发布的预留区间，不能把只有两个成员的 V 发布出去。如果 V 已经发布，随后某个片段写入失败，只撤销 `w` 的逻辑预留。V 仍持有全部成员。等在途 I/O 无法再触及这段空间后，才能复用逻辑区间。如果无法确定是否已发布，先核对持久化记录，再决定是否回收。

### 迁移顺序

1. **先统一物理分配。** 导入存活的普通副本和所有卷成员的占用，再开放新分配路径。普通分配策略可以返回少于请求数的副本，建卷必须拿齐全部成员才能发布。
2. **先迁移归属检查，再删字段。** 提交、撤销、释放和布局查询改用 Master 的卷索引。只有操作标识时，先从预留记录中找回卷 ID。依赖分区路由的 RPC 从请求上下文获取路由信息。外层交接记录保留分区身份和权限。旧记录无法确定所属池或核实段实例时，受影响的区间暂不开放分配。
3. **按读端能力启用新格式。** 旧记录保留原序列化方式、分区号比对和校验和算法。新版描述符、布局、快照和日志同步定义编码版本。不能把旧客户端无法解析的布局发给它。协议版本与 SubMaster 开关无关。

**代码依据** · 路径相对于 `mooncake-store/`。

| 基线定义 | 位置 |
| --- | --- |
| 标识类型 | `include/allocator.h:14-15 @ 4c23fe21`、`include/types.h:187-195 @ 4c23fe21` |
| 路由与普通分配 | `include/partition/partition_router.h:25-44 @ 4c23fe21`、`include/allocation_strategy.h:187-203 @ 4c23fe21`、`src/master_service.cpp:8094-8104 @ 4c23fe21` |
| Master 的依赖 | `include/master_service.h:2553 @ 4c23fe21`、`include/master_service.h:2912-2916 @ 4c23fe21` |
| 配额规划、卷规格与布局 | `include/vsegment/partition_quota_planner.h:71-81 @ 4c23fe21`、`include/vsegment/vsegment.h:18-41 @ 4c23fe21`、`include/vsegment/vsegment.h:79-109 @ 4c23fe21` |
| 成员分配与统计 | `include/vsegment/vsegment.h:165-203 @ 4c23fe21`、`src/vsegment/vsegment_manager.cpp:330-352 @ 4c23fe21`、`src/vsegment/vsegment_manager.cpp:1153-1182 @ 4c23fe21` |
| 卷管理与恢复状态 | `include/vsegment/vsegment_manager.h:19-37 @ 4c23fe21`、`include/vsegment/vsegment_manager.h:244-249 @ 4c23fe21`、`include/vsegment/vsegment_manager.h:268-286 @ 4c23fe21` |
| 持久化与逻辑区间 | `include/vsegment/vsegment_manager.h:53-92 @ 4c23fe21`、`include/vsegment/vsegment_runtime.h:37-41 @ 4c23fe21`、`include/vsegment/vsegment_runtime.h:69-100 @ 4c23fe21` |
| 卷查找与释放 | `include/vsegment/vsegment_service.h:106-122 @ 4c23fe21`、`src/vsegment/vsegment_service.cpp:391-450 @ 4c23fe21` |
| 传输记录与 RPC 响应 | `include/replica.h:216-224 @ 4c23fe21`、`include/rpc_types.h:25-48 @ 4c23fe21`、`include/rpc_types.h:73-103 @ 4c23fe21`、`include/rpc_types.h:215-244 @ 4c23fe21` |
| 布局构造与校验 | `src/master_service.cpp:7393-7406 @ 4c23fe21`、`src/vsegment/vsegment.cpp:273-296 @ 4c23fe21`、`src/vsegment/vsegment_transfer.cpp:15-48 @ 4c23fe21` |
