# Data Normalization to CSV

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/scripts/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)
</details>

The Data Normalization system in `Surrogate_Viz.jl` serves as a critical bridge between raw telemetry emitted by the Rust-based `corinth-canal` simulator and the Julia-based visualization and discovery tools. Its primary purpose is to ingest heterogeneous data formats—including JSON manifests, binary/text tick telemetry, and validation reports—and transform them into structured, flattened CSV tables that are optimized for analysis with `DataFrames.jl` and `SymbolicRegression.jl`.

This process ensures that experimental results from various Mixture-of-Experts (MoE) models and campaign types are represented in a uniform schema. By standardizing the output into `runs_table.csv`, `metrics_table.csv`, and specific issue/warning tables, the system enables consistent dashboard generation and cross-model performance comparisons.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Ingestion Architecture and Pipelines

The project implements two distinct normalization pipelines: one for SAAQ (Spiking Adaptive Activity Quantization) telemetry and one for "Grok-Ozempic" validation reports. Both pipelines follow a recursive directory-walking pattern to discover raw data bundles.

### SAAQ Normalization Flow
The SAAQ pipeline consumes run bundles containing identity manifests and execution summaries.

```mermaid
flowchart TD
    A[Input Directory] --> B{Recursive Walk}
    B --> C[Find run_manifest.json]
    C --> D[Load SAAQ Bundle]
    D --> E[SaaqNormalizer.jl]
    E --> F[(runs_table.csv)]
    E --> G[(metrics_table.csv)]
    E --> H[(warnings_table.csv)]
    F & G & H --> I[Dashboard Generator]
```

This flow is triggered by the `ingest_saaq_bundles.jl` script, which processes directories and outputs standardized CSVs.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Grok-Ozempic Normalization Flow
The Grok-Ozempic pipeline specializes in validation report ingestion, focusing on tensor counts and byte accounting.

```mermaid
flowchart TD
    A[Input Directory] --> B{Recursive Walk}
    B --> C[Find validation.report.json]
    C --> D[Load Grok-Ozempic Bundle]
    D --> E[GrokOzempicNormalizer.jl]
    E --> F[(runs_table.csv)]
    E --> G[(metrics_table.csv)]
    E --> H[(issues_table.csv)]
```

The programmatic API allows for individual bundle loading via `load_grok_ozempic_bundle` or batch processing via `normalize_grok_ozempic_dir`.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Data Models and CSV Schemas

The normalization process flattens complex nested JSON structures into relational-style tables.

### SAAQ Normalized Tables
The SAAQ ingestion produces three primary CSV files with the following schemas:

| File | Column Focus | Description |
|---|---|---|
| `runs_table.csv` | Identity, Status, Model, Rule | Captures metadata about the specific simulator run. |
| `metrics_table.csv` | run_id, Name, Value, Category | Long-format table containing performance and telemetry metrics. |
| `warnings_table.csv` | run_id, Message, Severity | Log of issues encountered during the run or ingestion. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Grok-Ozempic Normalized Tables
The Grok-Ozempic pipeline utilizes a similar structure but tailored to tensor validation:

| File | Field Highlights |
|---|---|
| `runs_table.csv` | Status (PASS/FAIL), tensor counts, byte accounting results. |
| `metrics_table.csv` | Bundle path, specific metric values (e.g., source_total_bytes). |
| `issues_table.csv` | Failure/warning categories, affected tensors, and messages. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Component Roles

The normalization logic is partitioned into specific files within the `src/normalizers/` directory to handle different data sources.

| Component | Responsibility | Relevant Files |
|---|---|---|
| **SaaqNormalizer** | Converts SAAQ bundles into DataFrames. | `src/normalizers/SaaqNormalizer.jl` |
| **GrokOzempicNormalizer** | Processes validation reports and failure vectors. | `src/normalizers/GrokOzempicNormalizer.jl` |
| **Bundle loader** | Loads and validates manifests/summaries via `load_saaq_bundle` / `validate_saaq_bundle`. | `src/Surrogate_Viz.jl` |
| **ComputeBackend** | Provides abstraction for processing large telemetry CSVs (CPU/CUDA). | `src/backend.jl`, `ext/CUDABackendExt.jl` |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)

## Sequence of Normalization Operations

The following sequence diagram illustrates the programmatic interaction when a user ingests a directory of results.

```mermaid
sequenceDiagram
    participant User
    participant Script as "ingest_saaq_bundles.jl"
    participant Norm as "SaaqNormalizer"
    participant FS as "File System"
    
    User->>Script: Run ingestion script
    Script->>FS: Scan <input_dir>
    loop For each manifest
        FS-->>Script: return run_manifest.json
        Script->>Norm: normalize_bundle(path)
        Norm->>FS: Load summary.json
        Norm->>Norm: Flatten to DataFrames
        Norm-->>Script: return DataFrames
    end
    Script->>FS: Write CSV files to <output_dir>
```

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Summary of Normalized Metrics

Normalization often includes derived metrics used in downstream analysis. For instance, in "full_lineup" comparisons, the normalization and summary logic calculates deltas between baseline and treatment runs.

- **Paired Row Calculation:** Determining the intersection of timestamps between two runs.
- **Delta per Tick:** Computing `(on - off)` values for target signals.
- **Entropy Normalization:** Standardizing routing entropy values across different MoE architectures like Olmoe, Qwen3Moe, and LlamaMoe.

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
