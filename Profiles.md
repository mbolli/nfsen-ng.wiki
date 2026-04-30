# nfdump Profiles

nfsen-ng supports multiple nfdump profiles (e.g. `live`, `test`, `backup`). Each profile is an independent tree of nfcapd capture files under `nfdump.profiles-data`, with its own separate RRD (or VictoriaMetrics) dataset.

## Directory layout

```
<profiles-data>/
├── live/
│   └── all/
│       └── YYYY/MM/DD/nfcapd.YYYYMMDDHHII
└── test/
    └── all/
        └── YYYY/MM/DD/nfcapd.YYYYMMDDHHII
```

Profiles are detected automatically by scanning `<profiles-data>` for subdirectories that contain source → `YYYY/` subdirectory trees. The `nfdump.profile` setting still defines the *default* profile shown on load.

## Configuration

No extra configuration is required. nfsen-ng auto-detects profiles on startup via `Config::detectProfiles()`.

To run a second nfcapd collector writing to a different profile:

```bash
# Live collector — port 9995 → profiles-data/live/all/
nfcapd -z -S 1 -T all -l /var/nfdump/profiles-data/live/all -p 9995

# Test/secondary collector — port 9996 → profiles-data/test/all/
nfcapd -z -S 1 -T all -l /var/nfdump/profiles-data/test/all -p 9996
```

### Docker Compose example

```yaml
nfcapd-test:
  image: ghcr.io/mbolli/nfsen-ng:latest
  command: ["nfcapd", "-z", "-S", "1", "-T", "all", "-l", "/data/nfsen-ng/test/all", "-p", "9996"]
  volumes:
    - nfcapd_data:/data/nfsen-ng
  ports:
    - "9996:9996/udp"
```

## Profile selector

When more than one profile is detected, a profile selector dropdown appears in the page header. Switching profiles:

- Updates the graph data range to the selected profile's actual first/last data points
- Slides the visible graph window to the end of the new profile's data
- Persists the selection to `preferences.json` so it survives a page reload

## Import daemon

A separate import daemon instance runs for each detected profile. Each daemon:

- Watches its own `<profiles-data>/<profile>/` subtree via inotify
- Writes RRD/VM data into the profile-namespaced storage (`data/<profile>/source.rrd`)
- Reports its own status in the Admin panel daemon table

On startup, each daemon independently decides whether to run a gap-fill import based on its own profile's last update timestamp. Profiles with no data yet are skipped (user triggers Initial Import manually from Admin).

## RRD storage

RRD files are stored per-profile under:

```
backend/datasources/data/<profile>/<source>.rrd
backend/datasources/data/<profile>/<source>_<port>.rrd
```

A `.first` sidecar file (e.g. `all.rrd.first`) records the Unix timestamp of the first actual data point written, so the date range slider shows the true start of available data rather than the RRD creation time.

Force Rescan in the Admin panel resets only the selected profile's RRD files, leaving other profiles untouched.

## VictoriaMetrics

Profile is stored as a Prometheus label (`profile="live"`). Historical data without a profile label is matched via a regex selector (`profile=~"live|"`) for backward compatibility.

## Health checks

The **Health** tab shows per-profile status for:

- nfcapd path existence and capture freshness
- Daemon status and last auto-import time
- RRD/VictoriaMetrics data freshness

When only one profile is present, labels use the original single-profile format. With multiple profiles, each check is namespaced (e.g. "Daemon (test)", "RRD data: all (live)").
