# Architecture

## Overview

```
Browser
  │
  ├── GET /        → OpenSwoole (php-via) → Twig render → full HTML page
  ├── GET /_sse    → SSE connection kept alive (one coroutine per tab)
  └── POST /action → action closure runs → $c->sync() → re-render pushed over SSE

nfcapd file written
  └── inotify event → Import → RRD update → broadcast('rrd:live') → all SSE clients re-render
```

## Components

### Caddy (reverse proxy)

- Handles TLS termination and HTTP/2
- Serves `/frontend/*` static files directly with `Cache-Control: max-age=31536000`
- Compresses static files with Brotli/zstd/gzip (requires custom `Dockerfile.caddy` with `caddy-cbrotli`)
- Proxies all other requests to OpenSwoole on port 9000
- `flush_interval -1` ensures SSE responses are streamed immediately

### OpenSwoole + php-via

[php-via](https://github.com/mbolli/php-via) is a coroutine HTTP server built on OpenSwoole. It:

- Runs `backend/app.php` in a persistent process (not forked per request)
- Keeps SSE connections alive as coroutines (one per browser tab)
- Compresses dynamic responses with Brotli (`ext-brotli`) or gzip as fallback
- Broadcasts events across workers via shared memory

**Ports:** `9000` internal (OpenSwoole), `8080` dev / `80`+`443` prod (Caddy).

### Signals & actions (php-via)

All application state is stored in **signals** — typed values synced between server and browser:

```php
$graphSources = $c->signal(['source1'], 'graph_sources', clientWritable: true);
// After an action updates signals:
$c->sync(); // re-renders the full page and pushes it over SSE
```

Signals prefixed with `_` (e.g. `$_currentView`) are client-local and never posted back.

### Datastar (frontend hypermedia)

[Datastar](https://data-star.dev) processes `data-*` attributes in server-rendered HTML:

- `data-on:click="@post('/action-id')"` — POSTs to a php-via action
- `data-bind="$signal_name"` — two-way binds a form element to a signal
- `data-show="$graph_display == 'sources'"` — conditional visibility
- `data-text="$signal_name"` — sets text content

No page navigation occurs. The server pushes a full HTML re-render over SSE; Datastar diffs it against the DOM.

### RRD datasource

`backend/datasources/Rrd.php` wraps RRDtool via the `rrd` PHP extension:

- One `.rrd` file per source (plus per-port files if port tracking is enabled), stored under `backend/datasources/data/{profile}/`
- A `.first` sidecar file (`source.rrd.first`) is written on the first successful data point and records the true start of available data. `date_boundaries()` reads this sidecar rather than `rrd_first()` (which returns the RRD creation time, not the first real data point).
- RRA archives: 5-min, 30-min, 2-hour, 1-day consolidation
- Retention controlled by `NFSEN_IMPORT_YEARS` (default: 3 years)
- inotify watches the nfcapd data directory for new files, triggering incremental imports

### Import pipeline

```
nfcapd file closed (rotates every 5 min)
  └── inotify IN_CLOSE_WRITE
        └── Import::process()
              └── nfdump -R <file> → parse stdout → Rrd::write()
                    └── broadcast('rrd:live') → all SSE clients re-render
```

Full historical import: use **Admin panel → Initial Import** in the web UI.

## Compression strategy

| Content | Compressed by |
|---------|---------------|
| Dynamic PHP / SSE renders | php-via (OpenSwoole + `ext-brotli`) |
| Static files `/frontend/*` | Caddy (`encode br zstd gzip`) |

php-via compresses dynamic responses before they leave OpenSwoole, negotiating `br` → `gzip` via `Accept-Encoding`. Static files under `/frontend/*` are served directly by Caddy's `file_server` and never reach OpenSwoole, so Caddy applies its own `encode` directive there.

SSE streams (`/_sse`) must **not** be compressed or buffered by the proxy — doing so breaks real-time updates. The provided `Caddyfile` already sets `flush_interval -1` and omits compression for proxied responses.

## File structure

```
backend/
  app.php               ← Entry point: signals, actions, views, embedded daemon
  common/               ← Config, Import, ImportDaemon, Table, Misc
  datasources/          ← Rrd.php (default), VictoriaMetrics.php
  processor/Nfdump.php  ← Wraps nfdump binary
  templates/            ← Twig templates
  settings/             ← settings.php (copy from .dist)
frontend/
  js/components/        ← Web Components (nfsen-chart, nfsen-table, etc.)
  js/                   ← datastar.js, dygraph.min.js, nouislider.min.js
  css/                  ← Bootstrap, dygraph, nfsen-ng CSS
```
