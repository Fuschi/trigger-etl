# TRIGGER ETL

MariaDB 10.11 ETL for participant-level TRIGGER sensor data.

```text
GPS / MyAir / SmartwatchLow / SmartwatchHigh
raw → tidy minutes → 5-minute buckets → hours → days

Sleep: raw → tidy participant/reference-date
```

Raw and mapping tables are read only. Tidy resolves duplicates and cleans
measurements; aggregates summarize observed time units. Time boundaries use UTC.
Study windows, coverage filters and model variables belong in analyses.

## Documentation

| Document | Scope |
|---|---|
| [Devices](docs/devices.md) | Hardware, measured parameters, units and limitations |
| [Sensor corrections](docs/sensor-corrections.md) | Supplier clarifications, study-derived corrections and open issues |
| [Tidy cleaning](docs/tidy-cleaning.md) | Exact selection and measurement rules |
| [Aggregations](docs/aggregations.md) | Statistics, weighting, coverage and provenance |
| [Architecture](docs/architecture.md) | Keys, refresh strategy and transactions |
| [Install and run](docs/install-etl.md) | Installation, execution and scheduling |
| [Database permissions](docs/database-permissions.md) | Accounts, privileges and source protection |

## Run

After [installing the definitions](docs/install-etl.md):

```bash
ETL_DATABASE=your_database ./etl/run_etl.sh
```

The runner executes 17 procedures in dependency order and stops on error.
Credentials come from local MariaDB client configuration.
See [`etl/sql/`](etl/sql/) and [`etl/crontab.example`](etl/crontab.example).
