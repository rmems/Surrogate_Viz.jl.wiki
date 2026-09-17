<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-architecture-overview mirrored_by=Grok Build: Grok 4.5 (high) -->

# Architecture Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/grok_ozempic/warnings_only/validation.report.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/grok_ozempic/warnings_only/validation.report.json)

</details>

# Architecture Overview

Surrogate_Viz.jl is a Julia-based workbench designed for the analysis, discovery, and visualization of telemetry data emitted by the `corinth-canal` Rust simulator. The system primarily focuses on performing Symbolic Regression (via `SymbolicRegression.jl`) on SAAQ (Spiking Adaptive Activity Quantization) telemetry and generating comparative validation dashboards for Mixture-of-Experts (MoE) models.

Sources: [README.md:1-10](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:11-20](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Data Ingestion and Normalization

The system utilizes a specialized ingestion pipeline to transform raw simulator outputs into normalized DataFrames. It supports two primary data formats: SAAQ run bundles and Grok-Ozempic validation reports.

### SAAQ Bundle Pipeline
SAAQ bundles consist of `run_manifest.json` and `summary.json` files along with telemetry CSVs. The `SaaqNormalizer` processes these bundles to create a relational set of tables:
*   **runs_table.csv**: Identity and configuration of the run.
*   **metrics_table.csv**: Key performance indicators and telemetry summaries.
*   **warnings_table.csv**: Pipeline-specific warnings and severity levels.

Sources: [README.md:126-150](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Grok-Ozempic Pipeline
Grok-Ozempic ingestion focuses on tensor validation reports. The `GrokOzempicNormalizer` parses JSON reports to verify byte accounting, checksum coverage, and router violations.

| Field | Data Type | Description |
|---|---|---|
| `status` | String | PASS/FAIL status of the validation |
| `source_total_bytes` | Int64 | Total size of source tensors |
| `router_count` | Int64 | Number of routers analyzed |
| `failures` | Vector | Detailed failure entries |

Sources: [README.md:185-210](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [test/fixtures/grok_ozempic/warnings_only/validation.report.json]()

## Compute Backend Abstraction

Surrogate_Viz implements a backend abstraction layer allowing the system to toggle between CPU and GPU compute paths. This is managed through the `ComputeBackend` type system.

```mermaid
flowchart TD
    subgraph App[Surrogate_Viz Logic]
        SR[Symbolic Regression]
        VAL[Validation Scripts]
    end
    
    App --> B_SELECT{Backend Dispatch}
    
    subgraph Backends[Compute Backends]
        CPU[CPUBackend]
        GPU[CUDABackend]
    end
    
    B_SELECT -->|Default| CPU
    B_SELECT -->|Optional| GPU
    
    subgraph Hardware
        JULIA[Julia Runtime]
        CUDA[CUDA.jl / GPU]
    end
    
    CPU --> JULIA
    GPU -->|Fallback| CPU
    GPU --> CUDA
```
The diagram shows the dispatch logic where `CUDABackend` is an optional dependency that defaults to `CPUBackend` if CUDA is unavailable.

Sources: [README.md:103-124](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:22-26](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Analysis and Symbolic Regression

The core analytical purpose of the project is to run Symbolic Regression over latent telemetry to discover governing equations for neural behavior.

### Latent Discovery Flow
1.  **Ingestion**: `import_corinth_runs.jl` pulls telemetry from `corinth-canal`.
2.  **Discovery**: `SAAQ_latent_discovery.jl` executes `SymbolicRegression.jl` over population-level latent telemetry (per-timestep population aggregates imported from `corinth-canal` runs; CUDA kernels run on the RTX 5080).
3.  **Visualization**: Dashboard scripts (e.g., `plot_saaq1_5_validation.jl`) generate PNG artifacts and Markdown reports.

Sources: [README.md:70-101](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:1-20](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Project Dependency Structure

The project relies on a strictly defined set of Julia packages to manage data frames, JSON parsing, and symbolic regression.

| Dependency | Purpose |
|---|---|
| `SymbolicRegression` | Equation discovery from telemetry data |
| `DataFrames` | In-memory table manipulation |
| `Plots` | Generation of validation dashboards and PNG artifacts |
| `CSV` | Reading/Writing normalized telemetry tables |
| `CUDA` | (Optional) GPU acceleration for compute kernels |

Sources: [Project.toml:4-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [dev/Manifest.toml:22000-22020](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Manifest.toml)

## Comparison and Validation Dashboard

The system generates paired-run validation reports, comparing `heartbeat_off` (control) vs `heartbeat_on` (treatment) conditions across different MoE models.

```mermaid
sequenceDiagram
    participant S as Script (compare_saaq1_5)
    participant D as Data Directory
    participant P as Plotting Engine
    participant O as Output (Markdown/PNG)
    
    S->>D: Load baseline run (off)
    S->>D: Load treatment run (on)
    D-->>S: Return telemetry DataFrames
    S->>S: Compute Delta (on - off)
    S->>P: Generate comparison plots
    P-->>S: PNG Images
    S->>O: Write MD summary + PNG links
```
The sequence diagram illustrates the workflow for generating legacy paired-run analysis reports.

Sources: [README.md:225-245](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:25-50](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Summary
Surrogate_Viz.jl serves as the analytical bridge for `corinth-canal` telemetry. It architecture decouples data production (Rust simulator) from data analysis (Julia/Symbolic Regression), providing a normalized ingestion layer, a flexible compute backend, and automated visualization tools for monitoring MoE model behavior under various SAAQ rules.

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
