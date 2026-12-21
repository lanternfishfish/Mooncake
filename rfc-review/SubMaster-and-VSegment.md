# How SubMaster and VSegment fit together

*Discussion note for the [SubMaster RFC](RFC-SubMaster.md) and the [VSegment RFC](RFC-VSegment.md).*

SubMaster distributes metadata requests across processes. VSegment lets one Put or Get use bandwidth from several hosts. **Resource pools let us combine these two features while keeping them independent.**

> **A test for modularity.** We should be able to enable or disable SubMaster, change the quota policy or reorganize pools without changing the client-side data transfer protocol for VSegment.

For example, a client may have to ask a different Master where a key lives. If the volume layout stays the same, reading the same bytes should still take it to the same physical ranges on the same hosts.

The [implementation sketch](#implementation-sketch) follows the same example through the allocator, RPC fields and write sequence.

## How resource pools decouple SubMaster and VSegment

The Store provides storage capacity. The **control plane** organizes that capacity into **resource pools**. For each registered physical segment (**psegment**), the **quota policy** tells the control plane whether to assign the whole segment to one pool or divide it into disjoint ranges for several pools. The diagrams below use memory segments.

With a single Master, the control plane can assign all eligible capacity to one default pool. With SubMasters, it creates one pool per KV partition. Each partition's **quota** specifies which physical ranges belong to its pool.

### How the quota policy divides psegments

Suppose hosts A, B and C each register two equally sized psegments. We can give pools P and Q equal capacity in two different ways.

- **Exclusive psegments.** Each psegment belongs entirely to one pool. On each host, P gets the first psegment and Q gets the second.
- **Shared psegments.** Several pools receive separate ranges of the same psegment. The current static quota policy splits each eligible psegment evenly among the partitions. In this example, P and Q each get half of every psegment.

**After quota assignment**, each row shows one psegment. Green marks the ranges assigned to P and blue marks those assigned to Q. No space has been reserved for a VSegment yet.

![The default pool contains all six psegments. With two pools, P gets three whole psegments or half of each of the six.](modularity/quota-plan.svg)

**After volume creation**, the gold ranges on A0, B0 and C0 are members `m0`, `m1` and `m2`. All three still belong to P. The pool boundaries stay fixed.

![A VSegment uses one extent on each host. All three extents lie within pool P under every quota policy shown.](modularity/resource-pool.svg)

Both policies can be **static**. The assignment stays fixed while use of the pool changes. Exclusive allocation keeps larger ranges together. Sharing lets several pools use a host even when it registers only one psegment. In either case, a given byte belongs to at most one pool.

### What VSegment sees

In all three cases, the Master selects P. It gives the volume manager an allocator (`ExtentAllocator`) that can reserve contiguous ranges (**extents**) only within P. To build the volume shown above, the manager asks for one extent on each of A, B and C. It needs neither the quota plan nor the identity of the primary. In a partitioned deployment, **the volume belongs to a partition through its pool**.

An ordinary replica and a volume member draw from the same free space. If an ordinary replica already occupies the first 10 MiB on B, the allocator must exclude those bytes when it selects a member on B. Once the volume exists, a write into that volume reserves logical space inside it. The pool reserves the members once, when the volume is created.

### Can a pool contain more than one storage medium?

We propose **one pool per partition, with a separate allocator for each medium**. A single Master can use the same arrangement in its default pool. The Master selects the pool and the medium, then passes the corresponding extent allocator to the volume manager. This keeps the rest of the pool management interface out of VSegment.

A pool could contain both memory (MEM) and NVMe over Fabrics (NoF) storage. **Each volume uses a single medium.** If only two hosts in P offer NoF storage, a request for a three-host NoF volume cannot use memory for the third member. Two MEM volumes with different stripe sizes still draw from the same free space in P.

The [VSegment RFC](RFC-VSegment.md) starts with memory. NoF illustrates how the design could extend to another medium. It would need its own device addressing, alignment checks and I/O submission path.

## Who serves the key, and which pool can it use?

The SubMaster RFC uses 1,024 KV partitions (PT 0–1023). In this example, each host contributes a 16 GiB psegment. An even split gives PT 512 one contiguous 16 MiB range on each host. Keys `y` and `w` both hash to PT 512. The client uses the partition's group to find the primary authorized to update the key. The primary uses the partition itself to select a pool.

```mermaid
flowchart TB
    PT["PT 512 · keys y and w"] -->|"belongs to"| G["Group 1"]
    G -->|"served by"| M["M1, later M3"]
    PT -->|"selects"| P["Pool for PT 512"]
    M -.->|"may allocate from"| P
    P -->|"one physical range"| Y["Ordinary replica of y"]
    P -->|"three member extents"| V["VSegment V"]
    V -->|"one logical range"| W["Striped replica of w"]
```

When group 1 moves from M1 to M3, the right to allocate from pool 512 changes hands. The pool and its volumes stay intact. Even if M1 also serves PT 511, a volume in pool 512 cannot borrow a member from pool 511.

## What each feature adds

| Metadata serving | Ordinary replica | Striped replica |
| --- | --- | --- |
| Single Master | Reserve a range in the default pool. | Build or reuse a VSegment in the default pool. No partition map is needed. |
| SubMasters | Reserve a range in the key's partition pool. No volume is needed. | Build or reuse a VSegment in that same partition pool. |

Read **down** a column to compare how the client finds the metadata owner and how that owner selects a pool. The replica format and transfer logic stay the same. Read **across** a row. The layout changes, but the metadata request for a given key still goes to the same process.

Each host registers one psegment in these four independent examples. Follow the green outline to see which physical ranges belong to the selected pool. In the first two diagrams, gold marks the single range on B reserved for the ordinary replica of `y`. In the last two, it marks the three members of the volume used by `w`. A pool can still serve ordinary replicas when VSegment is enabled.

### Single Master · VSegment off

![The Master reserves 10 MiB on B in the default pool for y. A and C remain free.](modularity/layouts/ordinary-without-submaster.svg)

### SubMasters · VSegment off

![M1 reserves 10 MiB on B from the pool for PT 512. The pool for PT 511 keeps all its space.](modularity/layouts/ordinary-with-submaster.svg)

### Single Master · VSegment on

![VSegment 1 uses three extents in the default pool, one on each of A, B and C.](modularity/layouts/pool-layout-without-submaster.svg)

### SubMasters · VSegment on

![M1 serves two partitions. All three members of VSegment 1 come from the pool for PT 512.](modularity/layouts/pool-layout-with-submaster.svg)

## One pool, two kinds of free space

Now place both replicas in the same pool, starting with the ordinary replica of `y`. M1 reserves 10 MiB on B. The pool for PT 512 now has 16, 6 and 16 MiB free on A, B and C respectively.

The 64 MiB members in the VSegment RFC's single-Master example would not fit here. For this pool, choose **6 MiB per member** and keep the same 2 MiB stripe size. When a striped write arrives for `w`, M1 takes three extents from the same pool to build V and reserves the first 10 MiB of its 18 MiB logical space.

![PT 512 keeps 10 MiB free on A and C and none on B. Removing w restores all 18 MiB inside V while the three 6 MiB members remain reserved.](modularity/pool-and-volume.svg)

*The upper bars show physical reservations. The lower bars show two moments in the life of the same volume. They describe the same memory at different levels.*

Evict `w` and let outstanding transfers finish. **Can M1 now place a new 6 MiB ordinary replica on B?** No. V still holds all three members. Another striped write can reuse the full 18 MiB inside V. Only retiring V would return its members to the pool. A pool can start with no volumes, add them over time and keep empty ones ready for reuse.

## Hand the group to M3 while V is empty

Suppose group 1 now moves from M1 to M3. Copying the key index alone would tell M3 about `y` and nothing about V. M3 could mistake V's 6 MiB on B for free space and give it to an ordinary replica.

| Responsibility | What must survive the handoff |
| --- | --- |
| SubMaster | The group's key metadata, outstanding operations and lease protections. Only the new primary may commit or release space after the switch. |
| Resource management | The same partition ranges and segment instances, with the reservation for `y` and all three members of V accounted for. |
| VSegment | V's identity, medium, ordered members, stripe size and logical allocation state, even with no live keys. |

SubMaster coordinates the handoff. Each module restores its own state. Once M3 takes over, only M3 can allocate or release space in the group's pools. With the original segments still available, no payload moves and the next write can reuse V.

## What does the client need to read `w`?

Repeat the handoff, this time **keeping `w` in V**. The client now asks M3 for the replica. Once it has the response, can it read `w` without consulting the partition map or the pool directory?

The client uses PT 512 and group 1 to find M3. M3 checks its authority and tracks which pool owns V. **For the transfer itself, we propose returning two records**, with a single copy of the layout shared by all replicas on V in the response.

| Record | Example for `w` | How the client uses it |
| --- | --- | --- |
| Replica descriptor (`VSegmentDescriptor`) | Volume V, logical offset 0, length 10 MiB | The client locates `w` within V. |
| Volume layout (`VSegmentLayoutEntry`) | V, medium MEM, stripe size 2 MiB, mapping version and ordered members A, B, C. Each member identifies a segment instance, a base offset and a length. | The client maps the requested bytes to members and uses the appropriate I/O path for the medium. |

**We propose removing `partition_id` from both records. Neither needs a `pool_id`.** The client joins them by `vsegment_id`, which must be unique across pools. The medium appears once in the layout. The response supplies the current endpoint for each segment instance. Moving a group leaves the volume ID and layout unchanged. Changing the members, stripe size or medium creates a new volume ID.

Existing formats that carry a partition ID need a versioned migration. Readers must still validate old layouts under the old rules. Protocol selection depends on what the reader supports, independent of the SubMaster setting.

### Check one read across three hosts

In the [pool example above](#one-pool-two-kinds-of-free-space), `w` starts at offset 0 in V. Read `[3, 7)` MiB of `w`. The first three stripes cover A, B and C in order, and the fourth returns to A. The read starts halfway through B's first stripe and ends halfway through A's second stripe.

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

The three ranges on the arrows are offsets within `w`. Each host box shows an offset from the start of that member. On B, `y` occupies the first 10 MiB of the partition's range, so the read starts **11 MiB into that range**. The client adds 1 MiB to the member base supplied in the layout. It never has to look up where PT 512 starts or how much space `y` occupies.

### How to check the protocol boundary

Use the same client transfer code for each check. These are comparisons between configurations. They do not require a live switch between deployment modes.

| Change | Expected result |
| --- | --- |
| Use a single Master with a default pool, then SubMasters with partition pools. | Metadata routing changes. The same client decodes the descriptor and layout and issues the read without a pool lookup. |
| Assign whole segments, split them into ranges or reorganize the pools. | With the same physical layout, the read reaches the same segment instances and byte ranges. If a new volume is placed elsewhere, the same client reads it using the new layout. |
| Hand group 1 from M1 to M3 with `w` still present. | Only the metadata destination changes in this example. The client still reads 1 MiB from B, 2 MiB from C and 1 MiB from A. The 4 MiB result is byte-for-byte identical. |

**If the transfer code needs the partition ID, pool ID or quota policy to work out any of those three addresses, the modules are still coupled.**

## Implementation sketch

How does M1 keep the 10 MiB reserved for `y` out of the space it gives to V? The answer determines where to put the allocator and which objects need to survive a handoff. These interfaces and field types are proposals. The diagrams omit error types and some arguments.

### One allocator per pool and medium

The control plane calls `QuotaPolicy::Plan` when assigning capacity. `ResourcePoolManager::Install` checks each range against the registered segment instance and rejects overlapping grants before exposing a pool. A grant covers either a whole segment or a subrange. Creating a pool does not create a volume.

```mermaid
classDiagram
    direction TB
    class QuotaPolicy {
        <<interface>>
        +Plan() QuotaPlan
    }
    class ResourcePoolManager {
        +Install(plan)
        +Acquire() PoolAccess
    }
    class ResourcePool {
        +PoolId pool_id
        +GetAllocator(medium)
    }
    class MediumAllocator {
        +allocators() AllocatorManager
        +extents() ExtentAllocator
    }
    class ExtentAllocator {
        <<interface>>
        +medium() Medium
        +AllocateExtent(request) ExtentHandle
    }
    class AllocationStrategy {
        +Allocate()
    }
    class VSegmentManager {
        +Create(profile)
        +StartPut()
        +CommitPut()
        +AbortPut()
    }
    ResourcePoolManager ..> QuotaPolicy : plans
    ResourcePoolManager "1" *-- "0..*" ResourcePool
    ResourcePool "1" *-- "0..*" MediumAllocator : one per medium
    MediumAllocator *-- AllocatorManager
    MediumAllocator ..|> ExtentAllocator
    AllocationStrategy ..> AllocatorManager
    VSegmentManager ..> ExtentAllocator
```

The solid diamonds indicate ownership. `MediumAllocator` implements `ExtentAllocator` and exposes an `AllocatorManager` for ordinary placement. Both paths reserve bytes through **the same underlying allocators**. Merely filtering by segment name would allow two pools sharing one segment to allocate the same bytes.

In a partitioned deployment, `PartitionRouter` locates the primary for the key. `MasterService` checks its authority and selects the pool. A single Master selects the default pool directly. Here are the two alternative paths for one MEM replica, in C++ pseudocode.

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

`PoolAccess` keeps the selected pool alive. For each (pool, medium) pair, the Master creates a `VSegmentManager` on demand. The manager receives an `ExtentAllocator` at construction. It rejects a profile whose `required_medium` differs from the allocator's medium. Profiles with different stripe sizes can reuse that manager. Each volume has a separate `LogicalRangeAllocator`. An existing volume with room for `w` needs no new physical allocation.

### State kept by the Master

Offsets and lengths are in bytes (`uint64`). `PoolBinding` is a lookup result. The Master gets the primary and epoch from the group assignment and the pool from the partition.

A segment instance is the pair `(segment_id, segment_generation)`. Reusing a name after re-registration cannot silently redirect an existing volume.

| Record | Key fields | Rule |
| --- | --- | --- |
| `PoolBinding` | `partition_id` (optional), `pool_id`, `primary_id`, `route_epoch` | The default pool needs no partition. A handoff changes authority. Check the current epoch on mutations, including release. |
| `QuotaPlan` and its grants | `config_generation`, `grants[]`. Each grant holds `pool_id`, `medium`, segment instance, `base_offset`, `length`. | A plan specifies which bytes a pool may use. Its generation changes independently of the primary's epoch. |
| `VSegmentProfile` | `name`, `required_medium`, `member_count`, `member_extent_size`, `stripe_size`, `io_alignment` | For V, request three 6 MiB MEM extents and 2 MiB stripes. Require a whole number of stripes per member. V has three per member. |
| `ExtentRequest` | `length`, `alignment`, `excluded_segments`, `excluded_hosts` | For V, exclude each selected host before requesting the next member. |
| `ExtentHandle` | `allocation_id`, segment instance, `base_offset`, `length`, `reserved_length` | A move-only handle owns a physical reservation. Persist its identity and full reserved range, including padding. |
| `VolumeRecord` | `vsegment_id`, `pool_id`, `profile_name`, `lifecycle`, `layout`, ordered `member_allocation_ids[]`, `logical_state` | Each allocation ID identifies the member at the same index. Persist the stable layout only. An empty volume still owns its members. |
| `ReservationRecord` within a volume | `operation_id`, `range.offset`, `range.length` | Track pending writes separately from committed ranges. Eviction releases the object's logical range once outstanding access ends. |

On takeover, M3 restores the grants, then the physical reservations of ordinary replicas and all unretired volumes. It restores each volume's logical state from the same recovery point before enabling allocation. For the empty V, this leaves **0 MiB free on B and 18 MiB free inside V**. Destroying M1's stale handles must never release M3's reservations.

### What crosses the RPC boundary

The client receives a descriptor per replica and one layout per distinct volume in the response. The diagram shows the proposed fields for the new format. `MemberAccess` travels with its member and can be refreshed without changing the layout.

```mermaid
classDiagram
    direction TB
    class VSegmentTransferPlanner {
        +Plan(replica, slices, layouts) VSegmentTransferPlan
    }
    class VSegmentDescriptor {
        +VolumeId vsegment_id
        +uint64 logical_offset
        +uint64 length
        +OperationId operation_id
    }
    class VSegmentLayoutEntry {
        +VolumeId vsegment_id
        +Medium medium
        +uint64 stripe_size
        +uint64 logical_capacity
        +MappingAlgorithm mapping_algorithm
        +uint32 mapping_version
        +uint32 checksum
    }
    class VSegmentLayoutMember {
        +SegmentId segment_id
        +uint64 segment_generation
        +uint64 base_offset
        +uint64 length
    }
    class MemberAccess {
        +Endpoint endpoint
        +AccessParams params
    }
    VSegmentTransferPlanner ..> VSegmentDescriptor : reads range
    VSegmentTransferPlanner ..> VSegmentLayoutEntry : finds by volume ID
    VSegmentLayoutEntry "1" *-- "1..*" VSegmentLayoutMember : ordered members
    VSegmentLayoutMember "1" *-- "1" MemberAccess : access
```

- **Identity.** `vsegment_id` is unique across pools and never reused. `operation_id` carries the existing write identity. Stripe mapping uses the logical range and layout only.
- **Integrity.** Compute `checksum` over the volume ID, medium, stripe size, logical capacity, mapping algorithm and version, and the ordered segment instances and ranges. Exclude runtime access parameters. Before submitting I/O, reject missing or conflicting layouts, stale segment instances and unsupported mapping versions.
- **Addressing.** For MEM, `params` supplies `base_address`. Add the member's segment-relative `base_offset` and the offset within the member, checking bounds and overflow. For a future NoF path, `params` could supply `namespace_id` and `block_size`. Validate alignment before converting bytes to blocks.

In the example, the quota for PT 512 starts at `512 × 16 MiB = 8 GiB`. B's member begins at `8 GiB + 10 MiB` within its segment. The first fragment starts another 1 MiB into that member. The planner therefore uses `base_address + 8 GiB + 11 MiB` on B. The descriptor contains no information about `y` or the quota split.

### Writing the first object in V

The sequence shows a successful volume creation and two outcomes for the write. The Master rechecks its authority before commit or revocation. Creation can also run in advance. In that case, the write skips the creation block.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Master
    participant V as Volume manager
    participant E as Allocator
    participant H as Hosts A, B, C
    C->>M: PutStart(w, 10 MiB)
    M->>M: Authorize, select MEM in pool 512
    M->>V: StartPut
    opt No existing volume fits
        loop One extent per host
            V->>E: AllocateExtent(6 MiB)
            E-->>V: ExtentHandle
        end
        V->>V: Publish V with all three members
    end
    V->>V: Reserve 10 MiB in V
    V-->>M: Reservation and layout
    M-->>C: Descriptor and layout
    C->>H: Write fragments in parallel
    H-->>C: Completion results
    alt All fragments succeeded
        C->>M: PutEnd
        M->>V: CommitPut
        M-->>C: Publish and acknowledge
    else Failure or timeout
        C->>M: PutRevoke
        M->>V: AbortPut
        V->>V: Delay reuse until I/O stops
    end
```

**Two failures have different consequences.** If C cannot supply a member, return the unpublished reservations on A and B. Never publish a two-member V. If a transfer fails after V has been published, abort only the reservation for `w`. Keep V's members and protect the logical range until outstanding I/O can no longer reach it. If publication is uncertain, reconcile the recorded outcome before reclaiming space.

### Adapting the existing interfaces

| Starting point in `mooncake-store` | Proposed change |
| --- | --- |
| `AllocationStrategy::Allocate` can return fewer replicas than requested (`include/allocation_strategy.h:187-203 @ 4c23fe21`). | Keep it for ordinary placement with a pool-scoped `AllocatorManager`. Use all-or-nothing allocation for a volume's members. |
| `VSegmentManager` owns a `PartitionQuotaAllocator` (`include/vsegment/vsegment_manager.h:268-275 @ 4c23fe21`). | Inject the extent allocator. Keep partition lookup and validation of primary authority outside the volume manager. |
| The descriptor and layout carry `partition_id` (`include/replica.h:216-224 @ 4c23fe21`, `include/rpc_types.h:25-48 @ 4c23fe21`). The planner compares them (`src/vsegment/vsegment_transfer.cpp:30-43 @ 4c23fe21`). | Decode old records under the old rules. Move routing for any partition-dependent RPC to its request context. Negotiate the new format separately from the SubMaster setting. Reuse the stripe calculation. |
