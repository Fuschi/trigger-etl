# Architecture

One output table and one parameterless `etl_<table>()` procedure per SQL file
in [`etl/sql/`](../etl/sql/). Raw and mapping tables are read only.

| Layer | Primary key | Refresh |
|---|---|---|
| Sensor tidy | `(userId, minute_ts)` | Full when empty; otherwise incremental |
| Sleep tidy | `(userId, date)` | Full when empty; otherwise incremental |
| Five-minute | `(userId, bucket_5min)` | Full transactional replacement |
| Hourly | `(userId, hour_ts)` | Full transactional replacement |
| Daily | `(userId, date)` | Full transactional replacement |

Event timestamps without offsets are interpreted as UTC. Raw `created_at` is
UTC ingestion time. Sleep uses its raw reference date.

## Tidy refresh

Each call freezes its maximum raw `created_at`. Incremental selection uses
`created_at >= MAX(tidy.created_at)` and reconstructs affected keys up to the
frozen cutoff:

| Stream | Rebuilt scope |
|---|---|
| GPS, MyAir, SmartwatchHigh | Participant-minutes |
| SmartwatchLow | Complete participant-days (daily temperature mapping) |
| Sleep | Participant/reference-date pairs |

The inclusive watermark catches later arrivals at the same timestamp, but
repeats some work. Older ingestion timestamps and mapping-only changes are not
detected. Excluded uploads may be reconsidered. Cutoffs differ by stream;
a run is not a simultaneous cross-stream snapshot.

## Transactions and diagnostics

GPS/Sleep tidy, all increments and all aggregates use transactional replacement.
MyAir and smartwatch full builds commit per participant; handled SQL errors
clean up partial full-build output.

**After an interrupted batched full build, empty its partial target before
retrying.** A non-empty tidy table selects incremental mode. Confirm the
managed target before destructive operations.

Procedures return timing and row counts; empty tidy output is an error.
Aggregates reject empty sources and verify expected output counts before commit.
There is no persistent ETL audit table.

## Updating the ETL

Raw tables require `recordedUserId`; NULL uses the unique legacy device mapping.
Loading SQL replaces procedures but does not migrate existing table constraints.
Incremental refreshes do not apply changed rules to all history. For a mapping
or selection change, rebuild affected tidy history and downstream layers. For
a stricter cell-only validity rule, a controlled historical update may suffice
if row selection is intentionally preserved; future rebuilds can remove rows
with no usable measurements. Migrate affected CHECK constraints separately.

See [installation and recovery](install-etl.md), [tidy cleaning](tidy-cleaning.md)
and [aggregations](aggregations.md).
