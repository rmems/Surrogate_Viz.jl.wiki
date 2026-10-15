# Compute Backends

<details>
<summary>Relevant source files</summary>

- [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/backend.jl)
- [src/kernels.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl)
- [src/Surrogate_Viz.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl)
- [ext/CUDABackendExt.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/ext/CUDABackendExt.jl)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
</details>

`Surrogate_Viz` selects CPU or GPU code through Julia multiple dispatch on a small type hierarchy. The CPU path is always present. The GPU path is the optional `CUDABackendExt` package extension (see [CUDA Acceleration](CUDA-Acceleration)).

## Types

[src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/backend.jl) is 22 lines long:

| Name | Kind | Role |
|---|---|---|
| `ComputeBackend` | abstract type | Supertype used in signatures |
| `CPUBackend()` | concrete struct | Pure-Julia kernels in `src/kernels.jl` |
| `CUDABackend()` | concrete struct | GPU kernels in `ext/CUDABackendExt.jl`, with a CPU fallback |
| `has_cuda()` | function | Loads `CUDA` by its package id and returns `CUDA.functional()`. Returns `false` when CUDA is not installed (`ArgumentError`, `ErrorException` or `LoadError`); other errors are rethrown. |

All four are exported.

## Backend-aware functions

| Function | How the backend is passed | Default |
|---|---|---|
| `summarise_run(df, run, delta_col, entropy_col; backend)` | keyword | `CPUBackend()` |
| `pairwise_summary(off_df, on_df, delta_col, entropy_col; backend)` | keyword | `CPUBackend()` |
| `compute_delta_per_tick(features, backend)` / `(timestamps, features, backend)` | positional, required | none |
| `compute_pairwise_deltas`, `compute_run_stats` (internal, not exported) | positional | none |
| `prepare_path_raster(ticks, walkers[, backend])` | positional, optional | `CUDABackend()` |
| `prepare_spike_overlay(ticks, walkers[, weights][, backend])` | positional, optional | `CUDABackend()` |
| `walker_density_bins_and_counts(best_walkers; n_bins, max_walker)` | none (always tries GPU first) | — |

Note that the defaults differ: the paired-run helpers default to the CPU, and the visual kernels default to `CUDABackend()`, which falls back to the CPU with a one-time warning.

Sources: [src/Surrogate_Viz.jl#L83-L121](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl#L83-L121), [src/kernels.jl#L1-L119](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L1-L119), [src/kernels.jl#L182-L191](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L182-L191), [src/kernels.jl#L361-L466](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L361-L466)

## Dispatch

```mermaid
flowchart LR
    Caller["Caller"] -->|"CPUBackend()"| CPUK["CPU methods in src/kernels.jl"]
    Caller -->|"CUDABackend()"| Shim["CUDABackend shim in src/kernels.jl"]
    Shim -->|"has_cuda() and extension loaded"| Ext["ext/CUDABackendExt.jl via invokelatest"]
    Shim -->|"otherwise, with @warn"| CPUK
```

The `CUDABackend` methods always exist in the core package, so callers can pass `CUDABackend()` without loading `CUDA` first. Each method calls `Base.get_extension(@__MODULE__, :CUDABackendExt)` and uses the extension only if it is attached.

## Where backends are used today

- `plot_latent_space.jl` chooses `CUDABackend()` when `has_cuda()` is true and otherwise `CPUBackend()`, then calls `prepare_path_raster`, `prepare_spike_overlay` and `walker_density_bins_and_counts`.
- No other root script or `scripts/*.jl` entry point passes a backend. The paired-run dashboards therefore use the `CPUBackend()` default, and the SR drivers do not use the backend layer.
- `SymbolicRegression.jl` searches run on the CPU and are not part of this abstraction.

Sources: [plot_latent_space.jl#L79-L111](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_latent_space.jl#L79-L111)

## Tests

`ComputeBackend types`, `compute_delta_per_tick — CPUBackend`, `compute_delta_per_tick — with timestamps`, `pairwise_summary — CPUBackend no-regression`, `summarise_run — CPUBackend no-regression`, `CUDA path (if available)` and `CUDABackend falls back to CPU when CUDA is absent` in [test/runtests.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl#L511-L671).

## Related

- [CUDA Acceleration](CUDA-Acceleration)
- [Paired Run Mechanics](Paired-Run-Mechanics)
- [Latent Space Plotting](Latent-Space-Plotting)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
