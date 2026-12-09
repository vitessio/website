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

The series exists for as long as the tablet is live, and its value tracks the current state: `1` while a problem is active, or the errant-GTID count while GTIDs are errant. A resolved problem resets the series to `0` instead of removing it, so rules matching `0` keep working. Only forgetting the tablet deletes the series:

- `DetectedProblems` (`vtorc_detected_problems`) reports `1` for each active problem on a live tablet. When the problem is resolved the series is reset to `0` rather than removed, so rules like `vtorc_detected_problems == 0` and `vtorc_detected_problems > 0` keep working without changes. When the tablet is forgotten, VTOrc deletes its series, so `absent()` can signal that a tablet is no longer monitored.

A shard-wide selector fires only when **no** tablet in the shard reports the series — a forgotten tablet stays invisible to it while any sibling in the shard still has a series, even one reset to `0`. To detect a specific forgotten tablet, scope the selector to that tablet. The `tablet_alias` must be the tablet's exported alias: VTOrc builds it with `TabletAliasString`, which zero-pads the UID to 10 digits, so use the padded form:

```promql
absent(vtorc_detected_problems{keyspace="commerce", shard="0", tablet_alias="commerce-0-0000000080"}) == 1
and on() up{job="vtorc", cluster="commerce"} == 1
```

`absent()` also fires when VTOrc itself is down or not being scraped, and for a tablet that has never had a problem recorded in the first place — the series only exists once VTOrc has created it — so this is a best-effort signal, not proof that the tablet was forgotten. Require a successful scrape of the VTOrc that monitors this shard (the `up` guard above) and scope it to that instance with whatever label identifies it — `cluster="commerce"` is only an example; use `shard_cluster`, a relabeled `instance`, or your own label. The `on()` makes the two vectors match despite their different label sets (`absent()` derives its output labels from the selector's equality matchers, so the shard-wide example above yields `{keyspace, shard}`, while `up` carries `job`, `instance`), but `on()` only makes the match — it does not prove the *right* instance is healthy. If several VTOrc instances share the job, a job-wide `up{job="vtorc"}` can be satisfied by an unrelated instance while the one responsible for `commerce/0` is down, so both selectors must be scoped to the same target(s). The metric's labels are `analysis`, `tablet_alias`, `keyspace`, and `shard`. No gauge on this page reports tablet liveness, so these metrics alone cannot distinguish a forgotten tablet from an unreachable VTOrc.

- `CurrentErrantGTIDCount` (`vtorc_current_errant_gtid_count`) reports the tablet's errant-GTID count while the tablet is live (including resolved replicas and shard primaries). When the count drops back to zero the series is reset to `0` rather than removed, so rules like `vtorc_current_errant_gtid_count == 0` keep working without changes. When the tablet is forgotten, VTOrc deletes the series, so `absent(vtorc_current_errant_gtid_count{...}) == 1 and on() up{job="vtorc", cluster="commerce"} == 1` gives the same best-effort signal — it also fires while VTOrc itself is down, so scope the guard the same way, otherwise a healthy unrelated VTOrc can hide the one that is down. And like the shard-wide `absent()` above, it stays silent while any sibling tablet in the shard still reports the series, so scope it to a specific `tablet_alias` when looking for one forgotten tablet.

{{< info >}}
If there is some information about VTOrc that you would like to see
on the `/debug/status` page or support for some API or metrics to be added, please let us know in [slack](https://vitess.io/slack)
in the [#feat-vtorc](https://vitess.slack.com/archives/C02GSRZ8XAN) channel
{{< /info >}}
