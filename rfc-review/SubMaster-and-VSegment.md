# How SubMaster and VSegment fit together

*Discussion note for the [SubMaster RFC](RFC-SubMaster.md) and the [VSegment RFC](RFC-VSegment.md).*

SubMaster distributes metadata requests across processes. VSegment lets one Put or Get use bandwidth from several hosts. **Resource pools let us combine these two features while keeping them independent.**

> **A test for modularity.** We should be able to enable or disable SubMaster, change the quota policy or reorganize pools without changing the client-side data transfer protocol for VSegment.

For example, a client may have to ask a different Master where a key lives. If the volume layout stays the same, reading the same bytes should still take it to the same physical ranges on the same hosts.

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

**We propose removing `partition_id` from both records. Neither needs a `pool_id`.** The client joins them by `vsegment_id`, which must be unique across pools. The medium appears once in the layout. The client resolves each member's current endpoint using its segment identity. Moving a group leaves the volume ID and layout unchanged. Changing the members, stripe size or medium creates a new volume ID.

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
