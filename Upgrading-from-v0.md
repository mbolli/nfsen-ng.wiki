# Upgrading from v0

v1 is a major rewrite. It is not backwards-compatible with v0, but the underlying nfcapd data and RRD files are fully reused — no data migration is needed.

## What changed

### Architecture

| v0 | v1 |
|----|----|
| Apache/nginx + PHP-FPM | OpenSwoole via php-via (persistent process) |
| REST JSON API | Hypermedia SSE (Datastar) — no JSON API |
| jQuery + AJAX polling | Datastar signals + SSE push |
| RRD only | RRD (default) or VictoriaMetrics |
| No real-time push | inotify → SSE broadcast to all open tabs |

### Frontend

- jQuery, ion.rangeSlider, and the old REST client are removed
- Replaced by [Datastar](https://data-star.dev), [noUiSlider](https://refreshless.com/nouislider/), and [dygraphs](https://dygraphs.com) (dygraphs was already in v0)
- All UI components are native Web Components
- No client-side routing — server renders full HTML on every state change

### Backend

- Entry point is now `backend/app.php` (OpenSwoole server), not a traditional web server document root
- The `cli.php` interface has been removed — use **Admin panel → Initial Import / Force Rescan** instead
- Settings file format is unchanged — copy your existing `settings.php` as-is

### Docker

- v0 used Apache inside the container; v1 uses OpenSwoole + a separate Caddy container
- `docker-compose.yml` now starts two services: `nfsen` (OpenSwoole) and `caddy`
- Development setup moved to `docker-compose.dev.yml`

## Migration steps

1. **Back up your RRD files** (optional but recommended):
   ```bash
   cp -r backend/datasources/data/ /backup/rrd-$(date +%Y%m%d)/
   ```

2. **Pull the new code**:
   ```bash
   git fetch origin
   git checkout v1
   ```

3. **Copy settings** — your existing `settings.php` is compatible, but review new keys:
   - `nfdump.max-processes` — new (default: `1`)
   - Review `general.db` — new option `VictoriaMetrics` available

4. **Install Composer dependencies**:
   ```bash
   composer install --no-dev
   ```

5. **Rebuild the Docker image** (if using Docker):
   ```bash
   docker-compose build
   docker-compose up -d
   ```

6. **No data import needed** — existing RRD files are reused automatically.

## Known differences

- The v0 profile filter feature is not implemented in v1
- Alert/plugin mechanisms from NfSen are not implemented
- The v0 REST API endpoints (`/api/...`) no longer exist
