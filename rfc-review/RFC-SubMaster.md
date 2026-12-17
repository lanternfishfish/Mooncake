# [RFC]: [Store] Scale out metadata serving with SubMasters and static partition quotas

### Changes proposed

- **Status:** Proposal for discussion
- **Target:** `kvcache-ai/Mooncake`
- **Component:** `mooncake-store` (C++ MasterService, client routing, segment management and HA)
- **Proposed PR prefix:** `[Store]`
- **Related:** [#5446](https://github.com/kvcache-ai/Mooncake/issues/5446) · [#2117](https://github.com/kvcache-ai/Mooncake/issues/2117) · [#3517](https://github.com/kvcache-ai/Mooncake/issues/3517) · [#3808](https://github.com/kvcache-ai/Mooncake/issues/3808)

## Summary

In the [C++ Store](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html), clients transfer data directly to and from storage hosts. Metadata requests still go to one active Master, even when [HA](https://kvcache-ai.github.io/Mooncake/design/store/high-availability.html) provides several standbys.

We propose letting multiple **SubMasters** serve different parts of the key space concurrently. Each runs the existing `MasterService` for the partitions it owns. A client computes the partition locally, looks up its owner in a cached map and sends the metadata RPC directly to that owner.

This RFC proposes the metadata part of [#5446](https://github.com/kvcache-ai/Mooncake/issues/5446) for independent review, with one change to allocation. **Each partition has a pool of physical ranges that ordinary memory replicas can use directly.** Moving a group changes who can allocate from its partitions' pools. Existing replicas keep their addresses.

**Non-goals**

- Changing the payload path, replica format or replication policy.
- Changing the group count online, borrowing quota between partitions or moving payloads during a change of owner.
- Adding cross-group transactions or changing the semantics of offload, NoF or DFS.

## Motivation

[#2117](https://github.com/kvcache-ai/Mooncake/issues/2117) describes a deployment with about 10,000 clients where allocator management, RPC capacity and recovery time became concerns. [#3517](https://github.com/kvcache-ai/Mooncake/issues/3517) reports several minutes of Put timeouts while adding a node.

Consider three concurrent lookups for unrelated keys. Even if the values reside on different hosts, the same Master handles all three lookups. Adding a standby improves recovery options but leaves the serving load on that Master. With three active owners, the lookups can proceed on three processes when the keys fall into different groups. A single hot key still has one owner.

![Three lookups go to one active Master today. With three groups, x, y and z route to ranks 0, 1 and 2. Only metadata RPCs are shown.](submaster-rfc/sm-routing.svg)

*Figure 1. Follow key y. Its partition is PT 512, which belongs to rank 1. The client asks SubMaster 1 for a replica descriptor and reads the value directly from the storage host.*

## Terminology

| Term | Meaning |
| --- | --- |
| KV partition (KVPT or PT) | A stable bucket of keys. Its ID also selects the physical ranges available for allocation. |
| KVPT group (rank) | A contiguous set of partitions that move and fail over together. The cluster fixes the number of groups `G` at creation, with `1 ≤ G ≤ 1024`. |
| SubMaster | A Master process serving as primary for one or more groups. A group has at most one serving primary. |
| Cache View Master (CVM) | Coordination logic embedded in each Master process. It manages roles and ownership changes. |
| Static partition quota | A set of disjoint ranges on registered physical segments. This is separate from a tenant's usage limit. |

## Proposed Architecture

| Component | Responsibility | Steady-state request path |
| --- | --- | --- |
| Store client | Route by key, group batch requests by owner and refresh cached routes | Local lookup |
| SubMaster | Serve metadata RPCs, manage leases, reserve space and evict replicas for owned groups | One RPC per single-key metadata operation |
| Resource management | Validate the static plan and restrict each allocator to its partition's ranges | Local allocation |
| Embedded CVM and ETCD | Track membership and publish durable, versioned group assignments | Background watches |
| Paired standby | Replay a group's operation log and prepare for promotion | No client RPCs |

A placement decision answers two questions. **Which process can update this key?** The group assignment selects the primary. **Which bytes can that process allocate for the key?** The partition's quota limits the allocator. A process that serves two groups still uses the pool selected by the key.

### Routing and ownership

This proposal uses 1,024 KV partitions, numbered 0–1023, with the routing model from #5446. The client and Master must agree on the effective tenant, key encoding and hash. With multi-tenancy disabled, both use the default namespace.

```text
partition_id = CRC32C(tenant, key) mod 1024
rank         = floor(partition_id × G / 1024)
owner        = cached_kvpt_groups[rank].primary
```

Only the last lookup depends on the current membership. ETCD stores one assignment per **group**. Clients watch these records in the background. A cache hit needs no ETCD lookup or proxy hop.

| Rank for G = 3 | Inclusive PT range | Initial primary | Example key |
| --- | --- | --- | --- |
| 0 | 0–341 | M0 | x → PT 64 |
| 1 | 342–682 | M1 | y → PT 512 |
| 2 | 683–1023 | M2 | z → PT 960 |

The example names stand for keys with the indicated hash results. For `y`, `floor(512 × 3 / 1024) = 1`. Replacing M1 changes one assignment. The hash, rank and physical ranges remain valid.

- **Single key.** The primary checks ownership and readiness before serving. On `KVPT_NOT_OWNED`, the client refreshes its route. On `KVPT_MIGRATING`, it backs off and retries within a budget. A timeout alone cannot establish whether a write committed.
- **Batch.** Group keys by current primary, issue the sub-batches in parallel and restore the input order. Retry only affected entries when safe.
- **Global operations.** Fan out operations such as `RemoveByRegex` to the primaries for a consistent routing view. Report incomplete coverage if a group moves or is unreachable. Never report full success after a partial scan.

### Static partition quotas

How can M0 and M1 both allocate on host B without choosing the same bytes?

Each storage client mounts its segments on the serving primaries and keeps those registrations live. Resource management publishes a common plan of non-overlapping, aligned ranges identified by segment instance, base offset and length. Each primary can see the same segment. Its allocator may reserve only the ranges assigned to the requested partition.

![Three physical segments each contribute 16 MiB to PT 512. One ordinary replica occupies 10 MiB on B. The other ranges are available for separate allocations.](submaster-rfc/sm-quota.svg)

*Figure 2. Each column represents one partition. Only nine of the 1,024 columns are shown. The enlarged bar shows the allocation within host B's highlighted range.*

In this example, each host contributes one 16 GiB segment. Dividing it evenly among 1,024 partitions gives each partition 16 MiB per host. PT 512 starts at `512 × 16 MiB = 8 GiB` in each segment.

1. **PutStart.** M1 reserves 10 MiB on B for `y` and returns the ordinary descriptor `(B, 8 GiB, 10 MiB)`.
2. **Transfer and completion.** The client writes to B through Transfer Engine and calls `PutEnd` after success. On transfer failure it follows the existing `PutRevoke` path.
3. **Get and eviction.** The current owner returns the committed descriptor. After eviction and safe reclamation, those 10 MiB become available to PT 512 on B again.

The quota is a resource pool. An ordinary replica needs one contiguous range. Even with all 48 MiB free, this example cannot place a single 20 MiB replica. Operators must size ranges for the largest ordinary replica they intend to store. Equal division is illustrative. A plan may give a partition larger ranges on fewer segments.

**Difference from #5446.** That design divides ordinary replica space by group and describes a separate per-partition quota plan for striping. We propose one partition-level allocation boundary for all memory placements. The resource manager validates and publishes a versioned plan. A primary must verify the plan and segment identities before allocating. The choice of allocator, including the work in [#6280](https://github.com/kvcache-ai/Mooncake/pull/6280), stays behind this boundary.

## SubMaster, Failover and CVM

Each Master embeds CVM. The controllers use the same role assignment rules without electing a separate coordinator. ETCD keeps liveness and ownership in separate records.

| Record | Lifetime | Purpose |
| --- | --- | --- |
| `masters/{id}` | Leased | Advertise a live process and its endpoint. |
| `kvpt_groups/{rank}` | Persistent | Retain the primary, standby, migration state, target and epoch across process failures. |

Each transition increments the epoch through an ETCD compare-and-swap (CAS). Competing changes to one version have one winner. A process that loses its authority must stop serving the group, including lookups that grant or extend read leases.

**Failover.** On primary loss, a paired standby recovers the required log prefix, verifies segment instances and rebuilds reservations. It may serve only after winning promotion, fencing the old owner and passing readiness checks. Other groups keep serving. A process can act as caretaker for several groups, but remounting segments alone cannot recover object metadata. If recovery is incomplete, keep the affected group unavailable.

**Commit-time fencing.** CAS orders ownership changes. A former primary with a stale watch can still receive a delayed `PutEnd`. Checking ownership only when the RPC arrives leaves a window for stale commits. Before enabling multiple primaries, we need a way to prevent the former owner from committing metadata or freeing allocations after it loses authority. The enforcement point remains open.

## Scale-out and Reshard

The group count and the process count can differ. With three groups and two serving processes, one process can temporarily serve two groups. A third process can take over the extra group without rehashing any keys.

The same handoff works for a planned replacement. In Figure 3, a new Master M3 takes over rank 1 from M1. Storage clients keep their segments mounted and register them with M3 before it serves.

![Rank 1 is stable on M1 at epoch 7, migrating to M3 at epoch 8 and stable on M3 at epoch 9. The same 10 MiB replica stays on host B.](submaster-rfc/sm-handoff.svg)

*Figure 3. After the switch, Get(y) goes to M3. It returns the same descriptor as M1. PT 512 still starts at 8 GiB on B.*

1. **Freeze.** Record the intent, mark rank 1 as migrating and stop new writes. Resolve outstanding mutations before export. Any read leases granted during the move must remain protected at the target.
2. **Install.** M3 durably installs the group's metadata, reconciles outstanding reservations and reconstructs allocation state against the same quota plan. It cannot serve the staged copy.
3. **Switch.** Publish the new primary by CAS. M3 starts serving once the old owner is fenced and recovery is complete. M1 drops its obsolete metadata only after confirming the switch. Cleanup must never free the live ranges now managed by M3.

If either process restarts, the durable intent and current assignment determine whether to resume the import or finish cleanup. A stale import cannot supersede a later promotion. Ranges exposed to outstanding transfers must remain reserved until the transfers can no longer access them.

### Compatibility with VSegment

SubMaster works with ordinary replicas alone. If VSegment is enabled, it can acquire members incrementally through the same partition-scoped allocator. Its layouts and allocation state move with the group. The client continues to use the same stripe mapping.

## Delivery Plan

1. Introduce deterministic routing and versioned group assignments. Keep the single-Master path as the default.
2. Add partition-scoped allocation, segment registration, route refresh and batch fan-out. Verify ordinary replicas with disjoint pools.
3. Integrate CVM, standby recovery and commit fencing before enabling concurrent primaries. Add resumable reshard and operational tooling.

## Validation and Acceptance Criteria

- With partitioning disabled, run the existing Store tests against one Master and one unrestricted pool. Verify group boundaries for every partition ID and consistent hashing across clients.
- Compare metadata throughput and p99 latency for `G = 1, 2, 4, 8` under uniform and skewed keys. Report client fan-out, segment heartbeat cost and stranded capacity. Check for zero per-request ETCD route lookups in steady state.
- Allocate concurrently on the same segments from different owners. Check for overlap, out-of-pool allocation and false success when no contiguous range fits.
- Delay an old primary's watch and a pending `PutEnd` past promotion. Race two promotion attempts. Only one may win, and the previous owner must be unable to commit or release the new owner's ranges.
- Interrupt each reshard stage and retry recovery. Check that `y` retains its descriptor and contents, that groups 0 and 2 remain available, and that a lost or remounted segment cannot silently alias old data.

## Compatibility and Rollout

Keep the existing single-Master deployment as the default. With partitioning off, one effective partition uses the full eligible pool. The `G = 1` compatibility path needs no physical subdivision. Before enabling multiple groups, upgrade clients, install a consistent quota plan and verify fencing. Reject clients that cannot route by group. Changing `G` or the plan, including rollback to a single owner with one unrestricted pool, requires an offline rebuild in the first release.

## Open Questions

1. Where can the metadata commit path enforce the current epoch without adding an ETCD round trip to each request?
2. What range sizes and placement policy should the default planner use to limit stranded capacity while accommodating large replicas?
3. How should strict tenant-wide limits and shared object-group leases be enforced when related keys route to different primaries? Until those guarantees are available, which combinations should multi-group mode reject?
