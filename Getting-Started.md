# Getting Started

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/scripts/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
</details>

Surrogate_Viz.jl is a Julia-based workbench designed for Symbolic Regression (SR) and visualization of SAAQ (Spiking Adaptive Activity Quantization) telemetry. It serves as a downstream analysis tool for data emitted by the Rust-based `corinth-canal` simulator, consuming dual-SAAQ CSVs and tick telemetry to produce "hall-of-fame" mathematical discoveries and paired-run validation dashboards.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Installation and Environment Setup

The project is managed using Julia's `Pkg` manager. It includes a main project environment, a specialized `dev` environment, and a `scripts` environment for standalone execution.

### Prerequisites
- Julia 1.12 (`[compat] julia = "1.12"`, so any 1.x from 1.12 up; CI uses `"1.12"`).
- (Optional) NVIDIA GPU for CUDA acceleration.

Sources: [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml), [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Initial Setup
To install all necessary dependencies, including core packages like `SymbolicRegression`, `DataFrames`, and `Plots`, execute the following commands in the repository root:

```bash
# Install dependencies
julia --project=. -e 'using Pkg; Pkg.instantiate()'

# Run the full test suite
julia --project=. -e 'using Pkg; Pkg.test()'
```

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)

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

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

### Core Components
| Component | Responsibility |
|---|---|
| **SaaqNormalizer** | Converts raw SAAQ bundles into normalized `DataFrames`. |
| **ComputeBackend** | Abstraction layer for `CPUBackend` and `CUDABackend`. |
| **SymbolicRegression.jl** | The engine used for discovering mathematical surrogates of latent telemetry. |
| **GrokOzempic** | specialized validator and loader for grok-ozempic report bundles. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)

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
# summarise_run / pairwise_summary: backend=CUDABackend() keyword
# compute_delta_per_tick(features, CUDABackend()): positional
# prepare_path_raster / prepare_spike_overlay default to CUDABackend()
```

See [CUDA Acceleration](CUDA-Acceleration) for the fallback rules.

### First plot and SR dry run

```bash
# 3-panel PNG from the tracked 10,000-tick OLMoE math/logic file
julia plot_latent_space.jl data/math_logic_tick_telemetry.txt map_olmoe_math_logic.png
# SR against a measured quality target, manifest only
QUALITY_CSV=path/to/tau_sweep.csv SR_ITERATIONS=0 julia SAAQ_quality_discovery.jl
```

See [Latent Space Plotting](Latent-Space-Plotting) and [SAAQ Quality Discovery](SAAQ-Quality-Discovery).

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)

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

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Validation and Reporting

The tool produces structured comparison reports, specifically for "heartbeat" experiments (comparing `control-off` vs `control-on` conditions).

### Metric Comparison Table
Reports compare runs based on the following telemetry columns:

| Metric | Source Column / Definition |
|---|---|
| **Delta** | `saaq_delta_q_v15_target` |
| **Entropy** | `routing_entropy` |
| **Timing** | Measured in milliseconds (ms) |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

### Legacy Lineup Analysis
For historical analysis, the `compare_full_lineup_saaq1_5.jl` script generates cross-model delta summaries for families such as Olmoe, Qwen3Moe, and DeepSeek2.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Summary

Surrogate_Viz.jl provides a robust framework for validating SAAQ telemetry through normalization, optional GPU kernels (with a CPU fallback), and symbolic discovery. By automating the transition from raw simulator output to formatted CSV tables and HTML dashboards, it enables consistent evaluation of Mixture-of-Experts (MoE) target models within the `corinth-canal` ecosystem.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
