<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-saaq-validation-cli mirrored_by=Grok Build: Grok 4.5 (high) -->

# SAAQ Validation CLI

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
</details>

# SAAQ Validation CLI

The SAAQ Validation CLI validates and ingests telemetry run bundles emitted by the `corinth-canal` Rust simulator before Symbolic Regression discoveries or paired-run dashboards.

Sources: [README.md:1-12](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:144-148](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Core Commands

| Command | Action |
| --- | --- |
| `julia --project=. scripts/validate_saaq_bundle.jl <path>` | Validate a single SAAQ bundle (exit 0/1) |
| `julia --project=. scripts/ingest_saaq_bundles.jl <in> <out>` | Batch-ingest directory tree to CSVs |
| `julia --project=. scripts/build_saaq_dashboard.jl <in> <out>` | Build static HTML dashboard + Markdown summary |

Sources: [README.md:20-27](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:151-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Bundle Architecture

Required files:
- `run_manifest.json` — identity, model family, SAAQ rule, telemetry source
- `summary.json` — ticks, timing, determinism
- Optional: `tick_telemetry.txt`, `latent_telemetry.csv`

Sources: [README.md:132-143](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Ingestion Output

1. **runs_table.csv** — one row per run
2. **metrics_table.csv** — long-format metrics
3. **warnings_table.csv** — non-fatal issues

Sources: [README.md:159-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
