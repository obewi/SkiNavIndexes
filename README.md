# SkiNav Indexes

Rust CLI for building the SkiNav SQLite catalog and compressed source packs from cached OpenSkiMap GeoJSON snapshots.

The pipeline consumes OpenSkiMap GeoJSON layer files and emits one canonical SQLite release for SkiNav. The generated release root is the only client-facing output contract.

## Data Source

The authoritative upstream inputs are the OpenSkiMap GeoJSON layers at:

- `https://tiles.openskimap.org/geojson/lifts.geojson`
- `https://tiles.openskimap.org/geojson/ski_areas.geojson`
- `https://tiles.openskimap.org/geojson/runs.geojson`
- `https://tiles.openskimap.org/geojson/spots.geojson`

The CLI caches these files under `data/raw/openskimap/<dataset-version>/` by default. Treat the cache as the normal development path: fetch once for a dataset version, then rebuild and validate from the local files.

Connection features are cached as an enrichment layer at:

- `data/raw/openskimap/<dataset-version>/connections.geojson`
- `data/raw/openskimap/<dataset-version>/lift_station_topology.json`

OpenSkiMap GeoJSON is checked first. When OpenSkiMap contains connection features, they are identified by `properties.type = "connection"` and copied into `connections.geojson`. When OpenSkiMap does not yet contain those features, `fetch` uses a narrow Overpass fallback for raw OSM `piste:type=connection` ways and relations. Overpass settings live in [`config/overpass.json`](config/overpass.json): it lists the endpoint order and controls station batch size, pacing, retries, timeout, and the 120-day cache freshness window. Requests use the SkiNavIndexes user agent configured in the CLI. Overpass is only used by `fetch`; `build` and `all --skip-fetch` never query the network.

Lift-station topology is fetched as a second bounded Overpass enrichment. The query is built only from `node/<id>` and `way/<id>` OSM sources found in `spots.geojson` where `spotType = "lift_station"`; it does not scan the world for stations. The cached `lift_station_topology.json` records station-to-lift memberships and contact coordinates, which are normalized into the source schema v3 `lift_station_memberships` table. Use `--skip-station-topology-enrichment` for an intentional build without this enrichment.

## Commands

Run commands through Cargo during development:

```bash
cargo run -- <command> [options]
```

Use release mode for real OpenSkiMap snapshots. The runs layer is roughly 1 GB, and dev-mode builds are only appropriate for CLI smoke checks or tiny fixtures:

```bash
cargo run --release -- <command> [options]
```

Installed binary name:

```bash
skinav-indexes <command> [options]
```

Available commands:

```bash
# Download OpenSkiMap GeoJSON layers only when missing from the cache.
cargo run --release -- fetch

# Build all generated outputs from cached source files.
cargo run --release -- build

# Validate generated output files.
cargo run --release -- validate

# Fetch missing sources, build outputs, then validate.
cargo run --release -- all

# Rebuild and validate from the local cache without any network fetch.
cargo run --release -- all --skip-fetch

# Fetch the base layers and connections without station topology enrichment.
cargo run --release -- fetch --skip-station-topology-enrichment
```

Useful options:

```bash
# Pin a cache namespace for a specific source snapshot or local test batch.
cargo run --release -- fetch --dataset-version 2026-06-03
cargo run --release -- build --dataset-version 2026-06-03
cargo run --release -- all --dataset-version 2026-06-03 --skip-fetch

# Use non-default directories for isolated experiments.
cargo run --release -- build --cache-dir data/raw/openskimap --output-dir output

# Point at a compatible OpenSkiMap GeoJSON base URL.
cargo run --release -- fetch --source-base-url https://tiles.openskimap.org/geojson

# Use a different Overpass configuration file.
cargo run --release -- fetch --overpass-config /path/to/overpass.json

# Prefer one endpoint first while retaining configured endpoints as fallbacks.
cargo run --release -- fetch --overpass-base-url https://overpass-api.de/api/
```

## One-Download Cache Policy

The intended workflow is:

1. Run `cargo run --release -- fetch --dataset-version <version>` once for the dataset version. This downloads missing OpenSkiMap layers, including `spots.geojson`, creates `connections.geojson` from OpenSkiMap `type=connection` features or the Overpass fallback, and fetches bounded station topology for the OSM station sources present in that snapshot.
2. Re-run `cargo run --release -- build --dataset-version <version>` as often as needed.
3. Re-run `cargo run --release -- validate` after builds.
4. Use `cargo run --release -- all --dataset-version <version> --skip-fetch` when you want the full local build and validation path without touching the network.

Do not delete `data/raw/openskimap/<dataset-version>/` just to force a rebuild. Delete or replace cached source files only when intentionally moving to a new upstream snapshot. If `spots.geojson` or `connections.geojson` is missing, run `fetch` for that dataset version before building; the build step will fail rather than silently changing the source contract or querying Overpass.

## Output Layout

Generated artifacts are written below `output/` by default:

```text
output/
├── latest.json
├── catalog.sqlite.gz
└── pack-<number>.sqlite.gz
```

Key files:

- `latest.json` is the stable app entrypoint. It identifies the schema, dataset, immutable GitHub release tag, pack policy, and verified `catalog.sqlite.gz` metadata.
- `catalog.sqlite.gz` contains resort hierarchy, names, ISO metadata, source-pack references, per-resort source statistics, and one `source_fingerprint` per resort. The fingerprint is exactly 32 lowercase hexadecimal characters: the first 128 bits of a versioned SHA-256 digest over the normalized source content for that resort's canonical root-plus-descendants processing scope. Its algorithm, version, encoding, and width are declared once in `latest.json` and catalog metadata. It excludes the release date, dataset version, generated timestamp, and pack layout, so equal source content compares equal across releases. Every resort in one processing scope repeats the same value.
- `pack-*.sqlite.gz` contains normalized source feature tables and explicit ownership join tables. A resort can reference more than one pack, and a feature can be owned by more than one resort.

Pack planning is hierarchy-aware and deterministic. A canonical root and all of its
descendants stay together when they fit the estimated 28 MiB budget. Larger roots are
split into root-local packs and are never mixed with another root. Roots whose complete
hierarchy fits the budget are combined in an adaptive quadtree: a world-sized leaf is
split into four children only when its estimated payload exceeds the budget, so sparse
regions share packs while busy regions get smaller geographic leaves. A depth-limited
size fallback keeps the partition deterministic when many roots share the same
location. Generated output is checked against a 12 MiB compressed ceiling for normal
packs; an intrinsically oversized single-resort pack is the only exception.

There is no generated discovery JSON, JSON schema, per-resort package tree, group archive, release-pack tarball, or nested `output/v2/` candidate. `latest.json` is metadata only; resort search and future catalog statistics come from SQLite.

The catalog tables are `metadata`, `resorts`, `resort_iso_codes`, `packs`, `resort_packs`, and `resort_source_stats`. Resort source statistics include OpenSkiData's published downhill piste length (the sum of its difficulty categories) and ski-area elevation bounds when provided; these columns are nullable because older releases and some ski areas lack them. Source schema v3 packs contain `runs`, `lifts`, `spots`, and `connections` plus explicit ownership join tables and `lift_station_memberships`. Geometry is stored as little-endian WKB, elevation profiles as little-endian `f64` sequences, and normalized feature properties remain available as row-level JSON for future app features. Redundant resort-assignment properties are omitted because ownership is stored in the join tables.

The pipeline intentionally does not generate app-owned render bundles or local simulator artifacts. SkiNav installs source packs from this release and creates its own render/graph artifacts locally.

## GitHub Workflow

`.github/workflows/release-indexes.yml` is the release automation surface for `obewi/SkiNavIndexes`.

Pull requests run Rust smoke checks only: build, tests, and CLI help. Manual dispatch runs the real release path:

1. Resolve the dataset version, defaulting to the current UTC date.
2. Fetch the OpenSkiMap source layers for that dataset version on the ephemeral runner.
3. Build and validate the generated output.
4. When `publish_release` is enabled, upload the canonical SQLite catalog and source-pack assets.
5. When `publish_release` is enabled, create or update the dataset's GitHub release.

The workflow does not use `actions/cache` or `actions/upload-artifact`; generated data is deleted in the final cleanup step. The job restores the shared parsed Overpass enrichment data from the rolling `overpass-cache` GitHub Release, then replaces that asset after a validated build even when `publish_release` is false. This is deliberately separate from the immutable dataset releases and keeps one persistent cache copy without Actions cache storage.

The rolling cache contains parsed connection data and per-station topology entries with fetch timestamps. It is an indexer implementation detail, not an app asset; SkiNav downloads only the catalog and source packs.

The persistent cache is stored at `data/raw/openskimap/.overpass/` and is refreshed per station or connection after 120 days. Station topology requests are bounded to batches of 5,000 station source IDs by the checked-in Overpass configuration. The default request order is `overpass-api.de`, `maps.mail.ru`, `private.coffee`, then `overpass.osm.jp`; requests are paced and can use stale cached entries when all affected data is already available.

The public release contract is the root-level `latest.json`, `catalog.sqlite.gz`, and `pack-*.sqlite.gz` assets. The release tag in `latest.json` is the immutable tag used for the catalog and pack asset URLs; clients do not resolve individual assets through a moving `releases/latest` URL. The publishing workflow refuses to mutate an existing release tag.

The build writes that release contract directly under `output/`:

```text
output/
├── latest.json
├── catalog.sqlite.gz
└── pack-<number>.sqlite.gz
```

The catalog contains hierarchy, ISO metadata, pack references, and per-resort source statistics. Each compressed source pack contains normalized feature tables and ownership join tables. There is no legacy discovery index or archive-generation step.

For a dry run from a pushed branch:

```bash
gh workflow run release-indexes.yml \
  --ref <pushed-branch> \
  -f dataset_version=2026-06-03 \
  -f publish_release=false
```

For a release:

```bash
gh workflow run release-indexes.yml \
  --ref main \
  -f dataset_version=2026-06-03 \
  -f publish_release=true
```

## Development Checks

Lightweight checks that do not download GeoJSON:

```bash
cargo test
cargo run -- --help
cargo run --release -- all --skip-fetch
```

`cargo run --release -- all --skip-fetch` requires cached source files to already exist for the selected dataset version.

## License

OpenSkiMap combines OpenStreetMap and Skimap.org data. Preserve upstream attribution and license requirements when publishing derived artifacts.
