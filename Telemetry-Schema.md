# Telemetry Schema

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/summary.json)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/unknown_extras/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/unknown_extras/run_manifest.json)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/selected_runs.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/selected_runs.toml)
</details>

The Telemetry Schema in `Surrogate_Viz.jl` defines the structure and format of data emitted by the Rust-based `corinth-canal` simulator and ingested by the Julia visualization workbench. The schema supports various Mixture-of-Experts (MoE) models and encapsulates run metadata, performance metrics, and high-dimensional latent space data.

This telemetry is organized into "SAAQ Bundles," which contain structured JSON manifests and summaries alongside raw CSV/TXT telemetry files. The system facilitates Symbolic Regression (SR) and paired-run validation dashboards by normalizing these heterogeneous sources into tabular formats.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Run Identity and Metadata (Run Manifest)

Each run produces a `run_manifest.json` that serves as the primary identity document for the telemetry bundle. It captures the model architecture, simulation parameters, and the specific SAAQ (Spiking Adaptive Activity Quantization) rules applied during the run.

### Manifest Fields

| Field | Description |
|---|---|
| `run_id` | Unique identifier for the simulation run. |
| `model_slug` | Identifier for the MoE model (e.g., `olmoe-1b-7b`, `llama-3.2-1b`). |
| `saaq_rule` | The specific SAAQ logic applied, such as `SaaqV1_5SqrtRate`. |
| `telemetry_source` | Source type, typically `csv_re4_path_tracing_telemetry`. |
| `ticks` / `ticks_effective` | Number of simulation steps completed. |
| `generated_files` | List of associated telemetry files (e.g., `latent_telemetry.csv`). |

Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:2-35](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json#L2-L35), [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:2-33](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json#L2-L33)

### Data Relationship Diagram
The following diagram illustrates how the `run_manifest.json` links the model identity to the specific telemetry outputs.

```mermaid
erDiagram
    MANIFEST ||--o{ TELEMETRY_FILES : "defines"
    MANIFEST {
        string run_id
        string model_slug
        string saaq_rule
        int ticks
    }
    TELEMETRY_FILES {
        string filename
        string path
    }
    SUMMARY ||--|| MANIFEST : "references"
    SUMMARY {
        object metrics
        string manifest_path
    }
```
Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json), [test/fixtures/bundles/successful_synthetic/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/summary.json)

## Performance and Quality Metrics (Summary)

The `summary.json` file provides aggregated results and performance statistics derived from the raw telemetry. It includes timing data, row counts for latent space data, and determinism checks.

### Metrics Schema

| Metric | Type | Description |
|---|---|---|
| `ticks_completed` | Integer | Total successful simulation steps. |
| `latent_rows` | Integer | Number of entries in the latent space CSV. |
| `mean_tick_elapsed_us` | Float | Average time per simulation tick in microseconds. |
| `repeat_determinism` | String | Status of run consistency (e.g., `"matched"`). |
| `first_timestamp_ms` | Integer | Start time of the telemetry stream. |
| `last_timestamp_ms` | Integer | End time of the telemetry stream. |

Sources: [test/fixtures/bundles/successful_synthetic/summary.json:16-23](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/summary.json#L16-L23), [test/fixtures/bundles/unknown_extras/summary.json:16-26](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/unknown_extras/summary.json#L16-L25)

## Latent and Tick Telemetry

Raw telemetry is emitted in two primary formats: `latent_telemetry.csv` and `tick_telemetry.txt`. These files contain high-frequency data used for symbolic discovery and dashboard generation.

### Latent Telemetry Schema
The `latent_telemetry.csv` file contains time-series data related to router behavior and SAAQ targets. Key columns include:
*   **Time Indicators**: `ms` or timestamp columns.
*   **Target Signals**: `saaq_delta_q_v15_target` (used for SAAQ 1.5 validation).
*   **Entropy Metrics**: `routing_entropy`, representing the distribution of expert activations.
Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Ingestion Data Flow
The `SaaqNormalizer` processes these bundles to produce normalized tables for analysis.

```mermaid
flowchart TD
    A[SAAQ Bundle Dir] --> B{SaaqNormalizer}
    B --> C[runs_table.csv]
    B --> D[metrics_table.csv]
    B --> E[warnings_table.csv]
    C --> F[Dashboard Generator]
    D --> F
    E --> F
    F --> G[HTML Dashboard]
```
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Normalized Output Schema

When bundles are ingested into normalized CSV tables via `scripts/ingest_saaq_bundles.jl`, they adhere to the following structures:

### Runs Table
Contains identity, model, and status information for every run found in the input directory tree.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Metrics Table
| Column | Description |
|---|---|
| `run_id` | Foreign key to the Runs Table. |
| `name` | The metric name (e.g., `mean_tick_elapsed_us`). |
| `value` | The numeric or string value. |
| `category` | Classification of the metric. |
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Issues/Warnings Table
Tracks failures and warnings encountered during validation, including the category, message, and severity.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Summary
The Telemetry Schema provides a robust framework for capturing the execution state of Mixture-of-Experts simulations. By combining metadata in `run_manifest.json`, aggregated metrics in `summary.json`, and high-resolution time-series data in `latent_telemetry.csv`, the project enables automated validation and symbolic discovery across diverse model families and SAAQ rules.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
