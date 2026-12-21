# How SubMaster and VSegment fit together

*Discussion note for the [SubMaster RFC](RFC-SubMaster.md) and the [VSegment RFC](RFC-VSegment.md).*

SubMaster distributes metadata requests across processes. VSegment lets one Put or Get use bandwidth from several hosts. **Resource pools let us combine these two features while keeping them independent.**

> **A test for modularity.** We should be able to enable or disable SubMaster, change the quota policy or reorganize pools without changing the client-side data transfer protocol for VSegment.

For example, a client may have to ask a different Master where a key lives. If the volume layout stays the same, reading the same bytes should still take it to the same physical ranges on the same hosts.

For a code review, jump to the [class changes](#class-changes), [Master fields](#master-field-changes) or [RPC fields](#rpc-field-changes).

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

### Class changes

The comparison uses `mooncake-store` at `4c23fe21`. **New** means the type is introduced by this proposal. **Adapt** keeps the existing type and changes how it works. **Reuse** keeps the listed interface. Field changes below are relative to the named record. The diagrams mark both new interfaces with `interface` and label other types `new`, `adapt` or `reuse`. The UML signs `+` and `-` mean public and private visibility.

| Change | Class or interface | Responsibility in the proposed design |
| --- | --- | --- |
| **New interfaces** | `QuotaPolicy`, `ExtentAllocator` | Plan pool grants at setup. Reserve a contiguous extent at volume creation. These interfaces have separate callers. |
| **New classes** | `ResourcePoolManager`, `ResourcePool`, `PoolAccess` | Install grants, hold a pool's resources and give an authorized caller scoped access. |
| **New class** | `MediumAllocator` | Expose ordinary and extent allocation over one set of reservations for a pool and medium. |
| **Adapt** | `PartitionQuotaPlanner`, `MasterService` | Use the existing planner behind `QuotaPolicy` for static splits. The Master acquires the selected pool before either allocation path. |
| **Adapt** | `VSegmentService`, `VSegmentManager`, `VSegmentStateCommitter` | Resolve ownership outside the manager, inject the allocator and bind persistence to the current authority. |
| **Adapt** | `VSegmentTransferPlanner` | Validate the negotiated layout and choose the I/O path by medium. Keep the stripe calculation. |
| **Reuse** | `PartitionRouter`, `AllocatorManager`, `AllocationStrategy`, `LogicalRangeAllocator` | Route metadata, supply pool-scoped candidates, place ordinary replicas and allocate logical ranges, respectively. |
| **Bypass** | `PartitionQuotaAllocator` | Stop constructing it inside `VSegmentManager`. Retain the legacy implementation during migration. No class deletion is required to introduce the pool path. |

This adds **four classes and two interfaces**. The field tables list the new data records separately. The new control-plane ID is `ResourcePoolId`. The existing `PoolId` identifies a CacheLib pool. The proposed `Medium` selector represents MEM or NoF. The existing profile field `required_medium` already specifies the requested medium.

**Jump to the field changes** · [Master](#master-field-changes) · [RPC](#rpc-field-changes) · [Migration](#migration-order)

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

### Master field changes

#### Which class owns each field?

| Owner | Change | Fields and destination |
| --- | --- | --- |
| `MasterService` | **Add field** | `pool_manager_` provides access to the active pools. Keep `segment_manager_`, `nof_segment_manager_`, `allocation_strategy_` and `vsegment_service_`. |
| `ResourcePoolManager` | **Add** | `plan_` holds the active `QuotaPlan`. `pools_` indexes pools by `pool_id`. `volume_index_` maps `vsegment_id` to its pool and medium and can be rebuilt from volume records. |
| `ResourcePool` | **Add** | `pool_id`, `allocators_` and `managers_`. Key both maps by medium. |
| `PoolAccess` | **Add** | `pool_` and `authority_` keep the pool and access context together for this request. |
| `MediumAllocator` | **Add** | `medium_`, `grants_` and `allocators_`. The extent interface uses the same reservations as `allocators()`. |
| `VSegmentService` | **Move** | Move `quota_snapshot_`, `partition_configs_` and `partition_ids_` out of the volume path. The control plane supplies bindings and grants. Replace the partition-keyed `partitions_` lookup with the selected pool's `managers_`. |
| `VSegmentManager` | **Replace** | Remove `PartitionQuotaAllocator physical_allocator_`. Inject `std::shared_ptr<ExtentAllocator> allocator_` for one pool and medium. |
| `VSegmentManager` | **Move** | Move `partition_id_`, `route_epoch_` and `owned_` to the outer ownership check. Resolve them from `PoolBinding` and current authority. Revalidate before publishing, committing or releasing, even on a background task. |
| `VSegmentManager` | **Move** | Move `config_generation_` and `quota_configs_` to pool planning. Move `quota_bytes_` to pool accounting. Derive `capacity_bytes_` for each profile without summing overlapping capacity estimates. |
| `VSegmentManager` | **Keep** | `default_profile_`, `profiles_`, `vsegments_` and `operation_vsegments_`. Keep the persistence hook `committer_`, with the outer layer supplying ownership context. |
| `ManagedVSegment` | **Add field** | Add ordered `member_handles`. Keep `profile_name`, `lifecycle`, `view` and `logical_allocator`. Persist allocation IDs in place of live handles. |

#### Configuration and recovery records

Offsets and lengths are in bytes (`uint64`). A segment instance is `(segment_id, segment_generation)`. The generation distinguishes two registrations under the same name.

| Record | Field changes | Meaning |
| --- | --- | --- |
| **New** `PoolBinding` | `partition_id` (optional), `pool_id`, `primary_id`, `route_epoch` | A lookup result. The group selects the primary and epoch. The partition selects the pool. The default pool needs no partition. |
| **New** `QuotaPlan` | `config_generation`, `policy_digest`, `grants[]` | Carry the generation and digest forward from `PartitionPhysicalQuotaSnapshot`. Convert `quotas[]` to pool grants. Keep `profile_specs` and `default_profile` in volume configuration. |
| **New** `QuotaGrant` | `pool_id`, `medium`, `segment_id`, `segment_generation`, `base_offset`, `length` | One range per grant. Resolve the old quota's `partition_id` through its binding. Omit `profile_name` so two profiles cannot each claim the same free bytes. |
| **New** `ExtentRequest` | `length`, `alignment`, `excluded_segments`, `excluded_hosts` | For V, exclude each selected host before requesting the next member. |
| **New** `ExtentHandle` | `allocation_id`, `segment_id`, `segment_generation`, `base_offset`, `length`, `reserved_length` | A move-only physical reservation. Record the full reserved range, including padding. |
| **New** `VolumeRecord` | Add `pool_id` and ordered `member_allocation_ids[]`. Carry over `profile_name` and `lifecycle`. Map `VSegmentStateSnapshot.view` to `layout` and `logical_allocation` to `logical_state`. | Keep `vsegment_id` as the record key, equal to `layout.vsegment_id`. Allocation IDs correspond to members by index. An empty volume still owns its members. |
| **Adapt** `VSegmentView` | Remove `partition_id`. Add `medium` and `mapping_version`. Keep `vsegment_id`, `mapping_algorithm`, `stripe_size`, `logical_capacity`, `members[]` and `checksum`. | Persist the stable layout. The checksum covers the revised fields. |
| **Adapt** `PSegmentExtent` | Add `segment_generation`. Keep `segment_id`, `base_offset` and `length`. | Preserve the identity of the segment instance across recovery. |
| **Unchanged** `VSegmentProfile` | Keep `name`, `required_medium`, `member_count`, `member_extent_size`, `stripe_size`, `io_alignment` and `initial_vsegment_count`. | V uses three 6 MiB MEM members with three 2 MiB stripes per member. |
| **Unchanged** `ReservationRecord` | Keep `operation_id`, `range.offset` and `range.length`. | Track pending writes separately from committed ranges. Eviction frees the object's logical range once outstanding access ends. |

**Keep the outer handoff identity.** `PartitionVSegmentSnapshot.partition_id`, `route_epoch` and `config_generation` remain in the partitioned handoff. Each volume record is checked against its pool binding. A default pool can restore a volume without inventing a partition ID.

On takeover, M3 restores the grants, then the physical reservations of ordinary replicas and all unretired volumes. It restores each volume's logical state from the same recovery point before enabling allocation. For the empty V, this leaves **0 MiB free on B and 18 MiB free inside V**. Destroying M1's stale handles must never release M3's reservations.

### RPC field changes

**Only the new format drops `partition_id`. Neither transfer record gains `pool_id`.** The operation ID and the response's layout table already exist.

| Record | Add | Remove or move | Keep |
| --- | --- | --- | --- |
| `VSegmentDescriptor` | None | Remove `partition_id`. | `vsegment_id`, `logical_offset`, `length`, `operation_id` |
| `VSegmentLayoutEntry` | `medium`, `mapping_version` | Remove `partition_id`. | `vsegment_id`, `stripe_size`, `logical_capacity`, `mapping_algorithm`, `members[]`, `checksum` |
| `VSegmentLayoutMember` | `segment_generation`, `access` | Move `endpoint` to `access.endpoint` and the MEM field `base_address` to `access.params.base_address`. | `segment_id`, `base_offset`, `length` |
| **New** `MemberAccess` | `endpoint`, `params` | Carries the two existing location values for MEM. | No prior record |
| **New** `AccessParams` | MEM uses `base_address`. Future NoF support could add `namespace_id` and `block_size`. | Select the variant by the layout's `medium`. | No prior record |
| `PutStartResult`, `GetReplicaListResponse` | None at the top level | None at the top level | `replicas` and `vsegment_layouts`, including one layout per volume. `PutStartResult.operation_id` also stays. |
| `CopyStartResponse`, `MoveStartResponse` | None at the top level | None at the top level | Keep `source`, `targets` for copy or `target` for move, and `vsegment_layouts`. Apply the same nested record changes. |

The volume ID, operation ID, segment ID and endpoint remain strings. In particular, `segment_id` is distinct from the integer `SegmentId` used elsewhere in the Store. `mapping_version` identifies the stripe mapping. The RPC format version is negotiated separately.

#### Proposed RPC classes

The client receives a descriptor per replica and one layout per distinct volume in the response. The diagram shows the proposed fields for the new format. `MemberAccess` travels with its member and can be refreshed without changing the layout.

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
    VSegmentTransferPlanner ..> VSegmentDescriptor : reads range
    VSegmentTransferPlanner ..> VSegmentLayoutEntry : finds by volume ID
    VSegmentLayoutEntry "1" *-- "1..*" VSegmentLayoutMember : members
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

### Migration order

1. **Establish a single physical allocator.** Import live ordinary allocations and all volume members before opening the new allocation path. The ordinary placement strategy can return fewer replicas than requested. Publish a volume only when all its members have been reserved.
2. **Move ownership checks first.** Use the Master's volume index for commit, abort, release and layout lookup. When only an operation ID is available, first recover the volume ID from the reservation. Route partition-specific RPCs through their request context. Keep partition identity and authority in the outer handoff record. If an old record cannot be mapped to a pool and a verified segment instance, keep the affected ranges unavailable.
3. **Enable the new records by capability.** Keep the old serializers, partition comparison and checksum for old records. Version the new descriptor, layout, snapshot and log encodings together. Old clients must never receive a layout they cannot decode. A SubMaster setting cannot select a wire version.

**Code references** · Paths are relative to `mooncake-store/`.

| Baseline definitions | Locations |
| --- | --- |
| Identifier types | `include/allocator.h:14-15 @ 4c23fe21`, `include/types.h:187-195 @ 4c23fe21` |
| Routing and allocation | `include/partition/partition_router.h:25-44 @ 4c23fe21`, `include/allocation_strategy.h:187-203 @ 4c23fe21`, `src/master_service.cpp:8094-8104 @ 4c23fe21` |
| Master dependencies | `include/master_service.h:2553 @ 4c23fe21`, `include/master_service.h:2912-2916 @ 4c23fe21` |
| Quota planning, profiles and layout | `include/vsegment/partition_quota_planner.h:71-81 @ 4c23fe21`, `include/vsegment/vsegment.h:18-41 @ 4c23fe21`, `include/vsegment/vsegment.h:79-109 @ 4c23fe21` |
| Member allocation and statistics | `include/vsegment/vsegment.h:165-203 @ 4c23fe21`, `src/vsegment/vsegment_manager.cpp:330-352 @ 4c23fe21`, `src/vsegment/vsegment_manager.cpp:1153-1182 @ 4c23fe21` |
| Manager and recovery state | `include/vsegment/vsegment_manager.h:19-37 @ 4c23fe21`, `include/vsegment/vsegment_manager.h:244-249 @ 4c23fe21`, `include/vsegment/vsegment_manager.h:268-286 @ 4c23fe21` |
| Persistence and logical ranges | `include/vsegment/vsegment_manager.h:53-92 @ 4c23fe21`, `include/vsegment/vsegment_runtime.h:37-41 @ 4c23fe21`, `include/vsegment/vsegment_runtime.h:69-100 @ 4c23fe21` |
| Volume lookup and release | `include/vsegment/vsegment_service.h:106-122 @ 4c23fe21`, `src/vsegment/vsegment_service.cpp:391-450 @ 4c23fe21` |
| Transfer records and RPC responses | `include/replica.h:216-224 @ 4c23fe21`, `include/rpc_types.h:25-48 @ 4c23fe21`, `include/rpc_types.h:73-103 @ 4c23fe21`, `include/rpc_types.h:215-244 @ 4c23fe21` |
| Layout construction and checks | `src/master_service.cpp:7393-7406 @ 4c23fe21`, `src/vsegment/vsegment.cpp:273-296 @ 4c23fe21`, `src/vsegment/vsegment_transfer.cpp:15-48 @ 4c23fe21` |
