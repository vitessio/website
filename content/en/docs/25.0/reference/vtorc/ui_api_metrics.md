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
| `planned_reparent_counts`          | Number of times Planned Reparent Shard has been run. It is further subdivided by the keyspace, shard and the result of the operation.   |
| `emergency_reparent_counts`        | Number of times Emergency Reparent Shard has been run. It is further subdivided by the keyspace, shard and the result of the operation. |
| `reparent_shard_operation_timings` | Timings of reparent shard operations indexed by the type of operation.                                                                  |

## Metric lifecycle

Both gauges report `0` as long as the tablet is live — including problems that have been resolved — and forgetting a tablet does not remove its series either: VTOrc resets the series to `0` and keeps publishing it, so the series remains at `0` until the VTOrc process restarts:

- `DetectedProblems` (`vtorc_detected_problems`) keeps the series at `0` while the tablet is live, even after the problem is resolved, so rules like `vtorc_detected_problems == 0` and `vtorc_detected_problems > 0` keep working without changes. Because neither the series' existence nor its value changes when a tablet is forgotten, an `absent(vtorc_detected_problems{...})` alert cannot reliably detect a forgotten tablet: while the VTOrc process keeps running it never fires at all, and it can only fire after a restart drops the in-memory series — a best-effort signal at most, not a "tablet forgotten" alert. No gauge in the table above reports tablet liveness, so these metrics cannot be used to alert that a tablet has been forgotten.

- `CurrentErrantGTIDCount` (`vtorc_current_errant_gtid_count`) keeps the series at `0` while the tablet is live (including resolved replicas and shard primaries), so rules like `vtorc_current_errant_gtid_count == 0` keep working without changes. Forgetting a tablet likewise resets the series to `0` rather than removing it, so `absent(vtorc_current_errant_gtid_count{...})` cannot detect a forgotten tablet for the same reason.

{{< info >}}
If there is some information about VTOrc that you would like to see
on the `/debug/status` page or support for some API or metrics to be added, please let us know in [slack](https://vitess.io/slack)
in the [#feat-vtorc](https://vitess.slack.com/archives/C02GSRZ8XAN) channel
{{< /info >}}
