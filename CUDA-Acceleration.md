<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-cuda-kernels mirrored_by=Grok Build: Grok 4.5 (high) -->

# CUDA Acceleration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [dev/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
- [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Research%20notes/notes.md)
</details>

# CUDA Acceleration

## Introduction
CUDA Acceleration in `Surrogate_Viz.jl` provides an optional GPU-backed high-performance path for processing SAAQ telemetry and paired-run discovery. By leveraging `CUDA.jl`, the system can significantly speed up mathematical operations and kernel-based computations compared to the default pure-Julia CPU implementation. This acceleration is particularly relevant for handling dual-SAAQ CSVs and tick telemetry emitted during large-scale simulations.

Sources: [README.md:3-6](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:129-133](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

The system employs a `ComputeBackend` abstraction layer. This allows the core module to remain usable in CPU-only environments while dynamically enabling GPU features when a functional CUDA environment is detected.

Sources: [README.md:144-148](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Architecture and Backend Abstraction

The project uses a dispatch-based backend strategy to separate high-level logic from hardware-specific implementations. The core logic is defined in `src/Surrogate_Viz.jl`, which dispatches to specific backends defined in `src/backend.jl`.

### Backend Types
The system supports two primary backend types:

| Backend | Implementation | Use Case |
|---|---|---|
| `CPUBackend()` | Default pure-Julia computation. | Standard environments without NVIDIA GPUs. |
| `CUDABackend()` | GPU acceleration via `CUDA.jl`. | Performance-critical processing on CUDA-capable hardware. |

Sources: [README.md:131-133](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:144-148](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Dependency Management
CUDA is treated as an optional, weak dependency. The project configuration ensures that `CUDA.jl` is only loaded if the user explicitly installs and uses it, preventing bloated installs for CPU-only users.

*   **Weak Dependency:** Defined in `Project.toml` under `[weakdeps]`.
*   **Extension:** The `CUDABackendExt` extension is triggered when the `CUDA` package is loaded.
*   **Dev Environment:** The `dev/Project.toml` explicitly includes `CUDA` to allow for LanguageServer analysis of GPU-backed code paths.

Sources: [Project.toml:21-25](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [dev/Project.toml:1-8](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Project.toml)

## Logic and Data Flow

The CUDA implementation involves runtime loading and normal Julia dispatch. When a user passes `backend=CUDABackend()` to core functions, the system attempts to execute GPU-optimized kernels.

```mermaid
flowchart TD
    User([User Call]) --> Func{Core Function}
    Func -->|backend=CPUBackend| CPU[CPU Kernel Dispatch]
    Func -->|backend=CUDABackend| Check{CUDA Available?}
    Check -->|Yes| GPU[CUDA Kernel Dispatch]
    Check -->|No| Warning[Warning Issued]
    Warning --> CPU
    CPU --> Result([Computation Result])
    GPU --> Result
```
*The diagram shows the dispatch logic for selecting between CPU and GPU computation paths.*

Sources: [README.md:139-148](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Key Accelerated Functions
Acceleration is primarily applied to functions involving heavy array manipulations or telemetry summaries:
*   `summarise_run`: Summarizes individual simulation runs.
*   `pairwise_summary`: Compares two runs (e.g., baseline vs. treatment).
*   `compute_delta_per_tick`: Calculates changes in telemetry values over time.

Sources: [README.md:139-141](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:273-275](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Implementation Details and Research Findings

### GPU Kernel Precision
Research notes indicate that CUDA kernels in this project are sensitive to data types. Early implementation attempts faced issues where kernels specifically searched for `F32` (Float32) data types while the incoming data was `F16` (Float16/Half-precision). This highlights the necessity of precise type matching in GPU-accelerated symbolic regression and telemetry processing.

Sources: [Research notes/notes.md:1-5]()

### Hardware Adaptation
The project utilizes L2 Normalization to manage hardware states. During testing, it was observed that changes in input vectors (e.g., shifting from "Teaching OMLoE" prompts to "Rust syntax" prompts) resulted in distinct graph outputs. This confirmed that the L2 Normalization was effectively forcing the hardware to adopt new states rather than falling into a "lazy resting state."

Sources: [Research notes/notes.md:5-9]()

## Setup and Validation

To enable CUDA acceleration, users must manually add the `CUDA` package to their Julia environment:

```julia
using Pkg
Pkg.add("CUDA")
using CUDA
using Surrogate_Viz

# Execute summary using GPU
summarise_run(run_data, backend=CUDABackend())
```

Sources: [README.md:135-141](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Testing and Parity
The test suite includes parity checks between GPU and CPU paths to ensure mathematical consistency. The `test/runtests.jl` script specifically covers:
*   `ComputeBackend` type validation.
*   `has_cuda()` detection logic.
*   Parity checks (if CUDA is functional on the host).

Sources: [README.md:267-275](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Conclusion
CUDA Acceleration in `Surrogate_Viz.jl` is a modular, optional feature that provides high-performance telemetry processing. By utilizing a backend abstraction, the project maintains a lightweight core while offering significant speedups for users with compatible NVIDIA hardware. The system is designed for type-specific kernel execution (e.g., F16) and relies on the Julia extension system for dynamic loading.

Sources: [README.md:144-148](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Research notes/notes.md:1-5]()

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
