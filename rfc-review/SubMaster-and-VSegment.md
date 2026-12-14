# How SubMaster and VSegment fit together

*Discussion note for the [SubMaster RFC](RFC-SubMaster.md) and the [VSegment RFC](RFC-VSegment.md).*

SubMaster distributes metadata requests across processes. VSegment lets one Put or Get use bandwidth from several hosts. **Resource pools let us combine these two features while keeping them independent.**

**SubMaster determines who can update a key. Quota policy assigns whole physical segments or ranges within them to pools. VSegment takes all its members from one pool.**

## How resource pools decouple SubMaster and VSegment

Storage clients register physical memory segments (**psegments**) with the Store. The **quota policy** determines how to divide this memory among partitions. Each partition's **quota** specifies the physical ranges it can use. The Store makes those ranges available to ordinary replicas and VSegments through a **resource pool**.

With a single Master, one default pool can cover all eligible memory. With SubMasters, each KV partition has its own pool. In both cases, the Store selects a pool before placing a replica.

### How the quota policy divides psegments

Suppose hosts A, B and C each register two equally sized psegments. We can give pools P and Q equal capacity in two different ways.

- **Exclusive psegments.** Each psegment belongs entirely to one pool. On each host, P gets the first psegment and Q gets the second.
- **Shared psegments.** Several pools receive separate ranges of the same psegment. The current VSegment design uses a static quota that splits every eligible psegment evenly among the partitions. In this example, P and Q each get half of every psegment.

![The default pool gets all six psegments. With two pools, P gets three whole psegments or half of each of the six. In every case P can supply one member on each host.](modularity/resource-pool.svg)

*Each row is a registered psegment. Green identifies the selected pool P and blue identifies Q. Gold marks the three members of a VSegment created later within P.*

Both policies can be **static**. The assignment stays fixed while use of the pool changes. Exclusive allocation keeps larger ranges together. Sharing lets several pools use a host even when it registers only one psegment. In either case, a given byte belongs to at most one pool.

### What VSegment sees

**A VSegment belongs to a partition through its pool.** In all three cases, VSegment takes one member from P on each host. It needs no knowledge of how P was formed or which SubMaster serves the partition.

A pool can serve ordinary replicas with no volumes at all. The Store can add VSegments to the pool as demand grows.

## Two decisions for the same key

For the rest of this note, use the SubMaster RFC's example. KV partition (PT) 8192 receives one contiguous 16 MiB range on each host. Keys `y` and `w` both hash to PT 8192. The client uses the partition's group to find the current primary. The primary uses the partition itself to select a pool.

```mermaid
flowchart TB
    PT["PT 8192 · keys y and w"] -->|"belongs to"| G["Group 1"]
    G -->|"served by"| M["M1, later M3"]
    PT -->|"selects"| P["Pool for PT 8192"]
    M -.->|"may allocate from"| P
    P -->|"one physical range"| Y["Ordinary replica of y"]
    P -->|"three member extents"| V["VSegment V"]
    V -->|"one logical range"| W["Striped replica of w"]
```

When group 1 moves from M1 to M3, the right to allocate from pool 8192 changes hands. The pool and its volumes stay intact. Even if M1 also serves PT 8191, a volume in pool 8192 cannot borrow a member from pool 8191.

## What each feature adds

| Metadata serving | Ordinary replica | Striped replica |
| --- | --- | --- |
| Single Master | Reserve a range in the default pool. | Build or reuse a VSegment in the default pool. No partition map is needed. |
| SubMasters | Reserve a range in the key's partition pool. No volume is needed. | Build or reuse a VSegment in that same partition pool. |

Read **down** a column. The Store changes how it finds the owner and selects the pool. The replica format and transfer logic stay the same. Read **across** a row. The layout changes, but the metadata request for a given key still goes to the same process.

## One pool, two kinds of free space

M1 places a 10 MiB ordinary replica of `y` on B. The pool for PT 8192 now has 16, 6 and 16 MiB free on A, B and C respectively.

The 64 MiB members in the VSegment RFC's single-Master example would not fit here. For this pool, choose **6 MiB per member** and keep the same 2 MiB stripe size. When a striped write arrives for `w`, the Store builds V from three members and reserves the first 10 MiB of its 18 MiB logical space.

![PT 8192 keeps 10 MiB free on A and C and none on B. Removing w restores all 18 MiB inside V while the three 6 MiB members remain reserved.](modularity/pool-and-volume.svg)

*The upper bars show physical reservations. The lower bars show two moments in the life of the same volume. They describe the same memory at different levels.*

Evict `w` and let outstanding transfers finish. **Can M1 now place a new 6 MiB ordinary replica on B?** No. V still holds all three members. Another striped write can reuse the full 18 MiB inside V. Only retiring V would return its members to the pool. A pool can start with no volumes, add them over time and keep empty ones ready for reuse.

## Hand the group to M3 while V is empty

Suppose group 1 now moves from M1 to M3. Copying the key index alone would tell M3 about `y` and nothing about V. M3 could mistake V's 6 MiB on B for free space and give it to an ordinary replica.

| Responsibility | What must survive the handoff |
| --- | --- |
| SubMaster | The group's key metadata, outstanding operations and lease protections. Only the new primary may commit or release space after the switch. |
| Resource management | The same partition ranges and segment instances, with the reservation for `y` and all three members of V accounted for. |
| VSegment | V's identity, ordered members, stripe size and logical allocation state, even with no live keys. |

SubMaster coordinates the handoff. Each module restores its own state. Once M3 takes over, only M3 can allocate or release space in the group's pools. With the original segments still available, no payload moves and the next write can reuse V.

**A practical review test** is to repeat the handoff with `w` still present. The client's metadata RPC should go to M3. Given the same layout and logical range, it should compute exactly the same fragments on A, B and C. Neither the primary's address nor the group number belongs in the stripe calculation.
