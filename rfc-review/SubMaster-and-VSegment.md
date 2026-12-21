# How SubMaster and VSegment fit together

*Design proposal accompanying the [SubMaster RFC](RFC-SubMaster.md) and the [VSegment RFC](RFC-VSegment.md).*

SubMaster distributes metadata requests across Masters. VSegment lets one Put or Get use bandwidth from several hosts. Suppose M3 takes over a group of partitions from M1. The client now sends its metadata request to M3. **Can it still read the same bytes from the same hosts?**

Yes. We propose **one resource pool per KV partition** when SubMaster is enabled. The partition selects the pool. The group assignment selects the primary that manages it. A handoff changes the primary while the pool, its volumes and their physical ranges stay in place.

> **Modularity criterion.** Enabling or disabling SubMaster, changing the quota policy or reorganizing pools must leave the client-side data transfer protocol for VSegment unchanged.

## Core data model

The Store supplies physical segments (**psegments**). The control plane uses a **quota policy** to assign whole segments or disjoint ranges to pools. A quota defines the ranges a pool may use. The pool tracks which of those bytes are in use. Each physical byte belongs to at most one pool.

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
    KVPartition "1..*" --> "1" PartitionGroup : routes through
    KVPartition "0..1" --> "1" ResourcePool : selects
    ResourcePool "0..1" --> "0..*" Replica : MEMORY · physical extent
    ResourcePool "1" --> "0..*" VSegment : N extents each
    VSegment "0..1" --> "0..*" Replica : VSEGMENT · logical range
```

An **extent** is a contiguous range identified by a segment instance, a starting offset and a length. The arrows describe placement relationships.

- **Partition and group.** In a partitioned deployment, each KV partition has one pool. Several partitions can share a primary while retaining separate pools. A single Master can use a default pool with no partition map.
- **Pool and volume.** A pool can serve ordinary replicas before any volume exists. A VSegment reserves an ordered set of extents from one pool. It belongs to a partition only through that pool.
- **Replica.** Each `Replica` in this example follows one of two paths. `ReplicaType::MEMORY` uses a physical extent directly. `ReplicaType::VSEGMENT` uses a logical range in a volume, even when all members are in memory. A volume can outlive its last replica.

## How quota policy affects volume creation

Suppose A, B and C each register two equally sized psegments. Pool P can receive all six segments, one whole segment per host, or half of each segment. Exclusive and shared segments give P the same total capacity in this example. Whole segments preserve larger contiguous ranges. Sharing lets multiple pools use a host even when it registers only one segment.

**After quota assignment**, green and blue show the ranges available to P and Q. Both policies can be static. No volume exists yet.

![The default pool contains all six psegments. With two pools, P gets three whole psegments or half of each of the six.](modularity/quota-plan.svg)

**After volume creation**, the gold extents on A0, B0 and C0 form one volume in P. The pool boundaries have not changed.

![A VSegment uses one extent on each host. All three extents lie within pool P under every quota policy shown.](modularity/resource-pool.svg)

**The quota policy decides which ranges are eligible. The volume profile specifies how many members to reserve, their size and the stripe size.** The Master gives the volume manager an allocator restricted to the chosen pool and medium. In all three cases above it requests one extent per host and publishes the volume only after securing all three. The volume manager need not know the partition or the primary.

A pool can contain several media. **Each volume uses one medium.** The VSegment RFC starts with memory (MEM). If we add NVMe over Fabrics (NoF) and only two hosts have NoF storage, spare memory on a third host cannot complete a three-host NoF volume.

## One pool, two kinds of free space

Take the SubMaster RFC's 1,024 partitions. Keys `y` and `w` both map to PT 512 in group 1, served by M1. Each host contributes one 16 GiB segment. An even split gives the pool for PT 512 **16 MiB on each host**. Even if M1 also serves PT 511, it cannot borrow space from that pool for PT 512.

**Ordinary replicas and volume members share a single record of physical allocations.** Each step below respects the reservations made by the previous step.

1. M1 reserves the first 10 MiB of the pool's 16 MiB range on B for an ordinary replica of `y`.
2. To build volume V, M1 reserves 6 MiB on each of A, B and C. V now provides 18 MiB of logical space with 2 MiB stripes.
3. The replica of `w` occupies the first 10 MiB of V. Further writes can reuse the remaining 8 MiB without another physical allocation.

![PT 512 keeps 10 MiB free on A and C and none on B. Removing w restores all 18 MiB inside V while the three 6 MiB members remain reserved.](modularity/pool-and-volume.svg)

**After evicting `w`, can M1 place a new 6 MiB ordinary replica on B?** No. Once outstanding transfers finish, V has 18 MiB free, but B has 0 MiB free in the pool. The upper and lower bars describe the same bytes at different levels.

This is the trade-off in keeping volumes for reuse. Subsequent writes to V avoid acquiring new members, but ordinary replicas cannot use those extents until V retires. The pool can add volumes as demand grows.

## What survives a handoff?

Move group 1 from M1 to M3. M1 must lose the right to change allocations before M3 starts writing. With the same segment instances available, the handoff transfers management state without moving object data.

### With an empty volume

Restoring the key index alone would recover `y` and miss V entirely. M3 must also recover the pool's reservations, V's layout and its logical allocation state from the same recovery point. Before M3 accepts writes, B must still have **0 MiB free in this pool**, even though V has no live objects.

### With a live replica

Keep `w` in V and repeat the handoff. On the Master, `VSegmentReplicaData` holds the `VSegmentDescriptor` for `w`. The client matches that descriptor to the layout by volume ID. M3 returns the same mapping as M1.

| Record | What the client needs for `w` |
| --- | --- |
| `VSegmentDescriptor` | `vsegment_id` = V, `logical_offset` = 0, `length` = 10 MiB |
| `VSegmentLayoutEntry`, shared by replicas on V | Medium MEM, stripe size 2 MiB, mapping version and ordered members A, B, C. Each member identifies a segment instance and its physical extent. |

The client reads `[3, 7)` MiB of `w`. The stripes rotate across A, B and C. The read starts halfway through B's first stripe and ends halfway through A's second stripe.

```mermaid
flowchart TB
    R["Read w · 3–7 MiB"] --> V["V · 2 MiB stripes · A, B, C"]
    V -->|"3–4 MiB"| B["B · member offset 1 MiB"]
    V -->|"4–6 MiB"| C["C · member offset 0"]
    V -->|"6–7 MiB"| A["A · member offset 2 MiB"]
    B -->|"1 MiB"| D["Result · 4 MiB in request order"]
    C -->|"2 MiB"| D
    A -->|"1 MiB"| D
```

B's member starts just after `y`. The client adds 1 MiB to the member base supplied in the layout. It never needs to know how much space `y` occupies or where PT 512 begins.

## What the design changes

| Boundary | Proposed change |
| --- | --- |
| Physical allocation | Introduce `QuotaPolicy` to assign ranges to each `ResourcePool`. Give `VSegmentManager` only the pool's `ExtentAllocator`. It no longer needs a built-in partition allocator. |
| Placement and ownership | Keep `pool_id` and the authority to update a partition in the control plane. A volume ID is unique across pools. Changing a member extent, member order, medium or stripe mapping requires a new volume ID. |
| Client transfer | Remove `partition_id` from the new descriptor and layout. Add no `pool_id`. Record `medium` and `mapping_version` once per layout and `segment_generation` per member. Keep the current access location separate from the immutable layout. |

Existing records still need their original decoding and validation rules. Select the format by client capability. The proposal does not require live changes to the quota plan or deployment mode.

**Review check.** Run the same client transfer code with a default pool, whole-segment pools and shared-segment pools. For a fixed layout, the read above must reach the same three physical ranges and return identical bytes. If a new volume uses different ranges, the same client must be able to read it using the returned descriptor and new layout.

## Four deployment examples

Read down a column to change metadata routing. Read across a row to change replica placement. Enabling VSegment still allows ordinary replicas.

| Metadata service | `y` (`MEMORY`) | `w` (`VSEGMENT`) |
| --- | --- | --- |
| Single Master | One extent in the default pool | A volume in the default pool |
| SubMasters | One extent in the partition pool | A volume in the partition pool |

The four diagrams are independent examples. Green outlines the selected pool. Gold marks the physical space used by the replica or by its volume.

### Single Master · VSegment off

![The Master reserves 10 MiB on B in the default pool for y. A and C remain free.](modularity/layouts/ordinary-without-submaster.svg)

### SubMasters · VSegment off

![M1 reserves 10 MiB on B from the pool for PT 512. The pool for PT 511 keeps all its space.](modularity/layouts/ordinary-with-submaster.svg)

### Single Master · VSegment on

![VSegment 1 uses three extents in the default pool, one on each of A, B and C.](modularity/layouts/pool-layout-without-submaster.svg)

### SubMasters · VSegment on

![M1 serves two partitions. All three members of VSegment 1 come from the pool for PT 512.](modularity/layouts/pool-layout-with-submaster.svg)
