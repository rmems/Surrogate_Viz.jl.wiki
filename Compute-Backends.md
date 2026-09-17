<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-compute-backends mirrored_by=Grok Build: Grok 4.5 (high) -->

# Compute Backends

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/src/backend.jl)
- [ext/CUDABackendExt.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/ext/CUDABackendExt.jl)
</details>

# Compute Backends

The `Surrogate_Viz.jl` project utilizes a compute backend abstraction layer to support both CPU and GPU-accelerated processing of telemetry data. This system allows the workbench to handle high-volume SAAQ (Spiking Adaptive Activity Quantization) telemetry and SymbolicRegression.jl (SR.jl) hall-of-fame discoveries across different hardware environments.

The architecture is designed with a core abstraction that facilitates dispatching compute-intensive tasks, such as calculating deltas per tick and pairwise summaries, to either pure-Julia CPU implementations or CUDA-backed GPU implementations.

Sources: [README.md:99-105](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/main/src/backend.jl)

## Backend Architecture

The backend system is built around the `ComputeBackend` abstract type. This abstraction allows the core package to remain functional in CPU-only environments while providing an optional, high-performance path for users with CUDA-capable hardware.

### Supported Backends

| Backend Type | Implementation Basis | Availability |
| :--- | :--- | :--- |
| `CPUBackend()` | Pure-Julia | Default; always available. |
| `CUDABackend()` | `CUDA.jl` | Optional; requires manual installation of CUDA. |

Sources: [README.md:107-112](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/main/src/backend.jl)

### Logic and Dispatch Flow

The system uses runtime loading and standard Julia dispatch to manage the optional CUDA dependency. If a user attempts to use `CUDABackend()` without a functional CUDA installation, the system provides a graceful fallback to the CPU implementation with a warning.

### Walker-density fallback is announced (#57)

`walker_density_bins_and_counts` (`src/kernels.jl`, re-exported by
`Surrogate_Viz.jl`) picks the GPU-backed walker-density histogram only when
CUDA is installed **and** functional; otherwise it falls back to the CPU path
**and says so** — a `@warn` names the reason, e.g. "CUDA is not functional;
using CPU fallback for the walker density histogram", or (CUDA present but the
`CUDABackendExt` extension not loaded) suggests `using CUDA` to enable the GPU
path. Before #57 the code silently fell back in some configurations, and one
warning message disagreed with the actual selection logic.

```mermaid
flowchart TD
    Start[User Call] --> Input{Backend Type?}
    Input -- CPUBackend --> CPU[Execute CPU Kernel]
    Input -- CUDABackend --> CheckCUDA{CUDA Available?}
    CheckCUDA -- Yes --> GPU[Execute CUDA Kernel]
    CheckCUDA -- No --> Warning[Issue Warning]
    Warning --> CPU
    CPU --> End[Return Result]
    GPU --> End
```
The diagram shows the dispatch logic when a compute function (e.g., `summarise_run`) is called with a specific backend parameter.
Sources: [README.md:118-124](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/main/src/backend.jl)

## Key Implementation Components

### Backend Abstraction (`backend.jl`)
This file defines the `ComputeBackend` abstract type and the `CPUBackend` concrete type. It serves as the primary interface for compute kernels. Functions such as `summarise_run`, `pairwise_summary`, and `compute_delta_per_tick` accept a `backend` keyword argument to determine the execution path.

Sources: [README.md:114-116](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/main/src/backend.jl)

### CUDA Implementation (`ext/CUDABackendExt.jl`)
The `ext/CUDABackendExt.jl` package extension contains implementations specifically optimized for NVIDIA GPUs. It utilizes `CUDA.jl` for memory management and kernel execution. This backend is loaded via an extension mechanism defined in `Project.toml`.

Sources: [Project.toml:19](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [ext/CUDABackendExt.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/main/ext/CUDABackendExt.jl)

### Package Extensions
The project uses the Julia Package Extensions mechanism to keep `CUDA` as a weak dependency. This ensures that the core `Surrogate_Viz.jl` package does not have a heavy GPU dependency by default.

| Extension Name | Trigger Dependency | File Path |
| :--- | :--- | :--- |
| `CUDABackendExt` | `CUDA` | `ext/CUDABackendExt.jl` |

Sources: [Project.toml:16-19](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [dev/Manifest.toml:984-989](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Manifest.toml)

## Data Flow in Telemetry Analysis

Compute backends are primarily used during the ingestion and validation of SAAQ bundles. The backends process `latent_telemetry.csv` and `tick_telemetry.txt` to generate metrics like mean delta, max abs delta, and routing entropy.

```mermaid
sequenceDiagram
    participant S as Script (e.g. plot_saaq1_5)
    participant B as ComputeBackend
    participant D as DataFrames
    participant H as Hardware (CPU/GPU)

    S->>D: Load Telemetry CSVs
    S->>B: compute_delta_per_tick(data, backend)
    activate B
    B->>H: Dispatch Kernels
    H-->>B: Computed Vectors
    deactivate B
    B-->>S: Return Results
    S->>S: Generate Plots/Dashboards
```
The diagram illustrates the data flow from raw telemetry ingestion through the compute backend to final visualization artifacts.
Sources: [README.md:144-149](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:15-20](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Usage and Configuration

Backends are selected at runtime, often influenced by environment variables or script parameters.

*   **Default Behavior:** If no backend is specified, functions default to `CPUBackend()`.
*   **Manual Selection:** Users can explicitly pass the backend: `pairwise_summary(run_a, run_b, backend=CUDABackend())`.
*   **Environment Integration:** Scripts like `plot_saaq1_5_validation.jl` utilize the selected backend to process data for specific models like `olmoe_1b_7b_f16` or `qwen3_moe_iq3_m`.

Sources: [README.md:114-116](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:46-47](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Conclusion

The Compute Backend system in `Surrogate_Viz.jl` provides a flexible and scalable way to process SAAQ telemetry. By abstracting the execution layer, the project ensures portability across standard CPU environments while allowing for significant performance gains on CUDA-enabled workstations during complex symbolic regression and latent space exploration tasks.

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
