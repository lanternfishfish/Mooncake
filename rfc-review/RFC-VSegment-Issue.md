# [RFC]: [SubMaster] VSegment striping for parallel I/O on one memory replica

> Sub-RFC of [LinQuickDev/Mooncake#68](https://github.com/LinQuickDev/Mooncake/issues/68) · [Parent RFC in Chinese, #69](https://github.com/LinQuickDev/Mooncake/issues/69) · [Chinese review draft of this proposal](RFC-VSegment-Issue.zh-CN.md). The English text is authoritative.

### Changes proposed

- **Status** — Draft for discussion in `kvcache-ai/Mooncake`.
- **Scope** — Define how the VSegment submodule in SubMaster places a memory replica across several Mooncake Store instances and how the C++ client transfers its bytes.
- **Dependency** — The parent RFC defines partition ownership, routing, admission, replication of metadata and recovery. This proposal uses those mechanisms and keeps the existing Put and Get APIs.
- **Review focus** — The placement unit, the descriptor returned by the owner, the stripe mapping and the state that must survive a change of owner.

## 1. Overview

The SubMaster that owns a partition decides where to place each replica. With **VSegment**, it can allocate a single logical range backed by memory on several hosts. The client uses the layout returned by the owner to transfer different parts of that replica in parallel.

VSegment runs inside SubMaster. The partition determines who may allocate space, which registered Segments may supply it and which allocation records the standby must recover. Transfer Engine moves object bytes directly between the client and the Stores.

The first version covers memory replicas only. Striping preserves the configured replica count and adds no redundancy. Other storage media, erasure coding and repair are outside the scope of this proposal.

## 2. Motivation

Mooncake Store currently places each ordinary memory replica in a single physical segment. All reads and writes to that replica go to one storage host. For large objects, that host's bandwidth can become the bottleneck even when other hosts have bandwidth to spare.

Our goal is to let a single Put or Get use the combined bandwidth of several storage hosts. This can reduce latency for large objects without increasing the replica count.

## 3. Terminology

| Term | Meaning in this RFC |
| --- | --- |
| Partition | One of the 1,024 units of routing, ownership and recovery defined in the parent RFC. PT 512 denotes partition 512. |
| Owner / standby | The owner serves metadata requests for a partition. A standby replays its OpLog to maintain a recoverable copy of its metadata. |
| Segment / extent | A Segment is a physical memory region registered by a Store. An extent is a contiguous range within that Segment. |
| Partition quota | The ranges of each Segment that the control plane assigns to a partition for allocation. |
| VSegment | A logical address space managed within one partition. Its layout lists equal-sized extents in a fixed order. |
| Member | One extent in the layout. Its index is zero-based. Member m0 in the example spans 64 MiB. |
| Stripe | A fixed-size slice of the logical address space backed by a slice of one member. A 64 MiB member holds 32 stripes of 2 MiB each. |
| Replica / transfer fragment | A replica is one copy of the value. For VSegment I/O each fragment must fit within one stripe and one local buffer slice. |

## 4. Architecture

### Deployment in Mooncake Store

![The single active Master is on the left. On the right, each SubMaster manages VSegment state by partition and the Mooncake Store client plans transfers to three Stores.](vsegment-subrfc/deployment.png)

*Figure 1. Adapted from the [SubMaster deployment view](https://github.com/LinQuickDev/Mooncake/issues/68). On the right, VSegmentService selects the VSegmentManager for the partition. In the client, VSegmentTransferPlanner maps the replica to stripes and TransferSubmitter submits the transfers to Transfer Engine.*

Each `mooncake_master` process running in `submaster` mode embeds a CVM. The leader CVM publishes ownership. M1 owns PT 512 and M3 is its standby. M3 can simultaneously own other partitions. The three Stores in this example run on different hosts.

| Process | Modules and responsibilities |
| --- | --- |
| Mooncake Store client | `Client` calls `MasterClient` for metadata. `PartitionRouter` resolves the owner locally. `VSegmentTransferPlanner` builds a plan and `TransferSubmitter` submits it to Transfer Engine. |
| SubMaster M1 | `MasterService` checks that the partition can serve the request. `VSegmentService` selects its `VSegmentManager`, which owns the layouts, member reservations and logical allocations for PT 512. |
| SubMaster M3 | Replays object and VSegment changes for PT 512. It may serve this partition only after the handoff and readiness checks in the parent RFC. |
| Stores A, B and C | Register their Segments and expose data through Transfer Engine endpoints. The control plane assigns partition quotas against the registered Segments. |

### Logical view of a request

![The left panel traces a key through M1, the owner of partition 512, to VSegment 2 and three physical Segments. The right panel shows how the stripes of one object map to m0, m1 and m2.](vsegment-subrfc/mapping-overview.png)

*Figure 2. The three orange extents on the left form VSegment 2. On the right, the stripes that hold the object are colored by member. The object occupies one contiguous logical range, with its bytes distributed across hosts A, B and C.*

1. Under the default tenant, `CRC32C("kv-527")` is `0x15816e00`. The low 10 bits give `partition_id = 512`. For other tenants the hash input is `tenant_id + NUL + key`.
2. `MasterClient` looks up PT 512 in the local routing table. It sends the metadata RPC to M1. On a cache hit, this lookup requires no etcd round trip.
3. For a Put, M1 reserves a logical range in a VSegment belonging to PT 512. For a Get, it looks up the committed replica. In either case the response includes the placement and the layout needed to reach the Stores.

## 5. Replica descriptor and layout

Both placements use `Replica`. A `ReplicaType::MEMORY` descriptor points to a physical range. A `ReplicaType::VSEGMENT` descriptor identifies a logical range within a VSegment.

**Keep `partition_id` in both `VSegmentDescriptor` and `VSegmentLayoutEntry`.** The descriptor records where the replica was allocated. The owner can change while the partition and the location of the replica stay the same.

| Structure | Fields | Purpose |
| --- | --- | --- |
| `VSegmentDescriptor` in `Replica::Descriptor` | `partition_id`, `vsegment_id`, `logical_offset`, `length`, `operation_id` | Locate one replica in its partition and associate the write with its reservation. |
| `VSegmentLayoutEntry` | `partition_id`, `vsegment_id`, `stripe_size`, `logical_capacity`, `mapping_algorithm`, `checksum`, `members` | Describe the mapping shared by replicas in this VSegment. |
| `VSegmentLayoutMember` | `segment_id`, `base_offset`, `length`, `endpoint`, `base_address` | Describe the reserved extent and the current access information resolved by the owner. |

The numbers in Figure 2 are example identifiers. The C++ descriptor stores `partition_id` and `vsegment_id` as strings. The owner can send a layout once per VSegment in a batch. The client finds the layout by `vsegment_id` and checks its `partition_id` against the descriptor. A missing layout, a partition mismatch or an invalid layout must stop the transfer before submission. The member order and extent locations remain fixed for the lifetime of the VSegment. The owner obtains current endpoints from the mounted Segment view.

The partition `epoch` governs authority to mutate state. Interfaces carrying routing context validate it under the parent RFC. The stripe calculation uses the layout and the logical offset. Neither the identity of the current owner nor its epoch enters that calculation.

## 6. Allocation within a partition

### Creating a VSegment

The owner uses the partition's Segment view and quota to select eligible physical ranges. When several partitions share a Segment, the ranges assigned to different partitions must be disjoint. In the example, the manager for PT 512 reserves one 64 MiB extent on each of A, B and C. It publishes VSegment 2 only when all three reservations succeed. If a reservation fails, the manager releases the unpublished extents from that attempt.

More than one VSegment can belong to PT 512. On a write, the manager first looks for a suitable free logical range. If none fits, it may create another VSegment within the partition quota. A write to PT 512 cannot use physical ranges assigned to PT 511, even if the same SubMaster later owns both partitions.

### Physical reservations and logical free space

The three members provide 192 MiB of logical capacity. Suppose they consume all remaining eligible physical space and the first 3 MiB of VSegment 2 are occupied. A 10 MiB write at `[3, 13)` MiB leaves 179 MiB available for later writes.

Safely reclaiming that replica restores 189 MiB of logical space. Its member extents remain reserved. The manager can reuse an empty VSegment and returns its extents to the partition only on retirement.

## 7. Stripe mapping

Each column in the upper right of [Figure 2](vsegment-subrfc/mapping-overview.png) represents one round. Reading each column from m0 to m2 and proceeding left to right gives the logical order of the stripes in VSegment 2.

With 2 MiB stripes, the first round places stripes 0, 1 and 2 on m0, m1 and m2 respectively. Stripe 3 begins the next round. It follows stripe 0 on m0, at offset 2 MiB within that member and logical offset 6 MiB in the VSegment.

Let `L` be a logical byte offset in the VSegment, `S` the stripe size and `N` the number of members. Let `base[i]` be the starting offset of member `i` in its physical Segment. Round-robin mapping first identifies the stripe and member, then locates the byte within the Segment.

```text
stripe        = floor(L / S)
member        = stripe mod N
memberOffset  = floor(stripe / N) * S + (L mod S)
segmentOffset = base[member] + memberOffset
```

## 8. Put and Get in Mooncake Store

### Reserving space on the owner

The following sequences show the main C++ modules for the single-replica example. They omit RPC wrappers, abbreviate argument lists and show a layout cache miss on the owner.

```mermaid
sequenceDiagram
    participant C as Client::Put
    participant MC as MasterClient
    participant MS as MasterService (M1)
    participant VS as VSegmentService
    participant VM as VSegmentManager (PT 512)
    C->>MC: PutStart(kv-527)
    MC->>MC: PartitionRouter resolves PT 512 to M1
    MC->>MS: PutStart
    MS->>MS: Check ownership and readiness
    MS->>VS: StartPutReplicasOwned
    VS->>VM: StartPut
    VM-->>VS: Reservation in VSegment 2
    VS-->>MS: VSegmentDescriptor
    MS->>VS: LoadView
    VS-->>MS: VSegment 2 view for PT 512
    MS-->>MC: PutStart result with layout
    MC-->>C: Replica descriptor and layout
```

At this point the bytes have not yet been written. The owner keeps the reservation pending. Readers cannot see the replica yet.

### Transferring bytes and finishing the write

```mermaid
sequenceDiagram
    participant C as Client::Put
    participant P as VSegmentTransferPlanner
    participant S as TransferSubmitter
    participant T as Transfer Engine
    participant MC as MasterClient
    C->>P: Plan
    P->>P: Check partition_id and layout
    alt Invalid descriptor or layout
        P-->>C: Reject before submission
        C->>MC: PutRevoke
    else Valid plan
        P-->>C: Fragments with endpoints and offsets
        C->>S: submitVSegment
        S->>T: submitTransfer
        S-->>C: TransferFuture
        Note over S,T: Concurrent writes to Segments 1, 2 and 3
        C->>C: Wait for the transfer result
        alt All fragments succeeded
            C->>MC: PutEnd
        else A required fragment failed
            C->>MC: PutRevoke
        end
    end
```

`MasterClient` routes the final RPC to the owner. `MasterService` uses `VSegmentService::CommitPutOwned` or `VSegmentService::AbortPutOwned` to finish the reservation. A successful transfer alone does not publish the replica. A failed transfer must never expose a partial value.

### Reading the replica

In the example from Section 6, the 10 MiB replica of `kv-527` starts at logical offset 3 MiB. It occupies the last 1 MiB of stripe 1, all of stripes 2 through 5 and the first 1 MiB of stripe 6. A full Get can read 3 MiB from A, 3 MiB from B and 4 MiB from C in parallel. A Put uses the same layout in the opposite direction.

`Client` obtains the committed descriptor and layout through `MasterClient::GetReplicaList`. The planner splits the Get at stripe and local buffer boundaries. `TransferSubmitter` submits the reads to Transfer Engine. Each fragment carries its destination buffer offset, so fragments can complete in any order. The client returns success only after every required fragment has arrived. If a required member is unavailable, the client can retry from another complete replica when one exists.

## 9. Partition handoff

Suppose M3 takes over PT 512 from M1 while the Stores and their registered memory remain healthy. PT 511 keeps its own assignment. The parent RFC governs the write barrier, fencing, replay and route publication.

| State for `kv-527` | Before | After M3 is ready |
| --- | --- | --- |
| Metadata RPC target | M1 | M3 |
| Partition and epoch | PT 512, `e` | PT 512, a newer epoch |
| Committed replica | VSegment 2, `[3, 13)` MiB | VSegment 2, `[3, 13)` MiB |
| Full Get of `kv-527` | A · 3 MiB, B · 3 MiB, C · 4 MiB | A · 3 MiB, B · 3 MiB, C · 4 MiB |

M3 reconstructs the partition's VSegment layouts, member reservations and logical allocations together with the key metadata. Once M3 verifies the backing Segments, it can return the original placement with the current access information. This handoff requires no copy of the object bytes. A delayed commit or release from M1 must not mutate the transferred state.

## 10. Failure, recovery and reclamation

The partition OpLog and snapshots must describe a consistent point for object metadata and VSegment state. A key index alone cannot reconstruct a reserved but empty VSegment.

| Event | Required behavior |
| --- | --- |
| Stale route or partition in transition | Apply the parent RFC's refresh or backoff rules. Resolve an uncertain write outcome before retrying an operation that may have committed. |
| Restart or standby promotion | Recover member reservations before physical allocation. Reconcile live logical ranges and pending writes before reuse. Keep unverified ranges unavailable. |
| Store loss or replacement | Honor Store isolation. The same endpoint name alone cannot identify the original Segment instance. If the data is gone, replaying the metadata cannot recreate it. |
| Eviction or failed write | Prevent new access to the old placement. Reuse bytes only after outstanding transfers have finished or can no longer reach them. |
| VSegment retirement | Drain all references and reservations before releasing any member extent. A cold reset follows the parent RFC's generation and reclamation rules. |

### Failure blast radius

If the entire replica of `kv-527` resides on A, a full Get depends only on A. In Figure 2, the stripes span A, B and C. Losing any one of these hosts prevents a full read from that replica.

![With only host A unavailable, full Gets fail for 100 of 300 objects under ordinary placement and all 300 under striping.](vsegment-subrfc/failure-blast-radius.png)

*Figure 3. Each row shows the placement of one object in a group of 100. On the right, several VSegments use the same three hosts. Each 6 MiB replica occupies one round of three 2 MiB stripes.*

A holds 600 MiB in both cases. Losing access to those bytes prevents full reads of 100 objects on the left and 300 on the right. The ratio depends on the placement of the VSegments and the stripes each replica spans.

**Partition quotas and failure domains.** If PT 511 and PT 512 use disjoint ranges of the same Segment, a failure of that Segment can affect both partitions. The control plane could assign the entire Segment to PT 512 when setting quotas. This confines a failure of that Segment alone to PT 512, at the cost of leaving any spare capacity on it unavailable to other partitions. To limit the impact of a host failure, the quota policy must consider all Segments on that host together.

Varying the host sets across VSegments can reduce the number of objects that depend on any one host. Two replicas of one object can still depend on the same host even if they occupy different VSegments. For example, if the replicas span {A, B, C} and {A, D, E}, losing A prevents a full read of either replica.

## 11. Deployment and compatibility

Deploy SubMaster as described in the parent RFC. Enable striped placement only after every potential owner and standby can recover the partition state and all readers can decode the descriptor and layout. Existing memory placements keep their current interpretation.

| Parameter | Example | Consequence |
| --- | --- | --- |
| Member count | 3 | The example needs three eligible Segments on different hosts. |
| Member extent size | 64 MiB | Each Segment must supply a contiguous 64 MiB range within PT 512's quota. |
| Stripe size | 2 MiB | Each member contains 32 stripes. Its length must be a multiple of the stripe size. |

These values illustrate the layout. Stopping new striped placements must leave existing replicas readable. Before a downgrade to a version without VSegment support, drain or convert those replicas and their recovery state.

## 12. Relationship to existing work

| Reference | Scope |
| --- | --- |
| [SubMaster #68](https://github.com/LinQuickDev/Mooncake/issues/68) · [Chinese #69](https://github.com/LinQuickDev/Mooncake/issues/69) | Parent RFC. Its partition routing, ownership, Segment registration, fencing and recovery rules apply here. This sub-RFC specifies the allocation and transfer of one memory replica within that design. |
| [Partitioned metadata plane and striping #5446](https://github.com/kvcache-ai/Mooncake/issues/5446) | Earlier motivation and multi-host layout. The example here follows the parent's per-partition ownership model. |

## 13. Delivery, validation and open questions

### Suggested order

1. Validate quota boundaries, reservation rollback and recovery of VSegment state for one partition.
2. Exercise end-to-end Put and Get through the C++ client, including submission and completion failures.
3. Repeat under owner changes and Store isolation. Compare ordinary and striped placement with the same replica count and network topology.

### Acceptance criteria

| Test | Expected result |
| --- | --- |
| Route `kv-527` under the default tenant. | The client derives PT 512 and initially sends metadata RPCs to M1. Object bytes go to the registered Segments. |
| Pair the descriptor for PT 512 with a layout for PT 511. | Planning fails before any Transfer Engine request. |
| Exhaust PT 512's quota or fail the last member reservation. | No allocation crosses into PT 511. No incomplete layout or leaked reservation remains. |
| Put and Get the 10 MiB object from Section 8. Repeat with a local buffer boundary inside a stripe. | The returned value matches the original byte for byte. Both directions transfer 3 MiB on A, 3 MiB on B and 4 MiB on C. |
| Fail a fragment or replace a Store at the same endpoint. | No partial replica becomes readable. The old layout cannot authorize access to replacement memory. |
| Isolate host A in Figure 3 while B, C and the metadata service remain available. | Full Gets fail for exactly 100 objects with ordinary placement and 300 with striping. No partial value is returned as a successful Get. |
| Promote M3 with a live replica, an empty VSegment and a pending write. | M3 preserves the verified placement and accounts for all reservations. M1 cannot free them. In-flight writes cannot corrupt a reused range. |

**Performance.** Measure Put and Get separately at concurrency 1, then increase concurrency. Test objects that fit in one stripe and objects that span multiple rounds. Report single-object bandwidth, throughput, p99 latency, owner CPU time, metadata bytes and unused VSegment capacity. Separate creation costs from steady state. Identify when parallelism offsets the cost of splitting and waiting for the slowest fragment.

### Open questions

1. Should callers request striping explicitly, or should the owner select it using object size and placement policy?
2. How much free logical capacity should trigger preparation of another VSegment within a partition's quota?
3. Is one layout per VSegment per response sufficient, or would repeated reads justify a client layout cache with explicit invalidation?

### Implementation references

The module names below refer to the [C++ implementation referenced by the parent RFC](https://github.com/LinQuickDev/Mooncake/tree/d7267916fb0a54d3bce4fce7d46be92ad4d6c07f/mooncake-store). The acceptance criteria above are proposed tests.

| Area | Entry points under `mooncake-store/` |
| --- | --- |
| Routing and owner RPCs | `src/master_client.cpp`, `src/partition/partition_router.cpp`, `src/master_service.cpp` |
| Partition allocations | `src/vsegment/vsegment_service.cpp`, `src/vsegment/vsegment_manager.cpp` |
| Descriptor and layout | `include/replica.h`, `include/rpc_types.h` |
| Mapping and submission | `src/client_service.cpp`, `src/vsegment/vsegment_transfer.cpp`, `src/vsegment/vsegment_runtime.cpp`, `src/transfer_task.cpp` |
