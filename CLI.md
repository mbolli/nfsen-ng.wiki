# Import & admin

nfsen-ng embeds the import daemon inside `backend/app.php`. There is no separate CLI binary.

## Admin panel (web UI)

The **Admin** tab in the web UI exposes all import controls:

| Action | When to use |
|--------|-------------|
| **Initial Import** | First-time setup — scans all nfcapd files and populates the database |
| **Force Rescan** | Rebuilds the database from scratch (e.g. after changing `NFSEN_IMPORT_YEARS`) |

## Environment variable controls

| Variable | Effect |
|----------|--------|
| `NFSEN_FORCE_IMPORT=true` | Wipes the database and reimports on next start |
| `NFSEN_SKIP_INITIAL_IMPORT=true` | Skips the gap-fill on start (useful with shared databases) |
| `NFSEN_SKIP_DAEMON=true` | Disables the embedded import daemon entirely |
| `NFSEN_IMPORT_VERBOSE=true` | Logs each file being processed |

## Gap-fill on startup

On every start, `app.php` automatically imports any nfcapd files written while the server was offline (gap-fill). Disable with `NFSEN_SKIP_INITIAL_IMPORT=true` if you share a database between containers.

## Daemon

The import daemon runs as a coroutine inside `app.php`. It uses inotify to watch for new nfcapd files and processes them in real-time. Status is visible in the **Health** tab and the footer status indicator.

## Logs

nfsen-ng logs to syslog with the `nfsen-ng:` prefix:

```bash
# Bare-metal
journalctl -t nfsen-ng -f

# Docker
docker compose -f deploy/docker-compose.yml logs -f nfsen
```

Verbosity is controlled by `NFSEN_LOG_LEVEL` (default: `WARNING`).

## Seeding demo / development data

Two scripts are provided to seed synthetic NetFlow data without a live nfcapd source — useful for demos, screenshots, and CI.

### RRD

```bash
# Run from inside the container (nfcapd directories must exist)
docker compose exec nfsen php scripts/seed_rrd_data.php [--source=all] [--profile=live] [--days=90]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--source` | first entry in `NFSEN_SOURCES` | Source name to write |
| `--profile` | `NFSEN_NFDUMP_PROFILE` (`live`) | Profile subdirectory |
| `--days` | `90` | Number of days of history to generate |

Uses `Rrd::write()` directly via `Config::initialize()` — the RRD structure is identical to real imported data.

### VictoriaMetrics

```bash
php scripts/seed_vm_data.php [--host=localhost] [--port=8428] [--source=all] [--days=90]
```

See [[VictoriaMetrics]] for full details.

