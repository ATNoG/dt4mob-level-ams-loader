# DT4MOB Level AMS Loader

The **Level AMS Loader** is a data synchronization service for geotechnical
monitoring within the **DT4MOB** platform. It fetches geotechnical assets and
their instruments from the **Level AMS API**, transforms them into
[Eclipse Ditto](https://www.eclipse.org/ditto/) protocol messages, and publishes
them through [Eclipse Hono](https://www.eclipse.org/hono/) over MQTT — keeping
the digital twin platform synchronized with the latest asset configuration and
measurement values.

Optionally, the loader can replay historical measurements into a dedicated
history API, which is intended for manual data-recovery runs rather than normal
operation.

## How it works

1. **Fetch** — retrieves a geotechnical asset and its instrument list (and
   parameters/latest measurements) from the Level AMS API.
2. **Transform** — converts the API payloads into Ditto protocol envelopes,
   converting instrument coordinates from ETRS89 TM06 to WGS84 and computing a
   geotile for map placement.
3. **Publish** — sends `create`/`modify` commands to Eclipse Hono via MQTT.
4. **Store** — Hono routes the messages to Ditto, which creates or updates the
   corresponding things.
5. **History** *(optional)* — when enabled, fetches the full historical series
   for each parameter and posts the events to the history API.

Each geotechnical asset becomes a thing with id
`<namespace>:<subject>:<geo_asset_id>`, and each instrument becomes a child thing
with id `<namespace>:<subject>:<geo_asset_id>.instrument.<matricula>`. Instrument
things carry `coordinates`, `geotile`, a `dashboardUrl` linking to the relevant
Grafana dashboard, and one feature per parameter with its `latestValue` and a
computed `state` (`OK`, `ALERT`, or `ALARM`).

The service runs to completion and exits, so it is designed to run as a
**Kubernetes CronJob** for periodic synchronization. It can also be run manually
for initial loads or recovery.

## Features

- Synchronizes geotechnical assets and instruments into Eclipse Ditto.
- Converts ETRS89 TM06 (EPSG:3763) coordinates to WGS84 for Ditto attributes.
- Computes geotiles for map/visualization placement.
- Configurable per-instrument and per-instrument-type alert/alarm thresholds
  (`GT`, `LT`, `DELTA`) producing `OK`/`ALERT`/`ALARM` measurement states.
- Builds Grafana dashboard URLs per instrument type (inclinometer / load cell).
- Optional historical data replay through an OIDC-protected history API.
- Concurrent, chunked processing of instruments and parameters with tunable
  parallelism.

## Tech stack

| Component         | Technology        | Purpose                          |
| ----------------- | ----------------- | -------------------------------- |
| Runtime           | Python 3.13       | Application runtime              |
| Package manager   | uv                | Dependency management            |
| HTTP client       | httpx             | Async HTTP requests              |
| MQTT client       | amqtt             | MQTT / Hono connectivity         |
| Data validation   | pydantic          | Data models and validation       |
| Settings          | pydantic-settings | `config.toml` / env loading      |
| CLI parsing       | pydantic-argparse | Command-line arguments           |
| Logging           | loguru            | Structured logging               |
| Coordinates       | pyproj            | ETRS89 TM06 → WGS84 conversion   |
| Linting / typing  | ruff / mypy       | Code style and static analysis   |

## Prerequisites

- Python **3.13+**
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Access to the Level AMS API (JWT or credentials)
- An Eclipse Hono instance with an MQTT broker
- An Eclipse Ditto instance
- A CSV file with instrument coordinates in ETRS89 TM06 format

Optional:

- A history API protected by OIDC/Keycloak (only for history mode)
- Grafana dashboards for instrument visualization links

## Installation

```bash
git clone https://github.com/ATNoG/dt4mob-level-ams-loader.git
cd dt4mob-level-ams-loader
uv sync
```

Create a configuration file from the example:

```bash
cp config.example.toml config.toml
```

Edit `config.toml` for your environment. `config.toml` is git-ignored and must
provide at least one of `loader.jwt` or `[loader.credentials]`.

## Configuration

Configuration is read from `config.toml` in the project root. Any setting can be
overridden with an environment variable using the `LEVEL_AMS_LOADER_` prefix and
`__` as the nested delimiter:

```bash
export LEVEL_AMS_LOADER_LOG_LEVEL=DEBUG
export LEVEL_AMS_LOADER_LOADER__JWT=my-jwt-token
export LEVEL_AMS_LOADER_HONO__HOST=mqtt.example.com
export LEVEL_AMS_LOADER_DITTO__BASE_URL=https://ditto.example.com/api/2
```

The main sections are `[loader]` (Level AMS API), `[hono]` (MQTT), `[ditto]`
(thing creation), `[dashboard]` (Grafana links), `[history]` + `[oidc]` (optional
replay), and the optional `[instrument_thresholds]` /
`[instrument_type_thresholds]` overrides. See
[docs/user-manual/05-configuration.md](docs/user-manual/05-configuration.md) for
the full reference.

### Instrument coordinates

The loader needs a CSV of instrument coordinates in ETRS89 TM06 (EPSG:3763),
which it converts to WGS84. The file is configured via
`loader.instrument_coords_file` and uses the columns `matricula,x,y,z`:

```csv
matricula,x,y,z
A1,-77300.1234,-85100.6543,82.1234
I1,-77330.5678,-85130.2109,72.5678
```

See [`instrument_coords.example.csv`](instrument_coords.example.csv) for an
example and
[docs/user-manual/08-instrument-coordinates-csv.md](docs/user-manual/08-instrument-coordinates-csv.md)
for details.

## Usage

Synchronize a single geotechnical asset:

```bash
uv run main.py --geo-asset-id <ASSET_ID>
```

Restrict to specific instruments (requires `--geo-asset-id`):

```bash
uv run main.py --geo-asset-id <ASSET_ID> --instrument-ids "A25.1" "A25.2" "I1C"
```

### History loading

History loading is reserved for manual data-recovery operations. To enable it:

1. Set `history.enabled = true` in `config.toml`.
2. Configure the `[oidc]` section with valid credentials.
3. Run the loader as usual:

```bash
uv run main.py --geo-asset-id <ASSET_ID>
```

> **Important:** keep history loading disabled during normal operation.

## Docker

```bash
# Build the image
docker build -t level-ams-loader .

# Run a single pass
docker run level-ams-loader --geo-asset-id <ASSET_ID>

# With a mounted config and environment overrides
docker run \
  -v ./config.toml:/app/config.toml:ro \
  -e LEVEL_AMS_LOADER_LOG_LEVEL=DEBUG \
  level-ams-loader --geo-asset-id <ASSET_ID>
```

A pre-built image is also available at
`atnog-harbor.av.it.pt/dt4mob/level-ams-loader`.

## Deployment

For Kubernetes, the recommended approach is the Helm chart maintained in the
platform repository:
[`dt4mob-platform/charts/dt4mob-level-ams-loader`](https://github.com/ATNoG/dt4mob-platform/tree/main/charts/dt4mob-level-ams-loader).
It deploys the loader as a **CronJob** to periodically synchronize the digital
twin platform with the latest Level AMS values.

## Development

```bash
# Lint
uv run ruff check

# Lint with auto-fix
uv run ruff check --fix

# Type check (strict)
uv run mypy
```

The codebase uses strict mypy, pydantic v2 models, `asyncio.TaskGroup` for
concurrency, `httpx.AsyncClient` for HTTP, and `loguru` for logging.

## Documentation

- [User Manual](docs/user-manual/01-overview.md) — prerequisites, installation,
  usage, configuration, running the service, and troubleshooting.
- [Programmer Manual](docs/programmer-manual/01-architecture-overview.md) —
  architecture, local setup, project structure, scripts, deployment, environment
  variables, and code conventions.

## Troubleshooting

| Issue                                        | Solution                                                                     |
| -------------------------------------------- | ---------------------------------------------------------------------------- |
| `Provide at least one of jwt or credentials` | Set either `loader.jwt` or `[loader.credentials]` in `config.toml`           |
| `Login failed with status code: 401`         | Verify `[loader]` credentials and `base_url`                                 |
| `Connection refused` to MQTT                 | Check `[hono]` host/port, TLS files, and device/tenant/password              |
| `Failed getting details for id`              | Verify the geotechnical asset ID exists in the Level AMS API                 |
| Unexpected API responses / rate limiting     | Lower `loader.instruments_chunk_size` and `loader.parameters_chunk_size`     |

Increase verbosity with `log_level = "DEBUG"` or `log_level = "TRACE"`. See
[docs/user-manual/09-troubleshooting.md](docs/user-manual/09-troubleshooting.md)
for more.
