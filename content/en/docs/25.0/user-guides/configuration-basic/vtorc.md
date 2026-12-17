---
title: VTOrc
weight: 8
---

VTOrc is the automated fault detection and repair tool of Vitess. It started off as a fork of the [Orchestrator](https://github.com/openark/orchestrator), which was then custom-fitted to the Vitess use-case running as a Vitess component.
An overview of the architecture of VTOrc can be found on this [page](../../../reference/vtorc/architecture).

Setting up VTOrc lets you avoid performing the `InitShardPrimary` step. It automatically detects that the new shard doesn't have a primary and elects one for you.
It detects any configuration problems in the cluster and fixes them. Here is the list of things VTOrc can do for you:

| Recovery Name                                                                                                                                            | Description                                                                                                                                                                                                      | Fix that VTOrc does                                            |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| `ClusterHasNoPrimary`                                                                                                                                    | VTOrc detects when a shard doesn't have any primary tablet elected                                                                                                                                               | VTOrc runs PlannedReparentShard to elect a new primary         |
| `DeadPrimary`                                                                                                                                            | VTOrc detects when the primary tablet is dead                                                                                                                                                                    | VTOrc runs EmergencyReparentShard to elect a different primary |
| `IncapacitatedPrimary`                                                                                                                                   | VTOrc detects when the primary tablet is consistently failing health checks but is still network-reachable                                                                                                       | VTOrc runs PlannedReparentShard, falling back to EmergencyReparentShard if that fails |
| `PrimaryIsReadOnly`, `PrimarySemiSyncMustBeSet`, `PrimarySemiSyncMustNotBeSet`                                                                           | VTOrc detects when the primary tablet has configuration issues like being read-only, semi-sync being set or not being set                                                                                        | VTOrc fixes the configurations on the primary.                 |
| `NotConnectedToPrimary`, `ConnectedToWrongPrimary`, `ReplicationStopped`, `ReplicaIsWritable`, `ReplicaSemiSyncMustBeSet`, `ReplicaSemiSyncMustNotBeSet` | VTOrc detects when a replica has configuration issues like not being connected to the primary, connected to the wrong primary, replication stopped, replica being writable, semi-sync being set or not being set | VTOrc fixes the configurations on the replica.                 |
| `StaleTopoPrimary`                                                                                                                                       | VTOrc detects when a tablet still has type PRIMARY in the topology but a newer primary has already been elected. This can happen if a topology update fails during an emergency reparent operation.              | VTOrc demotes the stale primary to a read-only replica, updates its type to REPLICA in the topology, and configures it to replicate from the current primary. |
| `PrimaryTabletUnreachableByQuorum`                                                                                                                       | VTOrc detects that the primary tablet's `vttablet` process is unreachable while its MySQL keeps running, confirmed by a quorum of the shard's replica/rdonly observers. Opt-in and disabled by default; see [below](#failover-of-an-unreachable-primary-vttablet-via-replica-quorum). | VTOrc runs EmergencyReparentShard to elect a different primary |

### Flags

For a full list of supported flags, please look at [VTOrc reference page](../../../reference/programs/vtorc).

### UI, API and Metrics

For information about the UI, API and metrics that VTOrc exports, please consult this [page](../../../reference/vtorc/ui_api_metrics).

### Example invocation of VTOrc

You can bring VTOrc using the following invocation:

```sh
vtorc --topo-implementation etcd2 \
  --topo-global-server-address "localhost:2379" \
  --topo-global-root /vitess/global \
  --cell zone1 \
  --port 15000 \
  --log-dir=${VTDATAROOT}/tmp \
  --recovery-period-block-duration "10m" \
  --instance-poll-time "1s" \
  --topo-information-refresh-duration "30s" \
  --alsologtostderr
 ```

You can optionally add the `--clusters-to-watch` flag with a comma-separated list of keyspaces or `keyspace/keyrange` values, for example `ks1,ks2/-80`. If specified, VTOrc will manage only those clusters. To split monitoring across a pool of VTOrc instances instead, see [Partitioning shard monitoring across instances](#partitioning-shard-monitoring-across-instances).

### Cell Awareness

VTOrc requires the `--cell` flag to specify which cell the VTOrc instance is running in. This flag enables VTOrc to be cell-aware, which is used for cross-cell problem validation. VTOrc validates that the cell exists in the topology. If the cell doesn't exist or the flag is not provided, VTOrc will fail to start with a `FAILED_PRECONDITION` error.

### Skipping recovery actions in specific cells

For a keyspace that spans multiple cells, you can tell VTOrc to leave recovery in certain cells alone with the `--cells-no-recovery` flag. The flag takes a comma-separated list of cell names, for example `--cells-no-recovery zone1,zone2`, and is empty by default, so VTOrc's behavior does not change unless you set it. VTOrc reads it only at startup, so changing or removing the denylist requires restarting VTOrc. This is a denylist on recovery actions only. VTOrc still discovers tablets across all cells and still records detections for cells on the list. You keep full visibility into a cross-cell keyspace even though VTOrc suppresses recovery there.

For a per-tablet analysis, VTOrc skips the recovery action whenever the analyzed tablet's cell is on the list.

VTOrc handles the `ClusterHasNoPrimary` recovery at the shard level rather than per tablet, so it follows a stricter rule. **VTOrc suppresses it only when every cell that has tablets in the shard is on the list; a partial denylist still lets the primary election proceed.** This recovery maps to `PlannedReparentShard`.

At startup, VTOrc validates the listed cells against the cells the topology knows about:

- A listed cell does not exist while the topology is reachable: VTOrc exits at startup.
- The topology is unreachable at startup: VTOrc defers validation and holds all recovery clusterwide until validation succeeds (see the warning below).
- A listed cell is found absent once the topology becomes reachable: VTOrc exits.

{{< warning >}}
**While startup validation is deferred because the topology was unreachable, VTOrc holds all recovery clusterwide — not only in the listed cells.** Every held recovery is recorded under `SkippedRecoveries` with the reason `CellNoRecoveryUnvalidated`, and recovery stays suppressed everywhere until validation succeeds.
{{< /warning >}}

Recoveries that this flag suppresses are counted under the existing `SkippedRecoveries` stat with the reason `CellNoRecovery`, which is how you confirm that the flag is taking effect.

{{< warning >}}
This flag does not stop a replica in a no-recovery cell from being chosen as a promotion candidate during an `EmergencyReparentShard` or reparent triggered elsewhere. If you need to keep a cell's tablets from being promoted, use `--prevent-cross-cell-failover`.
{{< /warning >}}

**Upgrading from `--cells-to-watch`?** If you are upgrading and have set VTOrc's `--cells-to-watch` flag, remove it: VTOrc no longer accepts that flag. `--cells-no-recovery` is not a like-for-like replacement — the removed flag filtered which tablets VTOrc discovered, whereas `--cells-no-recovery` only suppresses recovery actions and leaves discovery unchanged.

### Partitioning shard monitoring across instances

By default, every VTOrc instance watches every shard that matches its `--clusters-to-watch` flag. Running more instances adds redundancy, but each instance still polls the MySQL of every tablet it watches and runs recoveries for every shard. In a large fleet, you can split that work across a pool of VTOrc instances with a consistent hash ring. Each instance then watches a fixed subset of the shards, and you don't have to divide keyspaces among instances by hand.

The ring is new in v25 and is off by default.

#### How the ring assigns shards

Each shard is watched by a fixed number of instances, which you set with `--ring-watchers-per-shard`. VTOrc chooses them with rendezvous (highest-random-weight) hashing. For each shard, VTOrc ranks all ring positions by a hash of the position and the shard's `keyspace/shard` name. The highest-ranked positions watch the shard. Every instance computes the same ranking from its own flags, so the instances agree on who watches what without a coordinator.

A position's rank for a shard doesn't depend on which other positions are in the ring. As a result, adding or removing one instance changes at most one of a shard's watchers. A change of `m` instances keeps at least `watchers-per-shard - m` of a shard's watchers. This holds when the larger of the old and new rings has at least `--ring-watchers-per-shard` instances.

#### Configure the ring

| Flag | Default | Description |
|------|---------|-------------|
| `--ring-size` | `1` | Total number of VTOrc instances in the ring. `1` disables partitioning. |
| `--ring-index` | unset | This instance's 0-based position in the ring, in the range `[0, ring-size)`. Required when `--ring-size` is greater than `1`. |
| `--ring-watchers-per-shard` | `3` | Number of instances that watch each shard. Must be at least `1`. |

Partitioning takes effect only when `--ring-size` is greater than `--ring-watchers-per-shard`. At smaller ring sizes, every instance watches every shard, so with the default of three watchers per shard you need at least four instances. Once partitioning takes effect, each instance watches about `watchers-per-shard / ring-size` of the shards.

Give every instance in the ring the same `--ring-size`, `--ring-watchers-per-shard`, and `--clusters-to-watch` values, and give each instance a different `--ring-index`. The ring applies before `--clusters-to-watch`: it chooses a shard's watchers from all instances, and then each instance skips the shards outside its own `--clusters-to-watch`. If instances in the same ring watch different keyspaces, some shards end up with no watcher.

VTOrc reads the ring flags only at startup. It exits at startup if `--ring-size` or `--ring-watchers-per-shard` is less than `1`, or if `--ring-index` is unset or outside `[0, ring-size)` while `--ring-size` is greater than `1`. VTOrc also exits if `--ring-index` is set to a value outside that range at `--ring-size=1`, so remove `--ring-index` when you disable the ring.

#### Limits of the ring

- **The ring doesn't fail over between instances.** VTOrc chooses a shard's watchers from the ring flags alone, not from which instances are running. When an instance is down, no other instance takes over its shards, which keep only their remaining watchers. A shard whose watchers are all down isn't watched or recovered until one of them is back. Without the ring, any running VTOrc instance that watches the same clusters can recover any shard.
- **`--ring-watchers-per-shard=1` gives no redundancy.** Any restart or failure of a shard's only watcher leaves the shard unwatched until that instance is back. VTOrc logs a warning at startup with this setting. Use `2` or more for high availability.
- **The ring ignores cells and zones.** A shard's watchers can all be in the same zone, so losing a zone can leave some shards unwatched. For example, take 12 instances spread evenly across 3 zones with 3 watchers per shard. Losing one zone leaves about 1.8% of shards with no watcher. Choose the ring size and watcher count for the failures you need to survive, such as the loss of a node or a zone.
- **The ring doesn't reduce topology server reads.** The ring divides only the MySQL polling and recovery work. On each refresh, every instance still lists all tablets and reads every shard record from the topology server. Topology server load therefore grows with the number of instances. Size the ring for your topology server's capacity.

#### Change the ring size

An instance picks up new ring flags only when it restarts. While it restarts, it watches no shards, and `/debug/health` doesn't return `200` until its first discovery cycle completes. Restart one instance at a time, and wait for `/debug/health` to return `200` before you restart the next one. Restarting several instances together can leave shards with no running watcher.

With `--ring-watchers-per-shard` set to `2` or more, order the rollout so that a shard's new watchers are running before its old watchers stop:

- **To grow the ring**, start all the added instances with the new `--ring-size` first. You can start them together. Then restart the existing instances onto the new size, one at a time.
- **To shrink the ring**, restart each remaining instance onto the new size, one at a time. Then stop the instances that you are removing.

If you can't control the restart order, change the ring by at most `watchers-per-shard - 2` instances per rollout. With the default of three watchers per shard, that is one instance. A resize to or from a single instance doesn't keep every shard watched in an arbitrary restart order.

A Kubernetes StatefulSet can't follow the shrink order. Its rolling update restarts the highest ordinal first, which is the instance you are removing. An instance whose `--ring-index` is outside the new ring size exits at startup. Shrink a StatefulSet by one instance per rollout instead:

1. Scale the StatefulSet down by one.
2. Roll the remaining instances onto the new size, waiting for `/debug/health` between restarts.

During this rollout, a shard can briefly have two fewer watchers than usual. With `--ring-watchers-per-shard=2`, some shards can have no watcher during the rollout. Shrinking from two instances to one leaves every shard unwatched while the remaining instance restarts.

To disable partitioning, restart each instance with `--ring-size=1` and without `--ring-index`, one at a time. Each restarted instance watches every shard again.

#### Monitor ring coverage

No single instance can detect a ring misconfiguration. Examples include two instances with the same index, an index that no instance runs, or an instance left on an old ring size. Each of these quietly lowers the number of watchers for some shards. Compare these [metrics](../../../reference/vtorc/ui_api_metrics/#metrics) across the pool:

- `RingSize`, `RingIndex`, and `RingWatchersPerShard` report each instance's own ring flags. Alert when instances report different `RingSize` or `RingWatchersPerShard` values, or when their `RingIndex` values don't cover every index from `0` to `RingSize - 1`.
- `TabletsWatchedByShard` has one `keyspace.shard` entry for each shard an instance watches that has at least one tablet. A shard that no instance watches is missing from every instance. Compare the combined entries across the pool with the shards in your topology, and check that each shard appears on the expected number of instances.

An instance answers `/api/problems`, `/api/errant-gtids`, `/api/detection-analysis`, and `/api/shard-tablet-health-quorum` only for the shards it watches. An empty response from one instance doesn't mean that a shard is healthy. Query an instance that watches the shard.

### Durability Policies

All the failovers that VTOrc performs will be honoring the [durability policies](../../configuration-basic/durability_policy). Please be careful in setting the
desired durability policies for your keyspace because this will affect what situations VTOrc can recover from and what situations will require manual intervention.

### Failover of an unreachable primary `vttablet` via replica quorum

By default, VTOrc decides that a primary is dead largely from the health of its underlying MySQL. If a primary tablet's `vttablet` process becomes unreachable while its `mysqld` keeps running, VTOrc loses its RPC path to the tablet, but the standard dead-primary detection — which keys off MySQL being gone — never fires. The replicas continue replicating from a primary whose control plane is gone, leaving the shard with no serving primary and no automatic recovery.

Starting in v25, VTOrc can optionally run an `EmergencyReparentShard` in this situation. The action is gated by a quorum so that VTOrc never acts on its own connectivity problems alone, such as a network partition between VTOrc and the primary. The failover proceeds only when the primary's `vttablet` is unreachable to VTOrc **and** a quorum of the shard's `REPLICA`/`RDONLY` tablets independently report it unreachable. VTOrc gathers this liveness signal over the existing `Ping` and `FullStatus` RPCs, so the feature introduces no new protocol or service.

The feature is opt-in and disabled by default on both sides:

- On `vttablet`, set `--track-shard-tablet-health` so the tablet periodically pings its shard's current primary and reports the primary's `vttablet` liveness in `FullStatus`. The ping cadence (and per-ping timeout) is controlled by `--shard-tablet-health-interval` (default `1s`).
- On VTOrc, set `--emergency-reparent-on-primary-tablet-unreachable` to act on the quorum. When the conditions are met, VTOrc surfaces a new `PrimaryTabletUnreachableByQuorum` analysis and runs `EmergencyReparentShard`, honoring the same durability policies and ERS controls as any other emergency reparent.

VTOrc's quorum evaluation is tunable:

| Flag | Default | Description |
|------|---------|-------------|
| `--shard-tablet-health-quorum-fraction` | `1.0` | Required fraction of "down" votes among eligible observers to declare the primary unreachable (`1.0` is unanimous). |
| `--shard-tablet-health-quorum-min-observers` | `1` | Minimum number of eligible observers required before a quorum-based emergency reparent may run. At `1`, a single-observer shard relies on that observer plus VTOrc's own check. |
| `--shard-tablet-health-failure-threshold` | `3` | Consecutive shard-peer ping failures before an observer considers the primary down. |
| `--shard-tablet-health-freshness` | `15s` | Maximum age of an observer's report for it to count toward quorum. This must exceed `--instance-poll-time` (ideally 2-3x), since reports only refresh when VTOrc polls each observer. |

A few behaviors are worth keeping in mind:

- **Only crashes fail over, not intentional shutdowns.** A graceful `vttablet` shutdown stamps a shutdown time on the tablet record, and the quorum path fails closed when that time is set. Taking a primary's `vttablet` down deliberately for maintenance therefore never triggers a reparent, even though its peers correctly observe it as unreachable.
- **The quorum is a genuine majority of the shard's tablets.** The denominator is the shard's `REPLICA`/`RDONLY` count from the topology, so unreported replicas — for example, those that are down — still count against the majority gate. For shards with two or more eligible observers, no single flaky report can drive a reparent. A shard whose only eligible observer is one `REPLICA`/`RDONLY` therefore rests on that observer plus VTOrc's own failed check; raise `--shard-tablet-health-quorum-min-observers` if you want quorum ERS to require more than one observer.
- **The old primary's MySQL keeps running.** Because its `vttablet` is the unreachable component, the old primary cannot be demoted until that `vttablet` comes back and discovers the shard has a new primary. As with any emergency reparent away from an unreachable primary, a semi-sync [durability policy](../../configuration-basic/durability_policy) is what prevents the old primary from acknowledging new writes in the meantime. With `none` durability, anything writing directly to the old MySQL (bypassing `vtgate`) could cause a split brain.

Every quorum decision is observable. VTOrc logs why it did or did not fail over an unreachable primary, records the per-observer vote tally in the recovery audit message, and exposes the live per-shard quorum state — the primary, the verdict, and each observer's vote — at the read-only [`/api/shard-tablet-health-quorum`](../../../reference/vtorc/ui_api_metrics) endpoint.

### Running VTOrc using the Vitess Operator

To find information about deploying VTOrc using Vitess Operator please take a look at this [page](../../../reference/vtorc/running_with_vtop).
