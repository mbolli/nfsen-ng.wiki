# nfsen-ng

nfsen-ng is a modern, in-place replacement for the ageing [NfSen](http://nfsen.sourceforge.net/) web frontend. It sits on top of the existing [nfdump](https://github.com/phaag/nfdump) tools and adds real-time SSE push, a responsive UI, and support for RRD or VictoriaMetrics as the storage backend.

## Features

- **Real-time push** — inotify watches nfcapd files; graph updates are broadcast over SSE to all open tabs instantly
- **Hypermedia architecture** — server-rendered HTML with [Datastar](https://data-star.dev); no JSON API, no client-side routing
- **OpenSwoole + php-via** — coroutine HTTP server handles thousands of concurrent SSE connections
- **Responsive UI** — works on phones, tablets, and large displays
- **Configurable retention** — set `NFSEN_IMPORT_YEARS` to control how far back data is kept
- **Interactive graphs** — adjustable resolution (50–2000 points), range slider, period navigation, zoom sync
- **Dual datasource** — RRD (default, zero extra infra) or VictoriaMetrics (parallel writes, MetricsQL)

## Stack

| Layer | Technology |
|-------|------------|
| HTTP server | [OpenSwoole](https://openswoole.com) via [php-via](https://github.com/mbolli/php-via) |
| Frontend | [Datastar](https://data-star.dev), [dygraphs](https://dygraphs.com), [noUiSlider](https://refreshless.com/nouislider/) |
| Reverse proxy | [Caddy](https://caddyserver.com) (TLS, Brotli, static files) |
| Datasource | [RRDtool](https://oss.oetiker.ch/rrdtool/) or [VictoriaMetrics](https://victoriametrics.com) |
| Collector | [nfdump / nfcapd](https://github.com/phaag/nfdump) |

## Quick start

```bash
git clone https://github.com/mbolli/nfsen-ng
cd nfsen-ng
# Production (ports 80/443, bundled Caddy):
docker compose -f deploy/docker-compose.yml --profile proxy up -d
```

→ See [[Installation]] for the full guide (Docker and bare-metal).