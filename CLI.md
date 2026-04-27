# CLI

The CLI is the entry point for importing data and managing the import daemon.

## Usage

```bash
php backend/cli.php [options] <command>
```

Inside Docker:
```bash
docker-compose exec nfsen php backend/cli.php [options] <command>
```

## Commands

| Command | Description |
|---------|-------------|
| `import` | Import existing nfcapd files into RRD |
| `start` | Start the inotify-based import daemon |
| `stop` | Stop the daemon |
| `status` | Show daemon PID and status |

## Options (for `import`)

| Flag | Description |
|------|-------------|
| `-v` | Verbose output — shows each file being processed |
| `-p` | Import port-level data (creates per-port RRD files; slower) |
| `-ps` | Import port-per-source data (even more granular; slowest) |
| `-f` | Force fresh import — deletes all existing RRD files first |

## Examples

```bash
# Standard import (sources only)
php backend/cli.php -v import

# Full import including port statistics
php backend/cli.php -v -p import

# Force complete rebuild from scratch
php backend/cli.php -f -p import

# Start the daemon (watches for new nfcapd files via inotify)
php backend/cli.php start

# Check daemon status
php backend/cli.php status

# Stop the daemon
php backend/cli.php stop
```

## Daemon as a systemd service

Pre-built unit files are in `systemd/` in the repository. See `systemd/README.md` for installation instructions.

For Docker-based deployments, use `nfsen-ng-docker.service`.

## Logs

nfsen-ng logs to syslog with the `nfsen-ng:` prefix:

```bash
# Bare-metal
journalctl -t nfsen-ng -f

# Docker
docker-compose logs -f nfsen
```

Adjust verbosity via `NFSEN_LOG_LEVEL` env var or `log.priority` in `settings.php`.
