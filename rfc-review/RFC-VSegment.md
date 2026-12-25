# [RFC]: [Store] VSegment: striping a replica across memory segments

### Changes proposed

- **Status:** Proposal for discussion
- **Target:** `kvcache-ai/Mooncake`
- **Component:** `mooncake-store` (replica allocation, replica descriptors and client transfer submission)
- **Related:** [#5446](https://github.com/kvcache-ai/Mooncake/issues/5446)

## Summary

Today, the C++ implementation of Mooncake Store places each memory replica in a contiguous range within one memory segment. A client reading that replica gets all its bytes from the same segment, even when other hosts have bandwidth to spare.

We propose **VSegment**, a logical segment backed by extents on several hosts. A single Master can create a VSegment from existing memory segments and allocate a logical range for each replica. The client maps that range to the underlying segments and transfers data directly to or from the hosts in parallel through Transfer Engine. With SubMasters, all members come from the pool bound to the key's partition. The client uses the same data transfer protocol.

![The Master places one replica of a key in a 10 MiB logical range in VSegment 2. One pool supplies three equal-sized extents on hosts A, B and C. Stripes rotate across members m0, m1 and m2 so one Put or Get can use all three hosts in parallel.](vsegment-rfc/overview.png)

*Figure 1. The diagram shows the placement of one replica for a key. The orange lines connect VSegment 2 (VS2) to its three extents. VSegments 0 and 1 use separate extents on the same physical segments. Each VSegment can hold many replicas.*

**Non-goals**

- Introducing a partition table, a coordination service or a new Master role.
- Adding redundancy, erasure coding or repair through striping.
- Changing the semantics of ordinary memory replicas, offload, NoF or DFS.

## Motivation

Distributing keys across hosts can increase aggregate throughput for concurrent requests. A single large Put or Get still depends on one host's bandwidth. In Figure 2 (left), the client reads all 10 MiB from host A even if B and C are idle.

With VSegment, the client reads 3 MiB from A, 3 MiB from B and 4 MiB from C in parallel. Writes follow the same layout. When the client and network have spare capacity, a single Put or Get can use the combined bandwidth of all three hosts and finish sooner.

![The 10 MiB replica occupies one physical range on the left and one logical range spanning three hosts on the right. The client splits the logical range at stripe and buffer boundaries, submits transfers in parallel and waits for all fragments to succeed before calling PutEnd or returning a successful Get.](vsegment-rfc/placement.png)

*Figure 2. The dark bar represents one 10 MiB value. Each colored box on the right is a 2 MiB stripe labeled with its member. The value starts halfway through the first stripe shown and ends halfway through the last.*

## Proposed Architecture

### Data model

| Term | Meaning |
| --- | --- |
| Physical segment (psegment) | A memory segment (`Segment`) mounted by a client in Mooncake Store. |
| Extent | A contiguous range in a physical segment, identified by the segment instance, base offset and length. |
| Member | An extent assigned to a position in a VSegment. The member index determines which stripes the extent holds. |
| VSegment | An ordered set of equal-sized members presented as one logical address space. |
| Layout | The immutable mapping from logical offsets to members. It contains the member list, stripe size and mapping version. |
| Replica | An ordinary memory replica occupies one physical extent directly. In a VSegment, a replica occupies one contiguous logical range. Its descriptor identifies that range with `(vsegment_id, logical_offset, length)`. |

The Master keeps the layout once per VSegment. A response can carry the layout alongside the replica descriptor, sharing it across entries in a batch. A client that already has the layout may reuse it. A change to the member list or stripe size creates a new VSegment ID. An endpoint that comes back under the same name must not silently take the place of an old member.

### Stripe mapping

In VSegment 2, members m0, m1 and m2 occupy extents on hosts A, B and C, respectively. Each member contributes 64 MiB, for a total of 192 MiB. A **stripe** is a fixed-size logical range assigned to one member. Here each stripe is 2 MiB, so each member holds 32 stripes. Successive stripes rotate through m0, m1 and m2.

Suppose the first 3 MiB are in use. The Master allocates `[3, 13)` MiB for the 10 MiB replica in Figure 2. The first 1 MiB goes to m1, the next four full stripes go to m2, m0, m1 and m2, and the last 1 MiB goes to m0.

![The value spans logical offsets 3 to 13 MiB in VSegment 2. Its ranges relative to the start of each member are m0 from 2 to 5 MiB, m1 from 1 to 4 MiB and m2 from 0 to 4 MiB.](vsegment-rfc/mapping.png)

*Figure 3. The upper scale starts at the beginning of VSegment 2. The lower scales start at the beginning of each member. Members m0 and m1 each hold 3 MiB of the value, and m2 holds 4 MiB.*

Reading `[4, 8)` MiB of the value maps to `[7, 11)` MiB in the VSegment. The client reads 1 MiB from m0, 2 MiB from m1 and 1 MiB from m2. It can submit all three reads together and place the results directly at the requested destination offsets.

For a logical byte offset `L`, stripe size `S` and member count `N`, the proposed round-robin mapping is given below.

```text
stripe        = floor(L / S)
member        = stripe mod N
segmentOffset = base[member] + floor(stripe / N) * S + (L mod S)
```

Here `base[member]` is the starting offset of the member within its physical segment. The client splits the request at stripe and buffer boundaries. The same mapping applies to full reads, range reads and writes.

### Creating and reusing VSegments

A resource pool defines the physical ranges available to an allocator. By default, a single pool covers all eligible memory. The Master can create all three VSegments in Figure 1 from this pool without configuring partitions.

The Master chooses a layout profile (member count, extent size and stripe size). The allocator reserves one extent on each required host from the same pool. The Master publishes the layout only after it has secured all members. If placement fails, it releases the unpublished extents.

A deployment can start with a small number of VSegments and add more as demand grows. For an object that fits the profile, the Master first looks for a suitable logical range in an existing VSegment. If none fits, it can create another VSegment from the remaining space in the pool. It can also prepare one in advance. The creation policy does not affect the client or the on-wire layout.

The Master accounts for free space at two levels.

- **Free space in a VSegment** can hold more replicas. Deleting the last object may leave an empty VSegment ready for reuse.
- **Unassigned space in the pool** can supply new members or ordinary replicas. An extent returns to the pool only when the VSegment retires.

A cluster can assign all its memory to VSegments and still have room for new objects. In a mixed deployment, ordinary allocations and member allocations must respect the same physical reservations. Evicting a replica from a VSegment leaves its member extents reserved.

### Put, Get and eviction

- **Put.** On `PutStart`, the Master reserves a logical range and returns the descriptor and layout. The client calls `PutEnd` only after all fragments succeed. If a fragment fails, the client follows the existing `PutRevoke` path. A partial write must never become readable.
- **Get.** The client expands the requested range and waits for all required fragments. If a required member is unavailable, the client can try another complete replica, if one exists, or report failure.
- **Eviction.** The Master removes the object reference. The range can be reused once outstanding accesses to all its fragments have finished or can no longer reach it. Retiring a VSegment also requires draining its live references and reservations.

### Failure and recovery

Striping increases the number of hosts on which a replica can depend. In Figure 3, losing any of the three members makes a full read of the value impossible from this replica. Deployments that need additional copies should retain their replication policy.

Recovery needs both the physical reservations and the logical allocations. The Master must account for every live VSegment's members, including those of empty VSegments, before allowing physical allocations. It must then reconcile committed replica ranges and outstanding reservations before allowing logical allocations. If it cannot verify the backing segment instance or the layout, it must keep the affected ranges out of service.

### Using VSegment with SubMasters

A **SubMaster** is a Master that serves as primary for one or more groups of KV partitions. The group assignment determines which primary handles a key's metadata requests.

#### One-to-one binding between partitions and resource pools

In a partitioned deployment, **each KV partition is bound to exactly one resource pool, and each pool is bound to exactly one partition.** All keys in a partition use the same pool. A primary can manage several pools. When a group changes primary, the new primary takes over the group's pools. Each partition keeps its original pool. Without partitioning, the default pool requires no such binding.

The SubMaster quota policy assigns whole physical segments or disjoint ranges within them to partitions. The storage resources assigned to a partition form its resource pool. A pool can supply ordinary replicas and multiple VSegments. Both use the same record of physical allocations.

To create a VSegment, the primary supplies an allocator restricted to the pool bound to the key's partition. All members come from that pool, so VSegment creation needs no partition map.

#### A write and a change of primary

Let `w` denote the key for the 10 MiB value in Figure 3. Suppose it maps to partition 512 (PT 512) out of 1,024 partitions. In this example the pool for PT 512 can supply a contiguous 64 MiB extent on each of A, B and C.

![Group 1 moves from M1 to M3. All three members of VSegment 2 stay in the pool for PT 512. The client reads the same ranges from A, B and C.](vsegment-rfc/submaster.png)

*Figure 4. PT 511 and PT 512 share a primary. Each has its own pool. All three highlighted extents of VSegment 2 belong to the pool bound to PT 512.*

1. **Route.** PT 512 belongs to group 1. The client looks up the group's current primary, M1, in its cached routing table and sends `PutStart` to M1.
2. **Allocate.** M1 selects VSegment 2 from the pool for PT 512 and reserves the logical range `[3, 13)` MiB. If no existing VSegment fits, M1 can reserve three new members from the same pool and create another VSegment. It cannot borrow an extent from PT 511.
3. **Transfer.** M1 returns the replica descriptor and layout. The client writes directly to all three hosts through Transfer Engine and calls `PutEnd` once all fragments succeed.

**What changes when M3 takes over group 1?** For `Get(w)`, the client now asks M3 for the replica descriptor. M3 returns the same logical range in VSegment 2. Because VSegment IDs are unique across pools, the client can look up the layout by `vsegment_id` alone. It reads directly from the same three hosts without using `partition_id` or `pool_id` in the stripe mapping.

Before M3 serves the group, M1 must lose authority to commit writes or release ranges. M3 must verify the segment instances and restore the pool's reservations, VSegment layouts and logical allocations from a consistent recovery point. Even an empty VSegment retains its member extents.

## Compatibility and Rollout

We propose making VSegment opt-in and starting with memory segments. Existing callers would continue to get ordinary replicas by default. Before enabling writes to VSegments, ensure that all clients that may read these replicas can interpret the replica descriptor and the VSegment layout. Disabling new striped writes must leave existing objects readable. A downgrade to binaries without VSegment support requires first draining or converting those objects and their recovery state.

## Validation and Acceptance Criteria

Under the same workload and network topology, compare the two placements in Figure 2. Start with one large Put or Get at a time to measure how much bandwidth a single request can use.

- Measure single-object bandwidth, aggregate throughput and p99 latency across object sizes and concurrency levels. Report first use separately from steady state.
- Measure Master CPU time, physical allocations, metadata bytes per object and unused capacity within VSegments.
- Verify that full and partial reads match the original bytes across stripe and buffer boundaries. Inject a failed fragment and check that a partial replica never becomes visible.
- Exercise mixed allocations, restart and member loss. Verify that no two live allocations overlap and that free logical space remains usable when all physical space has been assigned.
- Run the mapping tests with a single Master and the default pool. Repeat with disjoint pools using the same client. Verify that every member lies within the pool assigned to its VSegment. For a fixed layout, the same logical range must map to the same physical ranges.
- Verify the one-to-one binding before and after the handoff in Figure 4. When PT 512 runs out of space, a write to PT 512 must never use PT 511's pool, even if both partitions have the same primary.
- With SubMasters enabled, repeat the range read in Figure 4 before and after the handoff. Verify identical physical ranges and bytes, check that M1 can no longer free a member and confirm that M3 preserves reservations for empty VSegments.

## Open Questions

1. Should callers select striping explicitly per write, or should the placement policy select it based on object size?
2. In mixed deployments, should operators be able to reserve a minimum amount of memory for ordinary replicas?
3. Should the first version return layouts with each response, or is a client-side layout cache needed from the start?
