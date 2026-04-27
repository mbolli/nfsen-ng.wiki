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

### Core

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_SETTINGS_FILE` | `backend/settings/settings.php` | Path to a custom settings file |

### Import

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_FORCE_IMPORT` | `false` | Delete all RRD files and reimport from scratch |
| `NFSEN_IMPORT_VERBOSE` | `false` | Verbose import output (equivalent to `-v`) |
| `NFSEN_SKIP_INITIAL_IMPORT` | `false` | Skip import on container start |
| `NFSEN_IMPORT_YEARS` | `3` | Years of history to import; also sets RRD structure size |

> Changing `NFSEN_IMPORT_YEARS` requires `NFSEN_FORCE_IMPORT=true` to recreate the RRD structure.

### OpenSwoole server

| Variable | Default | Description |
|----------|---------|-------------|
| `SWOOLE_WORKER_NUM` | `4` | Worker processes (match CPU core count) |
| `SWOOLE_MAX_REQUEST` | `10000` | Requests per worker before restart |
| `SWOOLE_MAX_COROUTINE` | `10000` | Max concurrent SSE connections |

### VictoriaMetrics

See [[VictoriaMetrics]] for the full variable list.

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
