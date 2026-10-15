# SAAQ Validation CLI

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
</details>

The SAAQ Validation CLI validates and ingests telemetry run bundles emitted by the `corinth-canal` Rust simulator before Symbolic Regression discoveries or paired-run dashboards.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Core Commands

| Command | Action |
| --- | --- |
| `julia --project=. scripts/validate_saaq_bundle.jl <path>` | Validate a single SAAQ bundle (exit 0/1) |
| `julia --project=. scripts/ingest_saaq_bundles.jl <in> <out>` | Batch-ingest directory tree to CSVs |
| `julia --project=. scripts/build_saaq_dashboard.jl <in> <out>` | Build static HTML dashboard + Markdown summary |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Bundle Architecture

Required files:
- `run_manifest.json` — identity, model family, SAAQ rule, telemetry source
- `summary.json` — ticks, timing, determinism
- Optional: `tick_telemetry.txt`, `latent_telemetry.csv`

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Ingestion Output

1. **runs_table.csv** — one row per run
2. **metrics_table.csv** — long-format metrics
3. **warnings_table.csv** — non-fatal issues

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
