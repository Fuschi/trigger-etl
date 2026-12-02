# Aggregations

GPS, MyAir, SmartwatchLow and SmartwatchHigh follow:

```text
<stream>_tidy → <stream>_5min → <stream>_hourly → <stream>_daily
```

| Layer | Key | Mean weighting |
|---|---|---|
| Five-minute | `(userId, bucket_5min)` | Equal available minutes |
| Hourly | `(userId, hour_ts)` | Equal available five-minute means |
| Daily | `(userId, date)` | Equal available hourly means |

All boundaries are UTC. Five-minute keys permit one-to-one cross-stream joins.
Sleep ends at tidy. Aggregates use full transactional replacement.

## Statistics

Continuous measurements retain mean, minimum, maximum and availability counts.
Means ignore `NULL`; extrema propagate lower-layer extrema. There are no new
cleaning rules or minimum-coverage filters. Means are not weighted by lower-layer
coverage: hourly means 10 and 30 give a daily mean of 20 regardless of coverage.

| Stream | Specific behavior |
|---|---|
| GPS | Arithmetic coordinate/accuracy statistics, not distances or trajectories; raw zero/negative accuracy retained |
| MyAir | All 15 measurements summarized independently |
| SmartwatchLow | Step/cal remain means, not totals; pressure counts paired; temperature QC occurs in tidy |
| SmartwatchHigh | HR, oxygen and breathing rate continuous; `sleeprate_0_n`…`sleeprate_4_n` count minutes by code (no categorical mean) |

Units: [tidy cleaning](tidy-cleaning.md#measurements).

## Numerical precision

At each layer, means and extrema round to two decimals (six for GPS coordinates),
remaining `DOUBLE`. The rounded mean is bounded by the rounded extrema using
`LEAST(GREATEST(rounded_mean, rounded_min), rounded_max)` to preserve CHECK
constraints despite floating-point accumulation. All-NULL statistics remain NULL;
counts are unchanged. Lower-layer rounding propagates through the hierarchy.
Small positive means may round to zero; see [UV precision](sensor-corrections.md#uv-precision-readings-versus-aggregate-means).

## Coverage

| Layer | General counts | Per-measurement counts (`x`) |
|---|---|---|
| Five-minute | `observed_minute_n`: 1…5 | `x_n`: non-null minutes |
| Hourly | `observed_5min_n`: 1…12; `observed_minute_n`: up to 60 | `x_5min_n`, `x_minute_n` |
| Daily | `hours_n`: 1…24; `five_min_n`: up to 288; `minute_n`: up to 1440 | `x_hours_n`, `x_5min_n`, `x_minute_n` |

Counts describe observed time units, not quality or upload density. GPS coordinate
and accuracy counts equal general coverage. Daily `complete_hours_n` counts hours
with 12 observed buckets, not necessarily 60 minutes; `x_complete_hours_n`
applies the same rule to measurement x.

Daily `five_min_profile` and `x_5min_profile` are JSON arrays of 24 bucket counts
(00…23 UTC, entries 0…12, missing hours zero). Days without observations have no row.

## Provenance

Five-minute `device_n`/`firmware_n` count distinct identifiers. Hourly
`mixed_*_5min_n` counts mixed buckets. Daily `ambiguous_*_hour_n` counts hours
without a unique identifier; mixed-bucket counts are retained. Scalar
`deviceId`/`firmware` is populated only for unambiguous periods. Mixed-period
counts are not distinct-device counts. `source_created_at_max` is the greatest
represented ingestion timestamp, not run time.
