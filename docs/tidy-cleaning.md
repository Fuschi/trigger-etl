# Tidy cleaning

Tidy retains one usable, unambiguous observation per analytical key. Raw data
remains unchanged. Rules below describe the SQL, not clinical or study-inclusion
criteria. See [devices](devices.md) for units and hardware specifications,
and [sensor corrections](sensor-corrections.md) for evidence and uncertainty.

## Output contract

| Streams | Key | Technical columns |
|---|---|---|
| GPS, MyAir, SmartwatchLow, SmartwatchHigh | `(userId, minute_ts)` | `bucket_5min`, `event_ts`, `created_at`, `deviceId`, `firmware` |
| Sleep | `(userId, date)` | `created_at`, `deviceId`, `firmware` |

Sensor `event_ts` (DATETIME) floors to UTC minute and five-minute boundaries;
`created_at` (TIMESTAMP) is ingestion time. Sleep derives its date from valid
raw year/month/day; unreliable clock components are omitted.

## Sensor exclusions

| Stage | Rule |
|---|---|
| Participant binding | Use `recordedUserId`; for NULL require a unique legacy `user_<stream>(deviceId, userId)` mapping. |
| Required fields | Reject missing/blank device or firmware, missing event/ingestion time. |
| Exact event | For `(userId, deviceId, firmware, event_ts)`, retain earliest `created_at`. |
| Equal/conflicting copies | Collapse identical earliest payloads; reject conflicting earliest payloads before cleaning. |
| Device-minute | Reject multiple events for `(userId, deviceId, firmware, minute_ts)`. |
| Measurement cleaning | Apply rules below; reject rows with no usable measurements (GPS requires valid coordinate pair). |
| Participant-minute | Reject multiple remaining usable device/firmware candidates. |

## Measurements

Ranges are inclusive. An invalid measurement becomes `NULL` unless otherwise
specified. Technical sentinels, supplier bounds and study-derived limits are
distinct; their rationale is documented in [sensor corrections](sensor-corrections.md).

### GPS

| Fields | Rule | Unit |
|---|---|---|
| `longitude`, `latitude` | Both required; −180…180 and −90…90 respectively; otherwise reject row | degrees |
| `accuracy` | Copied unchanged, including zero/negative values; NOT NULL | reported m |

No geographic, speed or accuracy filter. [SQL](../etl/sql/gps_tidy.sql).

### MyAir

| Fields | Rule | Unit |
|---|---|---|
| `pm1`, `pm25`, `pm10` | 0…500 independently | µg/m³ |
| `pc03`, `pc05`, `pc1`, `pc25`, `pc5`, `pc10` | Require all three PM valid; retain 0…65534 (exclude 65535) | particles/0.1 L |
| `temperature` | Unchanged; no heating correction | °C |
| `humidity` | 0…100 | % RH |
| `pressure` | 300…1100 (exclude 65535) | hPa |
| `sound` | Raw 0…1400, divide by 10; ceiling provisional | dB |
| `uvb` | Raw 0…6552, divide by 100; exclude 6553 | UV index |
| `light` | ≥0, unchanged; observed plateau 18905 retained | lux |

No additional calibration or PC plateau exclusion in the reviewed SQL.
[SQL](../etl/sql/myair_tidy.sql).

### SmartwatchLow

| Fields | Rule | Unit |
|---|---|---|
| `step`, `cal` | ≥0; no upper cutoff | reported steps/calories |
| `bphigh`, `bplow` | Both positive; store greater/lower respectively, otherwise both NULL | mmHg |
| `bodytemp` | Apply dynamic label mapping, then retain 35.5…41 | °C |
| `skintemp` | Apply dynamic label mapping, then retain 20…42 | °C |

Mapping uses the default supplier reversal plus a provisional daily classifier
([details](sensor-corrections.md#provisional-correction-of-intermittent-temperature-channel-swaps)).
The body bound reflects clinical feedback; both bounds are operational, not
supplier-validated. Skin and body values are filtered independently. Step/cal
repeat within five-minute periods; aggregates use means, not sums of minute copies.
[SQL](../etl/sql/smartwatchlow_tidy.sql).

### SmartwatchHigh

| Field | Rule | Unit |
|---|---|---|
| `heartrate` | >0; no upper cutoff | beats/min |
| `oxygens` | 1…100; zero unavailable | % |
| `breathrate` | 1…100; exclude −1, 0, 255 | breaths/min |
| `sleeprate` | Integer 0…4; exclude −1 | categorical; labels unresolved |

Profiled firmware `03.05.03` provides breathing rate but no sleep state;
`03.05.03-6549` shows the reverse. D7.7 sleep-state definitions are not assumed
to map directly onto `sleeprate`. [SQL](../etl/sql/smartwatchhigh_tidy.sql).

### Sleep

Require valid date, device/firmware, ingestion time and participant binding.
For `(userId, deviceId, firmware, date)`, retain the **latest** upload, collapse
identical copies and reject conflicting final payloads. After cleaning, reject
participant-dates with multiple usable candidates.

| Fields | Rule | Unit / meaning |
|---|---|---|
| `sleepduration` | 1…1440 | minutes; includes `awake` in recorded identity |
| `awake`, `remsleep`, `lightsleep`, `deepsleep` | 0…1440 | minutes |
| `sleepquality` | 1…5 | ordinal; 5 best per D7.7 |
| `insomnia`, `fallsleepefficiency` | ≥0 | reported minutes; precise semantics unresolved |

Reject row unless `sleepduration = awake + remsleep + lightsleep + deepsleep`
and all duration bounds hold. `date` is the raw reference date, not an established
sleep-start or wake-up date. No additional aggregates. [SQL](../etl/sql/sleep_tidy.sql).

## Evidence and row loss

Historical profiles (not current output counts):

| Profile | Raw rows | Evidence |
|---|---:|---|
| MyAir, 2026-08-24 | 54,451,379 | 12,613 invalid cells in 11,647 rows; no row lost solely to value cleaning under the then-current rules |
| SmartwatchLow, 2026-08-25 | 24,578,044 | Step/cal constant in 99.997%/99.998% of multi-reading five-minute buckets; pressure reversal by firmware |
| SmartwatchHigh, 2026-08-25 | 50,742,165 | Code 0 mainly at night; firmware availability differs |
| Sleep, 2026-08-31 | 23,945 | Duration identities hold; 40 of 4,059 device/firmware/dates revised |

Routine counts describe processed scope and total tidy output; they are not
directly comparable in incremental runs. Per-rule losses require focused
profiling; no participant-level rejection records are stored.
