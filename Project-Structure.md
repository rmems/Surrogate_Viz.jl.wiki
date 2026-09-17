<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-project-structure mirrored_by=Grok Build: Grok 4.5 (high) -->

# Project Structure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/scripts/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
</details>

# Project Structure

Surrogate_Viz.jl is a Julia-based workbench designed for symbolic regression and visualization of SAAQ (Spiking Adaptive Activity Quantization) telemetry. The project acts as a bridge between raw telemetry data emitted by the `corinth-canal` Rust simulator and high-level analytical tools like `SymbolicRegression.jl` and static HTML dashboards.

The architecture follows a modular design that separates data ingestion (normalization), computational backends (CPU/GPU dispatch), and reporting outputs. It utilizes a "one-way data flow" where simulator outputs are imported into the repository, processed into normalized CSV tables, and finally visualized as dashboards or symbolic models.

Sources: [README.md:1-8](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:143-154](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Core Module and Source Organization

The `src/` directory contains the primary logic for the `Surrogate_Viz` module. This includes the module definition, computational kernels, and specialized normalizers for different bundle types.

### Directory Layout

| Path | Description |
|---|---|
| `src/Surrogate_Viz.jl` | Main module entry point; handles includes, exports, and paired-run logic. |
| `src/backend.jl` | Defines the `ComputeBackend` abstraction (CPU vs CUDA). |
| `src/kernels.jl` | Contains CPU-specific implementations for compute kernels. |
| `ext/CUDABackendExt.jl` | Provides CUDA-backed implementations via the `CUDABackendExt` package extension. |
| `src/normalizers/` | Contains logic to convert SAAQ and Grok-Ozempic bundles into DataFrames. |

Sources: [README.md:54-62](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Dependency Management

The project is structured with a primary `Project.toml` and specialized environments for scripts and development.

```mermaid
graph TD
    Root[Project Root] --> P[Project.toml]
    Root --> S[scripts/Project.toml]
    Root --> D[dev/Manifest.toml]
    S -.->|Source Path| Root
    D -.->|Workspace Member| Root
```
The root `Project.toml` defines the core dependencies including `CSV`, `DataFrames`, `JSON`, and `SymbolicRegression`. The `scripts/` environment references the parent package as a source.

Sources: [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/main/scripts/Project.toml), [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Manifest.toml)

## Data Pipeline and Ingestion

The project implements a multi-stage pipeline to transform raw telemetry into actionable insights. This pipeline handles two main types of data: SAAQ bundles and Grok-Ozempic reports.

### Telemetry Processing Flow

```mermaid
flowchart TD
    Raw[corinth-canal artifacts] --> Import[import_corinth_runs.jl]
    Import --> Local[data/corinth_runs/]
    Local --> Validate[validate_saaq_bundle.jl]
    Validate --> Ingest[ingest_saaq_bundles.jl]
    Ingest --> Tables[Normalized CSV Tables]
    Tables --> Dash[build_saaq_dashboard.jl]
    Dash --> HTML[Static HTML Dashboards]
```
The ingestion process converts a recursive directory tree of run manifests and metrics into three standardized tables:
1. **runs_table.csv**: Identity and metadata per run.
2. **metrics_table.csv**: Numerical values and categories.
3. **warnings_table.csv**: Log messages and severity levels.

Sources: [README.md:103-112](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:114-123](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Compute Backend Abstraction

`Surrogate_Viz.jl` utilizes a dispatch-based backend system to support optional GPU acceleration while maintaining a pure-Julia CPU fallback.

| Backend | Implementation Details |
|---|---|
| `CPUBackend()` | Default. Pure-Julia computation on the CPU. |
| `CUDABackend()` | Optional. Uses `CUDA.jl`. Falls back to CPU if hardware/drivers are missing. |

The system uses runtime loading for CUDA to ensure the package remains usable in CPU-only environments without forcing heavy dependencies.

Sources: [README.md:85-94](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:17-21](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Analysis and Reporting

The final stage of the project structure involves generating comparative reports and symbolic models.

### Reporting Artifacts
- **Dashboards**: Static HTML and Markdown summaries generated from normalized tables.
- **SR Results**: symbolic models produced by `SymbolicRegression.jl` (stored in `sr_results/`).
- **Legacy Lineups**: Historical comparisons for specific campaigns like `full_lineup` using heartbeat-paired runs.

### Model Target Hierarchy
Telemetry analysis is currently targeted at several Mixture-of-Experts (MoE) models, with data organized by slugs:
- `olmoe_1b_7b_f16`
- `qwen3_moe_iq3_m`
- `gemma4_26b_a4b_iq4_nl`
- `deepseek_coder_v2_lite_q6_k_l`

Sources: [README.md:32-44](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:156-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Summary of File Relationships

The repository maintains a strict separation of concerns between telemetry production (external) and telemetry analysis (internal).

```mermaid
classDiagram
    class Surrogate_Viz {
        <<Module>>
        +CPUBackend backend
        +CUDABackend backend
        +load_grok_ozempic_bundle()
        +summarise_run()
    }
    class Normalizer {
        +runs_table
        +metrics_table
        +warnings_table
    }
    class Scripts {
        +ingest_saaq_bundles.jl
        +validate_saaq_bundle.jl
        +build_saaq_dashboard.jl
    }
    
    Surrogate_Viz --> Normalizer : uses
    Scripts --> Surrogate_Viz : imports
```

Sources: [README.md:54-68](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:133-141](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/main/scripts/Project.toml)

## Script entry points are guarded (#52, #61)

The top-level scripts (`compare_full_lineup_saaq1_5.jl`,
`compare_saaq1_5_baseline_pair.jl`, `import_corinth_runs.jl`,
`plot_latent_space.jl`, `plot_saaq1_5_validation.jl`, `SAAQ_discovery.jl`, and
`scripts/*.jl`) use `PROGRAM_FILE`-guarded `main()` entry points and accept
`--help`. Loading a script (e.g. from `test/smoke_scripts_test.jl`, which runs
load smoke tests over them) no longer executes the pipeline as a side effect.

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
