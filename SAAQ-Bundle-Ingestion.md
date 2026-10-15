# SAAQ Bundle Ingestion

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/unknown_extras/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/unknown_extras/run_manifest.json)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)
</details>

SAAQ Bundle Ingestion is a core capability of the `Surrogate_Viz.jl` workbench designed to process corinth-canal telemetry artifacts. The system enables the direct ingestion of run bundles from campaign directories, converting raw simulator outputs—including `latent_telemetry.csv` and `run_manifest.json`—into normalized DataFrames and static visual dashboards for paired-run analysis.

The ingestion pipeline facilitates the transition from raw telemetry emitted by Rust-based simulators to symbolic regression discoveries and paired-run validation. It supports recursively walking directory trees to identify and process bundles containing identity, status, model information, and primary SAAQ rules.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Ingestion Workflow and Architecture

The ingestion process follows a structured path from artifact identification to the generation of tabular data. The system utilizes specific Julia scripts to handle different stages of the pipeline: validation, normalization, and dashboard generation.

```mermaid
flowchart TD
    A[Input Directory] --> B{Find Manifests}
    B -- "run_manifest.json" --> C["load_saaq_bundle / validate_saaq_bundle"]
    C --> D[SaaqNormalizer]
    D --> E[Normalized CSVs]
    E --> F[Dashboard Builder]
    F --> G[Static HTML / Markdown]
    
    subgraph DataObjects["Data Objects"]
        E1["runs_table.csv"]
        E2["metrics_table.csv"]
        E3["warnings_table.csv"]
    end
    E --- DataObjects
```
*The ingestion flow moves from raw filesystem artifacts to normalized data structures used for visualization.* 
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Core Components
| Component | Responsibility |
|---|---|
| `scripts/validate_saaq_bundle.jl` | Validates a single bundle directory for schema compliance and file completeness. |
| `scripts/ingest_saaq_bundles.jl` | Recursively crawls a directory tree to produce three core normalized CSV tables. |
| `scripts/build_saaq_dashboard.jl` | Consumes normalized CSVs to generate static HTML dashboards and Markdown summaries. |
| `SaaqNormalizer.jl` | Core logic for converting SAAQ bundles into Julia DataFrames. |
| `src/Surrogate_Viz.jl` (`load_saaq_bundle` / `validate_saaq_bundle`) | Logic for loading and validating manifest and summary JSON files. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Data Model and Manifest Schema

The ingestion system relies on a standardized JSON manifest (`run_manifest.json`) that defines the metadata for each simulation run. This manifest includes model architecture, SAAQ rules, and telemetry paths.

### Manifest Fields
The following fields are typically found in a successful synthetic bundle manifest:

| Field | Description | Type |
|---|---|---|
| `run_id` | Unique identifier for the run. | String |
| `model_slug` | Identifier for the MiE target model (e.g., `olmoe-1b-7b`). | String |
| `saaq_rule` | The specific SAAQ algorithm applied (e.g., `SaaqV1_5SqrtRate`). | String |
| `telemetry_source` | The origin of the data (e.g., `csv_re4_path_tracing_telemetry`). | String |
| `generated_files` | List of files included in the bundle (e.g., `latent_telemetry.csv`). | Vector{String} |
| `ticks` | Total number of simulation steps completed. | Integer |

Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:2-36](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json#L2-L36), [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:2-15](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json#L2-L15)

### Handling Extensions
The system is designed to be resilient to "unknown extras," preserving custom or experimental fields found in the manifest by capturing them as `extra_<field>` during normalization.
Sources: [test/fixtures/bundles/unknown_extras/run_manifest.json:30-32](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/unknown_extras/run_manifest.json#L30-L32), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Normalized Outputs

Upon ingestion of a directory tree, the system produces a set of normalized CSV files. These files represent the source of truth for all subsequent visualization and analysis scripts.

```mermaid
erDiagram
    RUNS ||--o{ METRICS : contains
    RUNS ||--o{ WARNINGS : generates
    RUNS {
        string run_id
        string status
        string model_slug
        string saaq_rule
        string telemetry_source
    }
    METRICS {
        string run_id
        string name
        float value
        string category
    }
    WARNINGS {
        string run_id
        string category
        string message
        string severity
    }
```
*Entity relationship between the three primary normalized tables generated during ingestion.*
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Dashboard Generation
The `build_saaq_dashboard.jl` script converts these tables into a time-stamped report directory containing:
*   `dashboard.html`: A compact visual overview with interactive tables.
*   `summary.md`: A markdown summary focusing on the run overview.
*   Copies of the source normalized CSVs for traceability.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Comparison and Validation Logic

Ingested bundles are often used for paired-run analysis, comparing "baseline" vs "treatment" (or "heartbeat control") conditions.

### Paired-Run Metrics
When comparing runs (e.g., SAAQ 1.5 Heartbeat Comparison), the system calculates deltas between paired rows of telemetry data. Key metrics derived after ingestion include:

| Metric | Derivation | Source File Example |
|---|---|---|
| **Mean delta** | Average difference in SAAQ targets between runs. | `outputs/full_lineup/full_lineup_saaq15_comparison.md` |
| **Routing Entropy** | Measure of expert selection distribution. | `outputs/full_lineup/full_lineup_saaq15_comparison.md` |
| **Ticks Effective** | Adjusted tick count considering wraparound loops. | `test/fixtures/bundles/synthetic_smokescreen/run_manifest.json` |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:23-25](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json#L23-L25)

### Compute Backend Interaction
During the processing of ingested telemetry, the system can utilize different compute backends. The `summarise_run` and `pairwise_summary` functions accept a `backend` parameter, allowing for CPU-based computation or GPU acceleration via `CUDA.jl`.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)

## Summary
SAAQ Bundle Ingestion provides a standardized entry point for model telemetry into the `Surrogate_Viz.jl` ecosystem. By transforming directory-based artifacts into normalized tabular data, it bridges the gap between raw simulator outputs and high-level analytical dashboards, ensuring consistent handling of model metadata, telemetry schemas, and experimental metrics.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
