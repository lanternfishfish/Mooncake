# [RFC]: [Store] VSegment: striping a replica across memory segments

### Changes proposed

- **Status:** Proposal for discussion
- **Target:** `kvcache-ai/Mooncake`
- **Component:** `mooncake-store` (replica allocation, replica descriptors and client transfer submission)
- **Related:** [#5446](https://github.com/kvcache-ai/Mooncake/issues/5446)

## Summary

Today, a memory replica in the C++ Store occupies a contiguous range in one segment. A client reading that replica gets all its bytes from the same segment, even when other hosts have bandwidth to spare.

We propose **VSegment**, a logical segment backed by extents on several hosts. A single Master can create a VSegment from existing memory segments and allocate a logical range for each replica. The client maps that range to the underlying segments and transfers data directly to or from the hosts in parallel through Transfer Engine.

![The Master maps a key to one 10 MiB range in VSegment 2. One pool supplies three equal-sized extents on hosts A, B and C. Stripes rotate across members m0, m1 and m2 so one Put or Get can use all three hosts in parallel.](vsegment-rfc/overview.png)

*Figure 1. The orange lines connect VSegment 2 (VS2) to its three extents. VSegments 0 and 1 use separate extents on the same physical segments (psegments). The highlighted extents can hold many replicas.*

**Non-goals**

- Introducing a partition table, a coordination service or a new Master role.
- Adding redundancy, erasure coding or repair through striping.
- Changing the semantics of ordinary memory replicas, offload, NoF or DFS.

## Motivation

Distributing keys across hosts can increase aggregate throughput for concurrent requests. A single large Put or Get still depends on one host's bandwidth. In Figure 2 (left), the client reads all 10 MiB from host A even if B and C are idle.

With VSegment, the client reads 3 MiB from A, 3 MiB from B and 4 MiB from C in parallel. Writes follow the same layout. When the client and network have spare capacity, a single Put or Get can use the combined bandwidth of all three hosts and finish sooner.

![The same 10 MiB value occupies one contiguous range in either layout. On the right, the client splits the range at stripe and buffer boundaries, submits transfers in parallel and waits for all fragments to succeed before calling PutEnd or returning a successful Get.](vsegment-rfc/placement.png)

*Figure 2. The dark bar represents one 10 MiB value. On the right, each colored box above it represents a 2 MiB stripe. The value starts halfway through the first stripe shown and ends halfway through the last.*

## Proposed Architecture

### Data model

| Term | Meaning |
| --- | --- |
| Physical segment | Memory registered with the Store by a client. |
| Member | A contiguous extent in a physical segment, identified by the segment instance, base offset and length. |
| VSegment | An ordered set of equal-sized members presented as one logical address space. |
| Layout | The immutable mapping from logical offsets to members. It contains the member list, stripe size and mapping version. |
| Replica | A replica stored in a VSegment occupies one contiguous logical range. Its descriptor identifies that range with `(vsegment_id, logical_offset, length)`. |

The Master keeps the layout once per VSegment. A response can carry the layout alongside the replica descriptor, sharing it across entries in a batch. A client that already has the layout may reuse it. A change to the member list or stripe size creates a new VSegment ID. An endpoint that comes back under the same name must not silently take the place of an old member.

### Stripe mapping

Consider VSegment 2 (V) in Figure 1. We refer to its members m0, m1 and m2 by their hosts A, B and C. Each member contributes 64 MiB, giving V 192 MiB of logical space. With a stripe size of 2 MiB, A holds the first stripe, B the second and C the third. The pattern then repeats.

Suppose the first 3 MiB are in use. The Master allocates `[3, 13)` MiB for the 10 MiB value in Figure 2. The first 1 MiB goes to B, the next four full stripes go to C, A, B and C, and the last 1 MiB goes to A.

![One value spans logical offsets 3 to 13 MiB. Its member-relative ranges are A from 2 to 5 MiB, B from 1 to 4 MiB and C from 0 to 4 MiB.](vsegment-rfc/mapping.png)

*Figure 3. The upper scale measures offsets from the start of VSegment 2. Each lower scale starts at the base of that member's extent. A and B each hold 3 MiB of the value, and C holds 4 MiB.*

Reading `[4, 8)` MiB of the value maps to `[7, 11)` MiB in the VSegment. The client reads 1 MiB from A, 2 MiB from B and 1 MiB from C. It can submit all three reads together and place the results directly at the requested destination offsets.

For a logical byte offset `L`, stripe size `S` and member count `N`, the proposed round-robin mapping is given below.

```text
stripe        = floor(L / S)
member        = stripe mod N
segmentOffset = base[member] + floor(stripe / N) * S + (L mod S)
```

The client splits at stripe and buffer boundaries. The same mapping applies to full reads, range reads and writes.

### Creating and reusing VSegments

A resource pool defines the physical ranges available to an allocator. By default, a single pool covers all eligible memory. The Master can create all three VSegments in Figure 1 from this pool without configuring partitions.

The Master chooses a layout profile (member count, extent size and stripe size). The allocator reserves one extent on each required host from the same pool. The Master publishes the layout only after it has secured all members. If placement fails, it releases the unpublished extents.

A deployment can start with a small number of VSegments and add more as demand grows. For an object that fits the profile, the Master first looks for a suitable logical range in an existing VSegment. If none fits, it can create another VSegment from the remaining space in the pool. It can also prepare one in advance. The creation policy does not affect the client or the on-wire layout.

The Master accounts for free space at two levels.

- **Free space in a VSegment** can hold more replicas. Deleting the last object may leave an empty VSegment ready for reuse.
- **Unassigned space in the pool** can supply new members or ordinary replicas. An extent returns to the pool only when the VSegment retires.

A cluster can assign all its memory to VSegments and still have room for new objects. In a mixed deployment, ordinary allocations and member allocations must respect the same physical reservations. Evicting a striped object alone does not free space for an ordinary replica.

### Put, Get and eviction

- **Put.** On `PutStart`, the Master reserves a logical range and returns the descriptor and layout. The client calls `PutEnd` only after all fragments succeed. If a fragment fails, the client follows the existing `PutRevoke` path. A partial write must never become readable.
- **Get.** The client expands the requested range and waits for all required fragments. If a required member is unavailable, the client can try another complete replica, if one exists, or report failure.
- **Eviction.** The Master removes the object reference. The range can be reused once outstanding accesses to all its fragments have finished or can no longer reach it. Retiring a VSegment also requires draining its live references and reservations.

### Failure and recovery

Striping increases the number of hosts on which a replica can depend. In Figure 3, losing any of the three members makes a full read of the value impossible from this replica. Deployments that need additional copies should retain their replication policy.

Recovery needs both the physical reservations and the logical allocations. The Master must account for every live VSegment's members, including those of empty VSegments, before allowing physical allocations. It must then reconcile committed replica ranges and outstanding reservations before allowing logical allocations. If it cannot verify the backing segment instance or the layout, it must keep the affected ranges out of service.

## Compatibility and Rollout

We propose making VSegment opt-in and starting with memory segments. Existing callers would continue to get ordinary replicas by default. Before enabling writes to VSegments, ensure that all clients that may read these replicas can interpret the replica descriptor and the VSegment layout. Disabling new striped writes must leave existing objects readable. A downgrade to binaries without VSegment support requires first draining or converting those objects and their recovery state.

### Compatibility with SubMaster

A SubMaster can supply an allocator restricted to one pool. The allocator enforces the pool's boundaries, while the replica descriptor and client-side stripe mapping stay the same. A SubMaster can also allocate ordinary replicas with VSegment disabled.

## Validation and Acceptance Criteria

Compare ordinary memory replicas with VSegment replicas under the same workload and network topology. Start with one large Put or Get at a time to measure how much bandwidth a single request can use.

- Measure single-object bandwidth, aggregate throughput and p99 latency across object sizes and concurrency levels. Report first use separately from steady state.
- Measure Master CPU time, physical allocations, metadata bytes per object and unused capacity within VSegments.
- Verify that full and partial reads match the original bytes across stripe and buffer boundaries. Inject a failed fragment and check that a partial replica never becomes visible.
- Exercise mixed allocations, restart and member loss. Verify that no two live allocations overlap and that free logical space remains usable when all physical space has been assigned.
- Run the mapping tests with a single Master and the default pool. Repeat with disjoint pools using the same client. Verify that every member lies within the pool assigned to its VSegment. For a fixed layout, the same logical range must map to the same physical ranges.

## Open Questions

1. Should callers select striping explicitly per write, or should the Store select it by object size and placement policy?
2. In mixed deployments, should operators be able to reserve a minimum amount of memory for ordinary replicas?
3. Should the first version return layouts with each response, or is a client-side layout cache needed from the start?
