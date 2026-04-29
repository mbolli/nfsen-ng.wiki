# Configuration

## Settings file

Copy the distributed template and edit it:

```bash
cp backend/settings/settings.php.dist backend/settings/settings.php
```

Key options:

| Key | Description | Example |
|-----|-------------|---------|
| `general.sources` | List of nfcapd source names | `['router', 'fw']` |
| `general.ports` | Port numbers to track in RRD | `[80, 443, 22]` |
| `general.db` | Datasource class | `'Rrd'` or `'VictoriaMetrics'` |
| `nfdump.binary` | Path to nfdump binary | `'/usr/bin/nfdump'` |
| `nfdump.profiles-data` | Path to nfcapd data root | `'/var/nfdump/profiles-data'` |
| `nfdump.profile` | Profile subfolder | `'live'` |
| `nfdump.max-processes` | Max concurrent nfdump processes | `1` |
| `log.priority` | Syslog level | `LOG_INFO` |

> nfsen-ng expects nfcapd files at:
> `<profiles-data>/<profile>/<source>/YYYY/MM/DD/nfcapd.YYYYMMDDHHII`

## Environment variables

All settings can be overridden via environment variables — the recommended approach for Docker deployments.

### Sources & data

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_SOURCES` | _(none)_ | Comma-separated source names, e.g. `gw1,router` |
| `NFSEN_PORTS` | _(none)_ | Comma-separated port numbers to track, e.g. `80,443,22` |
| `NFSEN_FILTERS` | _(none)_ | JSON array of nfdump filter presets, e.g. `["proto tcp","dst port 80"]` |

> When `settings.php` is present, `NFSEN_SOURCES`, `NFSEN_PORTS`, and `NFSEN_FILTERS` are ignored. A warning is logged if both are set.

### Core

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_SETTINGS_FILE` | `backend/settings/settings.php` | Path to a custom settings file |
| `NFSEN_DATASOURCE` | `RRD` | Datasource: `RRD` or `VictoriaMetrics` |
| `NFSEN_LOG_LEVEL` | `WARNING` | Syslog level: `DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERR` |

### nfdump / nfcapd paths

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_NFDUMP_BINARY` | `/usr/bin/nfdump` | Path to nfdump binary |
| `NFSEN_NFDUMP_PROFILES` | `/var/nfdump/profiles-data` | Root path to nfcapd data files |
| `NFSEN_NFDUMP_PROFILE` | `live` | Profile subfolder name |
| `NFSEN_NFDUMP_MAX_PROCESSES` | `1` | Max concurrent nfdump processes |
| `NFSEN_MAX_STATS_WINDOW` | `0` (unlimited) | Maximum time window in **seconds** for Statistics queries. Queries spanning a wider range are silently clamped to this value (keeping the end time). Set to e.g. `604800` (7 days) to protect against runaway aggregation queries. `0` disables the cap. Can also be set via `general.max_stats_window` in `settings.php`. |

### Import

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_FORCE_IMPORT` | `false` | Delete all data and reimport from scratch on next start |
| `NFSEN_IMPORT_VERBOSE` | `false` | Verbose import output |
| `NFSEN_SKIP_INITIAL_IMPORT` | `false` | Skip gap-fill import on container start |
| `NFSEN_IMPORT_YEARS` | `3` | Years of history to import; also sets RRD structure size |
| `NFSEN_SKIP_DAEMON` | `false` | Disable the embedded import daemon entirely |

> Changing `NFSEN_IMPORT_YEARS` after initial import requires `NFSEN_FORCE_IMPORT=true` to recreate the RRD structure.

### RRD storage

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_RRD_PATH` | `backend/datasources/data` | Path to store RRD files (override for a separate volume) |

### VictoriaMetrics

| Variable | Default | Description |
|----------|---------|-------------|
| `VM_HOST` | `victoriametrics` | VictoriaMetrics hostname |
| `VM_PORT` | `8428` | VictoriaMetrics port |

See [[VictoriaMetrics]] for the full setup guide.

### OpenSwoole server

| Variable | Default | Description |
|----------|---------|-------------|
| `SWOOLE_WORKER_NUM` | `1` | Worker processes (match CPU core count for CPU-bound workloads) |
| `SWOOLE_MAX_REQUEST` | `0` | Requests per worker before restart (`0` = unlimited, correct for SSE servers) |
| `SWOOLE_MAX_COROUTINE` | `10000` | Max concurrent SSE connections |

## nfcapd setup

nfsen-ng reads files produced by nfdump's capture daemon. Example nfcapd invocation:

```bash
nfcapd -z -S 1 -T all -l /var/nfdump/profiles-data/live/<source> -p <port>
```

| Flag | Meaning |
|------|---------|
| `-z` | Compress nfcapd files |
| `-S 1` | Subdirectory structure `YYYY/MM/DD/` |
| `-T all` | Capture all extensions |
| `-l` | Output directory |
| `-p` | Listening UDP port |

Systemd unit files for nfcapd and softflowd are in the `systemd/` directory of the repository.
