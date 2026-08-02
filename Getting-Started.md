<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-home mirrored_by=Grok Build: Grok 4.5 (high) -->

# Getting Started

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/scripts/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
</details>

# Getting Started

Surrogate_Viz.jl is a Julia-based workbench designed for Symbolic Regression (SR) and visualization of SAAQ (Sequence-Aware Adaptive Quantization) telemetry. It serves as a downstream analysis tool for data emitted by the Rust-based `corinth-canal` simulator, consuming dual-SAAQ CSVs and tick telemetry to produce "hall-of-fame" mathematical discoveries and paired-run validation dashboards.

Sources: [README.md:1-5](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:1-7](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Installation and Environment Setup

The project is managed using Julia's `Pkg` manager. It includes a main project environment, a specialized `dev` environment, and a `scripts` environment for standalone execution.

### Prerequisites
- Julia 1.12 or higher.
- (Optional) NVIDIA GPU for CUDA acceleration.

Sources: [Project.toml:29](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [dev/Manifest.toml:3](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Manifest.toml), [README.md:10-14](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Initial Setup
To install all necessary dependencies, including core packages like `SymbolicRegression`, `DataFrames`, and `Plots`, execute the following commands in the repository root:

```bash
# Install dependencies
julia --project=. -e 'using Pkg; Pkg.instantiate()'

# Run the full test suite
julia --project=. -e 'using Pkg; Pkg.test()'
```

Sources: [README.md:11-14](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:5-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## System Architecture and Data Flow

Surrogate_Viz.jl functions as a consumer in a one-way data flow from the `corinth-canal` simulator. It processes specific telemetry bundles into normalized formats for visualization.

### High-Level Data Flow
The following diagram illustrates how telemetry data moves from the simulator into analytical outputs:

```mermaid
graph TD
    A[corinth-canal Simulator] -->|Emits| B[SAAQ Bundle]
    B --> C{Surrogate_Viz.jl}
    C --> D[Normalized CSV Tables]
    D --> E[HTML Dashboards]
    D --> F[SR.jl Hall of Fame]
    C --> G[Validation Reports]
```
The system consumes `run_manifest.json` and `summary.json` files alongside telemetry CSVs to build comparative metrics.

Sources: [README.md:120-130](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:175-185](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:9-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

### Core Components
| Component | Responsibility |
|---|---|
| **SaaqNormalizer** | Converts raw SAAQ bundles into normalized `DataFrames`. |
| **ComputeBackend** | Abstraction layer for `CPUBackend` and `CUDABackend`. |
| **SymbolicRegression.jl** | The engine used for discovering mathematical surrogates of latent telemetry. |
| **GrokOzempic** | specialized validator and loader for grok-ozempic report bundles. |

Sources: [README.md:65-75](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:135-145](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:13](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Compute Backends

The system supports a polymorphic backend architecture to handle intensive telemetry processing.

| Backend | Implementation | Notes |
|---|---|---|
| `CPUBackend()` | Pure Julia | Default; no external dependencies required. |
| `CUDABackend()` | CUDA.jl | Optional; falls back to CPU if hardware/drivers are missing. |

To use GPU acceleration, you must explicitly add the CUDA package:
```julia
using Pkg; Pkg.add("CUDA")
using CUDA
# Pass backend=CUDABackend() to compatible functions
```

Sources: [README.md:85-110](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:17-21](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## SAAQ Bundle Management

Bundles are directories containing telemetry and metadata. Each bundle typically contains a `run_manifest.json` for identity and a `summary.json` for metrics like timing and determinism.

### Ingestion Workflow
The ingestion process transforms hierarchical directory structures into flat, queryable tables.

```mermaid
flowchart TD
    Start[Input Directory] --> Walk[Recursive Walk]
    Walk --> Find[Locate run_manifest.json]
    Find --> Load[Load Bundle]
    Load --> Norm[Normalize to Tables]
    Norm --> Export[Write runs_table.csv, metrics_table.csv, warnings_table.csv]
```

### Ingestion Commands
```bash
# Validate a single bundle
julia --project=. scripts/validate_saaq_bundle.jl test/fixtures/bundles/successful_synthetic/

# Ingest fixtures into normalized CSVs
julia --project=. scripts/ingest_saaq_bundles.jl test/fixtures/bundles/ /tmp/saaq_normalized/
```

Sources: [README.md:17-25](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:120-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Validation and Reporting

The tool produces structured comparison reports, specifically for "heartbeat" experiments (comparing `control-off` vs `control-on` conditions).

### Metric Comparison Table
Reports compare runs based on the following telemetry columns:

| Metric | Source Column / Definition |
|---|---|
| **Delta** | `saaq_delta_q_v15_target` |
| **Entropy** | `routing_entropy` |
| **Timing** | Measured in milliseconds (ms) |

Sources: [README.md:205-215](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:12-25](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

### Legacy Lineup Analysis
For historical analysis, the `compare_full_lineup_saaq1_5.jl` script generates cross-model delta summaries for families such as Olmoe, Qwen3Moe, and DeepSeek2.

Sources: [README.md:190-200](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:100-110](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Summary

Surrogate_Viz.jl provides a robust framework for validating SAAQ telemetry through normalization, GPU-accelerated delta computation, and symbolic discovery. By automating the transition from raw simulator output to formatted CSV tables and HTML dashboards, it enables consistent evaluation of Mixture-of-Experts (MoE) target models within the `corinth-canal` ecosystem.

Sources: [README.md:5-9](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:135-140](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
