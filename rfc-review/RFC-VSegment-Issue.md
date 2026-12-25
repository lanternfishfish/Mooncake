# [RFC]: [Store] Parallel I/O for a single replica with VSegment striping

> [Chinese review draft](RFC-VSegment-Issue.zh-CN.md) · The English version is authoritative. Both drafts use the same section and figure numbers. Section 13 lists the proposed tests and open questions.

### Changes proposed

- **Status** — Draft, open for review.
- **Target** — `kvcache-ai/Mooncake`. The proposal covers replica placement, metadata responses and client transfer submission in the C++ implementation of `mooncake-store`.
- **Scope** — Add an opt-in way to stripe one memory replica across several hosts. Start with a single Master and the existing Put and Get APIs. Section 9 covers deployments with SubMasters.
- **Related work** — [VSegment striping and the partitioned metadata plane, #5446](https://github.com/kvcache-ai/Mooncake/issues/5446) · [SubMaster proposal, LinQuickDev/Mooncake#68](https://github.com/LinQuickDev/Mooncake/issues/68).

## 1. Overview

We propose **VSegment** so that a single Put or Get can use the combined bandwidth of several storage hosts. A VSegment groups equal-sized physical ranges on different hosts into one logical segment. It divides the logical segment into fixed-size stripes and maps them to the physical ranges in round-robin order.

- **The Master** reserves the ranges once when it creates a VSegment. It then allocates one contiguous logical range per replica. Many replicas can share the same layout.
- **The client** uses the replica descriptor and the VSegment layout to split a Put or Get into transfers. Transfer Engine moves the bytes directly between the client and the storage hosts.
- **The resource pool** limits which physical ranges the Master can reserve. One default pool suffices for a single Master. Partitioned deployments can use the same transfer protocol with a pool per partition.

The first version covers striping for memory replicas only. Other storage media are outside its scope. Striping preserves the configured replica count. This proposal adds no erasure coding or repair mechanism and requires no new Master role, partition table or coordination service.

## 2. Motivation

Mooncake Store currently places each memory replica in a single physical segment. All reads and writes to that replica go to one storage host. For large objects, that host's bandwidth can become the bottleneck even when other hosts have bandwidth to spare.

Our goal is to let a single Put or Get use the combined bandwidth of several storage hosts. This can reduce latency for large objects without increasing the replica count.

## 3. Terminology

| Term | Meaning |
| --- | --- |
| Physical segment (psegment) | A memory segment (`Segment`) mounted by a client in Mooncake Store. |
| Extent | A contiguous range identified by a physical segment instance, a starting offset and a length. |
| Resource pool | The storage available to an allocator. A pool may contain whole segments or ranges within them. |
| VSegment | One logical address space backed by an ordered list of equal-sized extents from a single pool. |
| Layout | The mapping from logical offsets to physical ranges. The member list, stripe size and mapping version define it. |
| Member | An extent in that list. Its position, starting at 0, determines which stripes it holds. |
| Stripe | A fixed-size logical range mapped to one member. A member holds many stripes in the example. |
| Replica | One copy of a value. An ordinary memory replica occupies an extent directly. A replica in a VSegment occupies a logical range. |

## 4. Architecture

![The Master places one 10 MiB replica in VSegment 2. Its three members occupy separate extents on hosts A, B and C.](vsegment-rfc/overview.png)

*Figure 1. The orange lines trace one replica to the three extents of VSegment 2. VSegments 0 and 1 reserve separate extents on the same segments. Object bytes travel directly between the client and the hosts.*

| Component | Responsibility | When it participates |
| --- | --- | --- |
| Master | Chooses a placement, reserves a range and tracks replica state and leases. | Metadata operations, including `PutStart` and `GetReplicaList`. |
| Pool allocator | Tracks physical reservations for ordinary replicas and VSegment members together. | Direct physical allocation, VSegment creation and retirement. |
| Client | Matches a descriptor to a layout, maps the requested range and waits for all required fragments. | Each Put or Get using a VSegment. |
| Transfer Engine | Transfers the submitted physical ranges to or from the storage hosts. | Data transfer. |

![The left side shows a single extent on A. On the right, six equal-width stripes intersect the same value and the client can transfer data to A, B and C concurrently.](vsegment-rfc/placement.png)

*Figure 2. The dark bar is one 10 MiB value. Each colored box on the right is a 2 MiB stripe labeled with its member. The replica starts halfway through the first stripe shown and ends halfway through the last.*

Both examples use a single replica. On the left, the client reads all 10 MiB from A. On the right, the client can read 3 MiB from A, 3 MiB from B and 4 MiB from C in parallel. A Put uses the same layout with the data flowing in the opposite direction.

## 5. Replica descriptor and layout

We propose keeping both placements under `Replica`. With `ReplicaType::MEMORY`, the descriptor points directly to a physical range. With `ReplicaType::VSEGMENT`, it identifies a logical range. The client uses `vsegment_id` to find the layout shared by all replicas in that VSegment.

| Proposed transfer metadata | Contents | Example from Figure 1 |
| --- | --- | --- |
| `VSegmentDescriptor` in `Replica::Descriptor` | `vsegment_id`, `logical_offset`, `length` | VSegment 2, 3 MiB, 10 MiB |
| `VSegmentLayoutEntry`, once per VSegment | `vsegment_id`, medium, stripe size, mapping version and ordered members | VSegment 2, memory, 2 MiB, round-robin mapping, m0/m1/m2 |
| Member record | Segment identity and generation, extent base offset and length | m0 occupies 64 MiB in segment 1 on A. |

These fields describe placement. The existing replica identity and status still apply. A response can return the layout alongside the descriptors and include it only once per VSegment in a batch. A client with a valid copy may reuse it.

A VSegment ID is unique across pools. Its layout is immutable. A change to the member extents, member order, medium or stripe mapping requires a new ID. The current endpoint for a member is resolved separately. Reusing an endpoint name cannot make a replacement segment the original member.

## 6. Resource pools and VSegment lifetime

### Creating a VSegment

With a single Master, the default pool covers all eligible memory. The Master chooses the member count, extent size and stripe size. It gives `VSegmentManager` an allocator restricted to this pool. To create VSegment 2, the manager reserves one 64 MiB extent on each of A, B and C. It publishes the layout only after securing all three. If any reservation fails, it releases the extents already reserved for that attempt.

A pool can serve ordinary replicas before any VSegment exists. For a write using striping, the Master first looks for a suitable logical range in an existing VSegment. If none fits, it can create another from the pool's remaining space. It can also prepare one in advance.

### Can a fully allocated pool accept another write?

Yes, if a VSegment still has a suitable logical range. Suppose the three members of VSegment 2 consume the last available physical space in the pool. They provide 192 MiB of logical capacity. If the first 3 MiB are in use, the 10 MiB write in Figure 2 leaves 179 MiB available in that VSegment.

After safe eviction of this replica, VSegment 2 has 189 MiB free again. The pool still has zero unassigned physical bytes. Even after the last replica is evicted, the Master may keep the empty VSegment for reuse. Only retiring the VSegment returns its member extents to the pool.

## 7. Stripe mapping and range reads

Let `L` be a byte offset from the start of the VSegment, `S` the stripe size and `N` the member count. For the round-robin layout, `base[i]` is the starting offset of member `i` in its physical segment.

```text
stripe        = floor(L / S)
member        = stripe mod N
segmentOffset = base[member] + floor(stripe / N) * S + (L mod S)
```

In VSegment 2, m0, m1 and m2 are on A, B and C respectively. Each 64 MiB member holds 32 stripes of 2 MiB each. The Master places the example replica at `[3, 13)` MiB. Its first 1 MiB goes to m1, four full stripes go to m2, m0, m1 and m2, and the last 1 MiB goes to m0.

![One logical range maps to member-relative ranges from 2 to 5 MiB on m0, 1 to 4 MiB on m1 and 0 to 4 MiB on m2.](vsegment-rfc/mapping.png)

*Figure 3. The upper scale starts at the beginning of VSegment 2. Each lower scale starts at the beginning of that member's extent. All ranges are half-open.*

For a read of `[4, 8)` MiB **within the value**, the client first adds the replica's 3 MiB logical offset. It then splits `[7, 11)` MiB at the stripe boundaries.

| In VSegment 2 | Relative to the member base | In the destination buffer |
| --- | --- | --- |
| `[7, 8)` MiB | m0 on A · `[3, 4)` MiB | `[0, 1)` MiB |
| `[8, 10)` MiB | m1 on B · `[2, 4)` MiB | `[1, 3)` MiB |
| `[10, 11)` MiB | m2 on C · `[2, 3)` MiB | `[3, 4)` MiB |

The client also splits at local buffer boundaries. Each fragment has a destination offset, so transfers can finish in any order. Full reads, range reads and writes use the same mapping.

## 8. Put, Get and eviction

### Put

On `PutStart`, the Master reserves a logical range and returns the descriptor and layout. The client writes directly to each host through Transfer Engine.

The sequence below totals the bytes written to each host in Figure 2. Each host may receive several fragments. The client commits the replica only after every fragment succeeds.

```mermaid
sequenceDiagram
    participant M as Master
    participant C as Client
    participant HA as Host A
    participant HB as Host B
    participant HC as Host C
    C->>M: PutStart(key, 10 MiB)
    M-->>C: Descriptor and layout for VSegment 2
    par m0
        C->>HA: 3 MiB
    and m1
        C->>HB: 3 MiB
    and m2
        C->>HC: 4 MiB
    end
    alt All fragments succeed
        C->>M: PutEnd
        M->>M: Publish the complete replica
    else Any fragment fails
        C->>M: PutRevoke
        M->>M: Revoke and defer reuse until safe
    end
```

If a fragment fails, the client follows the existing `PutRevoke` path. A partial replica must never become readable. The Master must not reuse a range while an outstanding write can still reach it.

### Get

The client obtains a committed replica descriptor, checks the requested bounds and applies Section 7 to the requested bytes. It returns success only when all required fragments have arrived. If a required fragment fails, the client can retry the read from another complete replica if one exists. Otherwise it reports failure.

### Eviction

The Master removes the replica from lookups. Its logical range is reusable only after outstanding accesses have finished or can no longer reach it. Retirement also requires draining all live references and reservations for the VSegment.

## 9. Using VSegment with SubMasters

A SubMaster handles metadata requests for the partitions it owns. The client uses its routing table to find the current owner. The owner uses the key's partition to find the storage available for placement.

### One-to-one binding between partitions and resource pools

**Each KV partition is bound to exactly one resource pool, and each pool is bound to exactly one partition.** The SubMaster quota policy assigns whole physical segments or disjoint ranges within them to partitions. The storage resources assigned to a partition form its pool.

All keys in a partition use the same pool. The pool can supply ordinary replicas and several VSegments. To create a VSegment, the owner supplies an allocator restricted to that pool. The VSegment needs no partition map or knowledge of the quota policy. The single-Master default pool in Section 6 requires no partition binding.

### A write and a change of owner

Let `w` be the key for the 10 MiB value in Figure 3. Suppose `w` maps to partition 512 (PT 512) out of 1,024 partitions. The pool for PT 512 can supply one contiguous 64 MiB extent per host in this example.

![PT 511 and PT 512 have separate pools. The owner changes from M1 to M3. The three members of VSegment 2 stay in the pool for PT 512.](vsegment-rfc/submaster.png)

*Figure 4. The example uses a group handoff. M1 initially serves both partitions. M3 takes over group 1. The pools remain bound to their original partitions.*

- **Writing `w`.** The client sends `PutStart` to M1. M1 selects VSegment 2 in the pool for PT 512 and reserves `[3, 13)` MiB. If a later write requires a new VSegment, every member must come from this pool. Even while M1 owns PT 511, it cannot use the pool for PT 511 to satisfy this write.
- **Reading `w`.** After the handoff, the client asks M3 for the replica descriptor. M3 returns the same location for `w` in VSegment 2. The client repeats the read in Figure 3 directly from A, B and C. The handoff requires no relocation of object data.

Metadata RPCs may carry a partition ID and an ownership epoch for routing and validation. The proposed transfer descriptor and layout carry neither `partition_id` nor `pool_id`. For a fixed layout and request, changing the primary or the quota policy must leave the physical ranges computed by the client unchanged.

## 10. Failure and recovery

| Event | Required behavior |
| --- | --- |
| A member becomes unavailable | A full read of the example replica requires all three members. Use another complete replica when available. Striping alone provides no recovery copy. |
| A different segment appears at a known endpoint | Check the segment instance before using the layout. Keep unverified ranges unavailable. |
| The Master restarts | Restore layouts and physical reservations, including the members of empty VSegments, before reopening physical allocation. Reconcile committed logical ranges and pending reservations before reusing logical space. |
| A partition changes owner | Prevent the former owner from committing writes or releasing ranges. The new owner must verify the segment instances, restore allocation state from a consistent recovery point and protect outstanding accesses before serving. |

The key index alone cannot restore an empty VSegment. Dropping its reservations during recovery could let an ordinary replica and a later write to that VSegment use the same physical bytes.

## 11. Compatibility and deployment

The proposed default keeps ordinary memory placement. Operators can enable striping after every client that might read a VSegment can decode its descriptor and layout. If the deployment also uses SubMasters, clients must be able to route metadata requests to the current owner.

| Layout parameter | Example | Effect |
| --- | --- | --- |
| Member count | 3 | The pool must offer extents on three distinct hosts. |
| Extent size | 64 MiB | Each host must supply a contiguous range of this size. |
| Stripe size | 2 MiB | Determines how often the mapping advances to the next member. |

The values above are illustrative. A pool with 192 MiB free in total may still be unable to create this layout if one host lacks a contiguous 64 MiB range.

Stopping new placements in VSegments must leave existing replicas readable. Before downgrading to binaries that lack VSegment support, drain or convert these replicas and their recovery state. The first version need not support changing the quota plan or deployment mode online.

## 12. Relationship to existing work

| Work | Relationship |
| --- | --- |
| [Partitioned metadata plane and VSegment striping, #5446](https://github.com/kvcache-ai/Mooncake/issues/5446) | This proposal retains the multi-host layout and client-side transfer expansion. A default pool lets the single-Master path be reviewed and deployed independently. |
| [SubMaster RFC, LinQuickDev/Mooncake#68](https://github.com/LinQuickDev/Mooncake/issues/68) · [Chinese review, #69](https://github.com/LinQuickDev/Mooncake/issues/69) | That design tracks ownership per partition. Figure 4 illustrates moving a group together. In either case the current owner manages each partition's pool, and the client maps bytes using the VSegment layout. |

## 13. Delivery, validation and open questions

### Proposed delivery order

1. Implement layout validation, member reservations and logical allocation under one Master. Exercise them alongside ordinary allocations in the default pool.
2. Add descriptor and layout handling, then full and partial transfers. Validate failure handling and recovery before enabling writes.
3. Exercise partition pools and ownership changes with the same client transfer code. Evaluate placement policy using the measurements below.

### Acceptance criteria

| Area | Test | Expected result |
| --- | --- | --- |
| Mapping | Read the full value, the range in Figure 3 and ranges crossing both stripe and buffer boundaries. Repeat with the default pool and a partition pool using the same layout. | All bytes match. The range read in Figure 3 retrieves 1, 2 and 1 MiB from m0, m1 and m2 respectively. |
| Publication | Fail the last member reservation, then separately fail one fragment of a Put. | No partial layout, leaked reservation or readable partial replica. |
| Space reuse | Fill the physical pool, evict a replica, restart with an empty VSegment and finally retire it. | Logical space remains usable even with no free physical space. No ordinary allocation overlaps a reserved member before retirement. |
| Member loss | Disconnect B during the full read in Figure 3. Reconnect a different segment under the same endpoint name. | The client retries from a complete replica or reports failure. It never reads the replacement segment through the old layout. |
| Pool isolation | Exhaust PT 512 while PT 511 has space. Repeat with whole segments and with disjoint ranges of shared segments. | No cross-pool allocation. The same client handles both plans. |
| Handoff | Repeat the read before and after Figure 4's handoff. Include an empty VSegment and delay a release from M1 until after the switch. | The same physical ranges yield the same bytes. M3 retains the partition bindings and all member reservations. M1 cannot release them. |

**Performance.** A request that fits within one stripe uses only one host. When a request spans hosts, the client must split the transfer and wait for the slowest fragment.

Compare the two placements in Figure 2 at the same replica count and network topology. Measure Put and Get separately at concurrency 1. Sweep object sizes from below one stripe to many stripe rounds, then increase concurrency. Report single-object bandwidth, aggregate throughput, p99 latency, Master CPU time, physical allocation count, metadata bytes per replica and unused capacity within VSegments. Separate first use from steady state and identify where parallel transfers start to help.

### Open questions

1. **Selection.** Should the caller request striping per write, or should the Master select it using object size and the placement policy?
2. **Capacity.** Should mixed deployments reserve a minimum amount of physical space for ordinary replicas?
3. **Layout delivery.** Is one layout per VSegment per response sufficient for the first version, or do repeated reads justify a client-side cache?

### Proposed integration points

| Area | Entry points under `mooncake-store/` |
| --- | --- |
| Placement, publication and reclamation | `src/master_service.cpp` |
| Replica location and shared layout | `include/replica.h`, `include/rpc_types.h` |
| Client lookup, range expansion and transfer submission | `src/client_service.cpp`, `src/transfer_task.cpp` |
