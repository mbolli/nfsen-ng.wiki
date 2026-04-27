# VictoriaMetrics

VictoriaMetrics is an optional alternative datasource to RRD, useful when you need parallel imports, better scalability, or MetricsQL/PromQL queries.

## Trade-offs vs RRD

| Feature | RRD | VictoriaMetrics |
|---------|-----|-----------------|
| Disk footprint | ~1 MB (small files) | ~30 MB binary + data |
| Memory | ~1 MB | ~100–500 MB |
| Parallel writes | No (sequential) | Yes |
| Out-of-order writes | No | Yes |
| Setup complexity | Simple | Moderate |
| Query language | RRDtool | MetricsQL (PromQL compatible) |
| HTTP API | No (PHP extension) | Yes |

## Installation

### 1. Start VictoriaMetrics

```bash
docker-compose -f docker-compose.victoriametrics.yml up -d
```

### 2. Configure nfsen-ng

In `backend/settings/settings.php`:

```php
return [
    'general' => [
        'sources' => ['router', 'fw'],
        'ports'   => [80, 443, 22],
        'db'      => 'VictoriaMetrics',
    ],
    // ...
];
```

Or via environment variable:
```bash
NFSEN_DB=VictoriaMetrics
```

### 3. Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `VICTORIA_METRICS_URL` | `http://victoriametrics:8428` | VictoriaMetrics base URL |
| `VICTORIA_METRICS_RETENTION` | `3y` | Data retention period |

### 4. Import

```bash
docker-compose exec nfsen php backend/cli.php -p import
```

## Real-time updates

VictoriaMetrics is a remote database, not a file. nfsen-ng polls it periodically via `VictoriaMetricsWatcher.php` to detect new data and trigger SSE broadcasts. Default poll interval: 5 seconds.

Unlike the RRD/inotify path, there is a small inherent delay between a new nfcapd file being processed and the graph updating.

## Migrating from RRD

1. nfcapd files are still required — VictoriaMetrics is just a different storage backend
2. Change `general.db` to `VictoriaMetrics` in settings
3. Run a full import: `php backend/cli.php -p import`
4. Existing RRD files are unaffected — remove `backend/datasources/data/*.rrd` after verifying VM data is complete

> **Rolling back:** change `general.db` back to `Rrd`. RRD files are not touched by VM writes.
