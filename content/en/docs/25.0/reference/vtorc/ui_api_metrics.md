---
title: UI, API and Metrics
---

# UI

In order to use UI, `--port` flag has to be provided.

Currently, the `/debug/status` lists the recent recoveries that VTOrc has performed.

![VTOrc-recent-recoveries](../img/VTOrc-Recent-Recoveries.png)

# APIs

VTOrc supports the following APIs which can be used for monitoring and changing the behaviour of VTOrc.

 | New API                          | Additional notes                                                                                                                                                                                        |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
 | `/api/problems`                  | This API lists all the instances that have any problems in them. The problems range from replication not running to errant GTIDs. The new API also supports filtering using the keyspace and shard name |
| `/api/disable-global-recoveries` | This API disables the global recoveries in VTOrc. This makes it so that VTOrc doesn't repair any failures it detects.                                                                                   |
 | `/api/enable-global-recoveries`  | This API enables the global recoveries in VTOrc.                                                                                                                                                        |
 | `/debug/health`                  | This API outputs the health of the VTOrc process.                                                                                                                                                       |
 | `/debug/liveness`                | This API outputs the liveness of the VTOrc process.                                                                                                                                                     |
| `/api/detection-analysis`        | This API shows the detection analysis of VTOrc. Output is in JSON format.                                                                                                                               |
| `/api/errant-gtids`              | This API shows the tablets that have errant GTIDs as detected by VTOrc. Output is in JSON format. This API supports filtering by keyspace and shard name.                                               |
| `/api/database-state`            | This API shows the internal database state of VTOrc. This API can be used to debug VTOrc.                                                                                                               |
| `/api/shard-tablet-health-quorum` | This read-only API shows the live per-shard quorum state used by quorum-confirmed emergency reparenting of an unreachable primary `vttablet`. For each shard it reports the primary, the down verdict, the per-observer vote tally, and the configured quorum thresholds. Output is in JSON format. |

# Metrics

Metrics are available to be seen on the `/debug/vars` page. VTOrc exports the following metrics:

| Metric                             | Usage                                                                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| `PendingRecoveries`                | The number of recoveries in progress which haven't completed.                                                                           |
| `RecoveriesCount`                  | The number of recoveries run. This is further subdivided for all the different recoveries.                                              |
| `SuccessfulRecoveries`             | The number of succesful recoveries run. This is further subdivided for all the different recoveries.                                    |
| `FailedRecoveries`                 | The number of recoveries that failed. This is further subdivided for all the different recoveries.                                      |
| `ErrantGtidTabletCount`            | The number of tablets with errant GTIDs as detected by VTOrc.                                                                           |
| `DetectedProblems`                 | Binary gauge that shows the active problems that VTOrc has detected. This is further subdivided by TabletAlias, Keyspace, and Shard.    |
| `CurrentErrantGTIDCount`           | The tablet's current errant GTID count as detected by VTOrc, one series per tablet alias.                                               |
| `planned_reparent_counts`          | Number of times Planned Reparent Shard has been run. It is further subdivided by the keyspace, shard and the result of the operation.   |
| `emergency_reparent_counts`        | Number of times Emergency Reparent Shard has been run. It is further subdivided by the keyspace, shard and the result of the operation. |
| `reparent_shard_operation_timings` | Timings of reparent shard operations indexed by the type of operation.                                                                  |

## Metric lifecycle

VTOrc exports these two gauges for the tablets it monitors. Their lifecycles differ:

`DetectedProblems` (`vtorc_detected_problems`, labeled by `analysis`, `tablet_alias`, `keyspace` and `shard`) is `1` while a detected problem is active on a tablet. VTOrc creates a series the first time it detects a given problem on that tablet and keeps it at `0` once the problem is resolved, so a tablet that has never had a problem has no series.

`CurrentErrantGTIDCount` (`vtorc_current_errant_gtid_count`, labeled by `tablet_alias`) is set on every successful poll to the tablet's errant-GTID count, `0` when there are none, so a monitored tablet has this series once a poll has succeeded. Detection can fail before the first successful poll for a tablet, on startup or after a restart, and the series is missing until it succeeds.

The `tablet_alias` label uses the `<cell>-<UID>` format with the UID zero-padded to 10 digits, for example `zone1-0000000080`.

When a tablet leaves the cluster — for example it is forgotten — VTOrc reconciles both gauges against the `vitess_tablet` table on every tick and deletes that tablet's series. Resolving a problem leaves the series at `0`, but forgetting a tablet removes its series, so a rule that matches `== 0` stops matching that tablet instead of matching a retained zero. Rules that alert on positive values (`> 0` or `== 1`) are unaffected. If you want to know that a specific tablet is no longer monitored, alert on the absence of its errant-GTID series:

```promql
absent(vtorc_current_errant_gtid_count{tablet_alias="zone1-0000000080"}) == 1
```

`absent()` also fires while VTOrc itself is down or not being scraped, and for a monitored tablet before its first successful poll, so treat it as a best-effort signal.

{{< info >}}
If there is some information about VTOrc that you would like to see
on the `/debug/status` page or support for some API or metrics to be added, please let us know in [slack](https://vitess.io/slack)
in the [#feat-vtorc](https://vitess.slack.com/archives/C02GSRZ8XAN) channel
{{< /info >}}
