<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-saaq-validation-cli mirrored_by=Grok Build: Grok 4.5 (high) -->

# SAAQ Validation CLI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/skipped_run/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/skipped_run/run_manifest.json)
- [test/fixtures/bundles/unknown_extras/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/unknown_extras/run_manifest.json)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)

</details>

# SAAQ Validation CLI

The SAAQ Validation CLI is a command-line interface within the `Surrogate_Viz.jl` workbench designed to validate and ingest telemetry run bundles emitted by the `corinth-canal` Rust simulator. Its primary purpose is to ensure the integrity of SAAQ (Surrogate-Assisted Activation Quantization) artifacts before they are used for Symbolic Regression (SR) discoveries or paired-run validation dashboards. 

The CLI provides two main entry points: one for validating a single bundle and another for batch-ingesting directory trees into normalized CSV tables. It operates on synthetic fixtures and real telemetry data, verifying metadata such as model slugs, SAAQ rules, and telemetry row counts.
Sources: [README.md:1-12](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:144-148](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Core Functionality and Commands

The CLI allows developers to interface with the SAAQ ingestion pipeline through specific Julia scripts. These scripts manage the lifecycle of a run bundle, from initial validation to final dashboard generation.

### Key CLI Commands

| Command | Action |
| --- | --- |
| `julia --project=. scripts/validate_saaq_bundle.jl <path>` | Validates a single SAAQ bundle. Returns exit code 0 on success, 1 on failure. |
| `julia --project=. scripts/ingest_saaq_bundles.jl <in> <out>` | Recursively walks a directory to find `run_manifest.json` files and normalizes them into CSVs. |
| `julia --project=. scripts/build_saaq_dashboard.jl <in> <out>` | Converts normalized CSV tables into a static HTML dashboard and Markdown summary. |

Sources: [README.md:20-27](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:151-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Bundle Architecture and Data Schema

A SAAQ bundle is defined as a directory containing specific identity and telemetry files. The CLI relies on a `run_manifest.json` to define the run's metadata and a `summary.json` for metrics.

### Required Bundle Files
- `run_manifest.json`: Contains run identity, model family, SAAQ rule, and telemetry source.
- `summary.json`: Contains metrics such as ticks completed, timing, and repeat determinism.
- `tick_telemetry.txt` & `latent_telemetry.csv`: The raw telemetry data produced by the simulator.

Sources: [README.md:132-143](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [test/fixtures/bundles/successful_synthetic/run_manifest.json:37-42]()

### Ingestion Logic Flow
The ingestion process transforms hierarchical run directories into flattened relational tables for analysis.

```mermaid
flowchart TD
    A[Input Directory] --> B{Find run_manifest.json}
    B --> C[Load Bundle Metadata]
    C --> D[Validate Fields]
    D --> E[Normalize to DataFrames]
    E --> F[Write runs_table.csv]
    E --> G[Write metrics_table.csv]
    E --> H[Write warnings_table.csv]
```
The diagram shows the recursive directory walking and the transformation of JSON metadata into normalized CSV structures.
Sources: [README.md:154-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Data Models and Fields

The CLI validates specific fields within the `run_manifest.json`. The following table describes the standard schema used for synthetic and real runs.

| Field | Description | Example |
| --- | --- | --- |
| `run_id` | Unique identifier for the telemetry run | `test_synthetic_20260528T120000` |
| `model_slug` | The slug of the model being evaluated | `olmoe-1b-7b` |
| `saaq_rule` | The quantization rule applied | `SaaqV1_5SqrtRate` |
| `telemetry_source` | The telemetry provider type | `csv_re4_path_tracing_telemetry` |
| `validation_status` | The status of the run | `synthetic`, `completed`, or `skipped` |

Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:2-20](), [test/fixtures/bundles/skipped_run/run_manifest.json:16]()

### Validation States
The CLI handles different run outcomes based on the `validation_status` and `error` fields:
- **Synthetic/Completed**: Standard successful runs.
- **Skipped**: Runs that failed due to environmental constraints (e.g., "Model weights not available").
- **Unknown Extras**: The CLI is designed to be forward-compatible, preserving unrecognized fields as "extra" data during normalization.

Sources: [test/fixtures/bundles/skipped_run/run_manifest.json:16-17](), [test/fixtures/bundles/unknown_extras/run_manifest.json:30-32]()

## Normalized Output Structure

After processing via `ingest_saaq_bundles.jl`, the CLI produces three primary CSV files:

1.  **runs_table.csv**: One row per run, containing identity, model, status, and telemetry source information.
2.  **metrics_table.csv**: Long-format table containing run IDs, metric names (e.g., `Mean delta`), and values.
3.  **warnings_table.csv**: Logs any non-fatal issues encountered during the run or ingestion.

Sources: [README.md:159-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:32-40](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Comparison and Reporting

The CLI outputs serve as the foundation for paired-run validation. By comparing `heartbeat_off` and `heartbeat_on` conditions, the tool calculates deltas across model families.

```mermaid
sequenceDiagram
    participant CLI as Ingestion Script
    participant CSV as Normalized CSVs
    participant Dash as Dashboard Script
    participant HTML as Static HTML Report

    CLI->>CSV: Normalize JSON to CSV
    CSV->>Dash: Load CSV Tables
    Dash->>Dash: Calculate Paired-Run Deltas
    Dash->>HTML: Generate dashboard.html
    Dash->>HTML: Generate summary.md
```
This sequence illustrates the data flow from raw ingestion to the generation of human-readable validation reports.
Sources: [README.md:165-174](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:1-10](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

The SAAQ Validation CLI ensures that data flowing from the `corinth-canal` simulator into the `Surrogate_Viz.jl` SR pipeline is consistent, correctly mapped to model slugs, and free of telemetry errors. Through its ingestion and normalization scripts, it enables repeatable cross-model comparisons for various MoE architectures.
Sources: [README.md:195-200](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:1-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
