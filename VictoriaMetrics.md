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
| `NFSEN_DATASOURCE` | `RRD` | Set to `VictoriaMetrics` to activate |
| `VM_HOST` | `victoriametrics` | VictoriaMetrics hostname |
| `VM_PORT` | `8428` | VictoriaMetrics HTTP port |
| `NFSEN_IMPORT_YEARS` | `3` | Lookback window for queries and import |

### 4. Import

Use **Admin panel → Initial Import** (web UI) for a fresh install, or **Force Rescan** to rebuild from scratch.

Alternatively, set the env var on start:
```bash
NFSEN_FORCE_IMPORT=true docker compose -f deploy/docker-compose.yml up -d
```

## Data model

Metrics are stored with Prometheus-style labels:

```
nfsen_flows{source="gw",port=""}            12345  # aggregate total (no port label)
nfsen_flows{source="gw",port="80"}          4321   # port-specific
nfsen_flows_tcp{source="gw",port=""}        8000   # TCP only
nfsen_bytes{source="gw",port=""}            9876543
nfsen_packets{source="gw",port=""}          67890
```

**Label conventions:**
- `source` — source name (e.g. `gw`, `router`)
- `port` — port number string; absent (`port=""`) on aggregate totals
- Metric suffix `_tcp`, `_udp`, `_icmp`, `_other` — per-protocol variants

> **Note:** The aggregate total (no port label) is queried with `port=""` in PromQL/MetricsQL, which selects series where the label is absent. This prevents port-specific sparse series from shadowing the dense aggregate.

## Real-time updates

With RRD, inotify detects file changes directly. VictoriaMetrics is a remote database, so nfsen-ng uses a different trigger: the import daemon (embedded in `app.php`) broadcasts `rrd:live` after each successful write, which pushes a graph re-render to all SSE clients. No polling is needed.

## Migrating from RRD

1. nfcapd files are still required — VictoriaMetrics is just a different storage backend
2. Change `general.db` to `VictoriaMetrics` in settings
3. Run a full import: use **Admin panel → Force Rescan** in the web UI
4. Existing RRD files are unaffected — remove `backend/datasources/data/*.rrd` after verifying VM data is complete

> **Rolling back:** change `general.db` back to `Rrd`. RRD files are not touched by VM writes.
