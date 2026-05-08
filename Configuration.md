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
| `NFCAPD_TZ` | _(PHP default TZ)_ | Timezone nfcapd uses when writing filenames. Set this when nfcapd runs on a host with a non-UTC local time (bare-metal) and the container runs `TZ=UTC`. E.g. `Europe/Berlin`. Without this, epoch timestamps in RRD and graphs will be off by the UTC offset. |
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

### IP lookup / NetBox

nfsen-ng can enrich IP addresses in the Flows view with metadata from a [NetBox](https://netboxlabs.com/) IPAM instance. When configured, clicking an IP address opens a modal that shows the address's description, tenant, VRF, role, and status from NetBox. Only private/RFC1918 addresses are looked up; public IPs are skipped.

| Variable | Default | Description |
|----------|---------|-------------|
| `NFSEN_NETBOX_URL` | _(empty)_ | Base URL of your NetBox instance, e.g. `https://netbox.example.com` |
| `NFSEN_NETBOX_TOKEN` | _(empty)_ | NetBox API token with read access to `/api/ipam/ip-addresses/` |

Both can also be set via `settings.php`:

```php
'general' => [
    'netbox_url'   => 'https://netbox.example.com',
    'netbox_token' => 'your-token-here',
],
```

NetBox lookup is disabled when either value is empty.

### OpenSwoole server

| Variable | Default | Description |
|----------|---------|-------------|
| `SWOOLE_WORKER_NUM` | `1` | Worker processes (match CPU core count for CPU-bound workloads) |
| `SWOOLE_MAX_REQUEST` | `0` | Requests per worker before restart (`0` = unlimited, correct for SSE servers) |
| `SWOOLE_MAX_COROUTINE` | `10000` | Max concurrent SSE connections |

## nfcapd setup

nfsen-ng reads files produced by nfdump's capture daemon. Example nfcapd invocation:

> **Timezone note:** nfcapd writes filenames using the host's local time (`nfcapd.YYYYMMDDHHII`). If nfsen-ng runs in a Docker container with `TZ=UTC` but nfcapd runs on the bare-metal host in a different timezone (e.g. CEST/UTC+2), set `NFCAPD_TZ` to the host's timezone so nfsen-ng parses filenames correctly. Without it, all RRD timestamps and chart labels will be off by the UTC offset.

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

## RRD Data Retention

> **RRD files are independent from nfcapd files.** Deleting old nfcapd capture files does not affect RRD graphs — and vice versa.

### How RRD data is stored

nfsen-ng creates one fixed-size `.rrd` file per source (and one per tracked port, per source). The file size is determined at creation time and never grows. Each file stores four resolution levels:

| Resolution | Retention |
|------------|-----------|
| 5-minute samples | 45 days |
| 30-minute samples | 90 days |
| 2-hour samples | 1 year |
| 1-day samples | `NFSEN_IMPORT_YEARS` years (default: 3) |

Only the daily-sample archive depth changes when you adjust `NFSEN_IMPORT_YEARS`. The finer resolutions are always fixed.

### Disk space

RRD files are very space-efficient because they are circular buffers of fixed size. A rough estimate per source with default settings (3 years):

- ~100 KB per source (aggregate totals)
- ~50 KB per tracked port per source

10 sources × 5 ports = ~600 KB total. Even with 20 years of retention, a full set of RRD files stays well under 5 MB.

### Changing retention depth

`NFSEN_IMPORT_YEARS` controls both:
1. How far back historical nfcapd files are processed during import
2. The size of the daily-sample RRA in the RRD structure

**Changing `NFSEN_IMPORT_YEARS` after initial import requires recreating the RRD files.** The server will detect the mismatch on startup and log a warning. Use **Admin panel → Force Rescan** (or set `NFSEN_FORCE_IMPORT=true`) to wipe and rebuild.

```yaml
# docker-compose.yml
environment:
  - NFSEN_IMPORT_YEARS=5        # store 5 years of daily graph data
  - NFSEN_FORCE_IMPORT=true     # recreate RRD structure (remove after first run)
```

### RRD vs nfcapd files

| | RRD (`.rrd`) | nfcapd (`.nfcapd.*`) |
|--|--|--|
| **Purpose** | Graph data (flows/packets/bytes counters) | Raw flow records for Flows and Statistics queries |
| **Size** | Fixed — set at creation | Grows with traffic volume |
| **Deleted when nfcapd files removed?** | **No** — RRDs are independent | — |
| **Flows/Stats work without nfcapd files?** | — | **No** — nfdump reads them directly |
| **Configurable retention** | `NFSEN_IMPORT_YEARS` | Manage separately (e.g. cron + `find -mtime`) |
