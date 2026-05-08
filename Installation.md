# Installation

## Option A: Docker (recommended)

### Prerequisites

- Docker and Docker Compose
- nfcapd writing files to `/var/nfdump/profiles-data` (configurable)

### Quick start

No clone needed — just grab the compose file:

```bash
curl -O https://raw.githubusercontent.com/mbolli/nfsen-ng/master/deploy/docker-compose.yml
```

Edit `docker-compose.yml` to set at minimum `NFSEN_SOURCES` and `NFSEN_NFDUMP_PROFILES`, then start (see [Deployment modes](#deployment-modes) below).

> **Using a `settings.php`?** If you need advanced configuration (custom filters, many sources), copy `backend/settings/settings.php.dist` to `backend/settings/settings.php`, edit it, and mount it into the container:
> ```yaml
> volumes:
>   - ./settings.php:/var/www/html/nfsen-ng/backend/settings/settings.php:ro
> ```
> For most setups the environment variables in `docker-compose.yml` are sufficient — no settings file needed.

### Deployment modes

`docker-compose.yml` contains two services: **nfsen** (always started) and **caddy** (optional proxy, gated behind the `proxy` profile).

#### Mode 1 — bundled Caddy (recommended for simple setups)

Starts nfsen + Caddy. Caddy handles TLS (auto-HTTPS via Let's Encrypt), Brotli/zstd/gzip compression of **static assets** (`/frontend/*`), static file serving, and security headers.

> **Note:** Compression is applied to static assets only, not to proxied responses. SSE streams (`/_sse`) must not be compressed or buffered — doing so breaks real-time updates.

```bash
docker compose --profile proxy up -d
```

Access at `https://<your-domain>` (ports 80 and 443 are exposed).

> Edit `Caddyfile.prod` to set your domain before the first start.

#### Mode 2 — behind your own reverse proxy

If you already run Traefik, nginx, or your own Caddy instance, skip the bundled Caddy:

```bash
docker compose up -d   # only the nfsen service starts
```

The nfsen container listens on **port 9000** (internal Docker network only). Point your existing proxy at `http://nfsen:9000` if it shares the same Docker network, or uncomment the `ports` entry in `docker-compose.yml` to expose 9000 on the host:

```yaml
# docker-compose.yml — nfsen service
# ports:
#   - "9000:9000"
```

Key proxy requirements:
- Disable response buffering / set flush interval (required for SSE): `X-Accel-Buffering: no` / `proxy_buffering off` / `flush_interval -1`
- `handle_errors 5xx { abort }` (or equivalent) so Datastar's SSE client retries on server restart
- **Do not enable compression for proxied responses** — only compress static assets (`/frontend/*`). Compressing SSE streams breaks real-time updates.

**Development** (port 8080, source mounted, instant code changes):
```bash
docker-compose -f docker-compose.dev.yml up -d
```

### Docker images

| | Production | Development |
|---|---|---|
| GHCR image | `ghcr.io/mbolli/nfsen-ng:latest` | — |
| Caddy image | `ghcr.io/mbolli/nfsen-ng-caddy:latest` | — |
| Compose file | `docker-compose.yml` | `docker-compose.dev.yml` |
| Dockerfile | `Dockerfile` | `Dockerfile.dev` |
| Source code | Baked into image | Mounted from host |
| Dev tools | No | Yes (PHPStan, Rector, etc.) |
| Code changes | Requires rebuild | Instant (entr watcher) |

Available tags: `latest` (stable release), `edge` (latest master build), and semver tags `x.y.z` / `x.y` / `x`.

### Useful Docker commands

```bash
# Tail logs
docker compose -f deploy/docker-compose.yml logs -f nfsen
```

---

## Option B: Bare-metal (Ubuntu 22.04/24.04 or Debian 11/12)

> nfsen-ng requires nfcapd to already be capturing NetFlow data.

### nfcapd setup

nfsen-ng expects nfcapd files in the `-S 1` subdirectory layout (`YYYY/MM/DD/`). Use the following invocation for nfdump ≥ 1.7.x:

```bash
nfcapd -z=lz4 -S 1 -w /var/nfdump/profiles-data/live/<source> -p <port>
```

| Flag | Meaning |
|------|---------|
| `-z=lz4` | Compress capture files (also `-z=lzo`, `-z=zstd`). The legacy bare `-z` is removed in nfdump 1.8.x — use the explicit `=<algo>` form. |
| `-S 1` | Use `YYYY/MM/DD/` subdirectory structure. **Required** for nfsen-ng to locate files. |
| `-w <path>` | Output directory. Must be `<NFSEN_NFDUMP_PROFILES>/<profile>/<source>`. |
| `-p <port>` | UDP listen port (e.g. `9995`). |
| `-T all` | Capture all flow extensions (recommended). |
| `-D` | Daemonize. |

> **Timezone:** nfcapd names files using the system's local time. If nfsen-ng is then run in a Docker container at `TZ=UTC`, set `NFCAPD_TZ` in the compose file (or as an environment variable for the bare-metal process) to the host's timezone — e.g. `NFCAPD_TZ=Europe/Berlin`. This ensures nfsen-ng parses capture filenames with the correct timezone offset so RRD data and chart timestamps are accurate.

See `man nfcapd` for the full option list. The provided `deploy/systemd/nfcapd.service` unit is ready to use.

```bash
# As root

# Add PHP 8.4 repository (Ubuntu)
add-apt-repository -y ppa:ondrej/php

# OR for Debian:
apt install -y apt-transport-https lsb-release ca-certificates curl gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list
curl -fsSL https://packages.sury.org/php/apt.gpg | gpg --dearmor | tee /etc/apt/trusted.gpg.d/sury-php.gpg > /dev/null
apt update

# Install packages
apt install git pkg-config php8.4 php8.4-dev php8.4-xml php8.4-mbstring rrdtool librrd-dev

# Install nfdump (latest from source, optional)
apt install flex libbz2-dev bison unzip wget
wget https://github.com/phaag/nfdump/archive/refs/tags/v1.7.8.zip
unzip v1.7.8.zip && cd nfdump-1.7.8
./autogen.sh && ./configure && make && make install && ldconfig
cd ..

# Install PHP extensions
pecl install openswoole
echo "extension=openswoole.so" > /etc/php/8.4/mods-available/openswoole.ini
pecl install inotify
echo "extension=inotify.so" > /etc/php/8.4/mods-available/inotify.ini
pecl install rrd
echo "extension=rrd.so" > /etc/php/8.4/mods-available/rrd.ini
phpenmod openswoole inotify rrd mbstring

# Install nfsen-ng
cd /var/www
git clone https://github.com/mbolli/nfsen-ng
chown -R www-data:www-data nfsen-ng
cd nfsen-ng

# Install Composer (https://getcomposer.org/download/)
php composer.phar install --no-dev

# Copy and edit settings
cp backend/settings/settings.php.dist backend/settings/settings.php
vi backend/settings/settings.php

# Start the HTTP server (port 9000)
# On first start, use Admin panel → Initial Import in the web UI to populate the database.
sudo -u www-data php backend/app.php
```

Put Caddy in front (public port → 9000) for TLS and compression. The provided `deploy/Caddyfile` is a good starting point, but you **must** update the static-file root path to match your installation directory:

```bash
# Replace /var/www/html/nfsen-ng with the actual clone location (e.g. /var/www/nfsen-ng)
sed -i 's|/var/www/html/nfsen-ng|/var/www/nfsen-ng|g' deploy/Caddyfile
```

Then copy it to `/etc/caddy/Caddyfile` (or wherever Caddy reads its config) and reload. The `root *` path in the `handle /frontend/*` block must point to the directory that **contains** the `frontend/` folder — without this, Caddy returns 404 for all CSS and JS files.

See [[Architecture#compression-strategy]] for details on how static vs dynamic content compression is split between Caddy and php-via.

For running as a systemd service, see the **Systemd service** section below.

---

## Systemd service

Pre-built unit files are in `deploy/systemd/`.

| File | Purpose |
|---|---|
| `nfsen-ng-docker.service` | Run nfsen-ng via Docker Compose (recommended) |
| `nfsen-ng.service` | Run nfsen-ng directly on bare metal |
| `nfcapd.service` | NetFlow capture daemon |
| `softflowd.service` | Software NetFlow exporter (testing / dev) |

### Docker

```bash
# Adjust path if your clone is not at /var/www/nfsen-ng:
sed -i 's|/var/www/nfsen-ng|/your/path|g' deploy/systemd/nfsen-ng-docker.service

sudo cp deploy/systemd/nfsen-ng-docker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now nfsen-ng-docker.service
```

### Bare-metal

```bash
sed -i 's|/var/www/nfsen-ng|/your/path|g' deploy/systemd/nfsen-ng.service

sudo cp deploy/systemd/nfsen-ng.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now nfsen-ng.service
```

### nfcapd + softflowd (capture on the same host)

```bash
# Edit softflowd.service to use your actual interface (replace eth0):
sed -i 's/eth0/YOUR_INTERFACE/g' deploy/systemd/softflowd.service

# nfcapd.service uses -z=lz4 -S 1 (required for nfsen-ng).
sudo cp deploy/systemd/nfcapd.service deploy/systemd/softflowd.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now nfcapd.service softflowd.service

# After ~5 min nfcapd will rotate a file:
ls /var/nfdump/profiles-data/live/all/
```

---

## Troubleshooting

**No data showing**
- Verify nfcapd file structure: `<profiles-data>/<profile>/<source>/YYYY/MM/DD/nfcapd.*`
- Use **Admin panel → Initial Import** in the web UI to trigger a manual import
- Check RRD files exist: `ls backend/datasources/data/`

**nfdump warnings: `appendix offset error` or `read() error … Success`**

These appear in the Statistics or Flows warning toast when nfdump reads a truncated nfcapd file — typically caused by nfcapd being killed mid-write (container restart, OOM, power loss). nfdump still processes all other files in the range; no data is silently lost.

To identify and remove corrupt files:

```bash
docker exec nfsen-ng sh -c 'find /data/nfsen-ng/live -name "nfcapd.*" | \
  xargs -P4 -I{} sh -c "nfdump -r {} -c 1 -q 2>&1 | grep -q error && echo {}"'
```

Then delete the files listed. The already-imported RRD/VictoriaMetrics data is unaffected.

**SSE not connecting**
- Open DevTools → Network → filter `_sse` — should show a persistent connection
- Ensure Caddy's `flush_interval -1` is set (already in the provided Caddyfile)

**Rebuild all data from scratch**

Use **Admin panel → Force Rescan** in the web UI, or set `NFSEN_FORCE_IMPORT=true` in your compose file and restart.
