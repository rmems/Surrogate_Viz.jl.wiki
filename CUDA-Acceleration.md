# CUDA Acceleration

<details>
<summary>Relevant source files</summary>

- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/backend.jl)
- [src/kernels.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl)
- [ext/CUDABackendExt.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/ext/CUDABackendExt.jl)
- [plot_latent_space.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_latent_space.jl)
- [.github/scripts/run_cuda_visuals.sh](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/.github/scripts/run_cuda_visuals.sh)
- [test/runtests.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl)
</details>

CUDA support in `Surrogate_Viz.jl` is optional. `CUDA` is a **weak dependency** (`[weakdeps]`, compat `CUDA = "6.1"`), and all GPU code lives in the package extension `CUDABackendExt` ([ext/CUDABackendExt.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/ext/CUDABackendExt.jl)), which Julia loads only after something in the session runs `using CUDA`. There is no `src/cuda_backend.jl`.

Sources: [Project.toml#L16-L24](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml#L16-L23), [src/kernels.jl#L122-L133](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L122-L133)

## What runs on the GPU

There are two groups of GPU code: the summary kernels used by the paired-run helpers, and the visual kernels added for the first OLMoE PNG dashboard (#45 histogram, #63 path raster and spike overlay).

| Public entry point (in `src/`) | GPU implementation (in `ext/`) | What the GPU does |
|---|---|---|
| `compute_pairwise_deltas(off, on, CUDABackend())` | `_compute_pairwise_deltas_cuda` | `on .- off` on `Float32` CuArrays, then mean and max-abs |
| `compute_run_stats(delta, entropy, CUDABackend())` | `_compute_run_stats_cuda` | mean / max of deltas, mean of entropy on `Float32` CuArrays |
| `compute_delta_per_tick(features, CUDABackend())` (and the `timestamps, features` method) | `_compute_delta_per_tick_cuda` | `diff(...; dims=1)` on a `Float32` CuArray |
| `walker_density_bins_and_counts` (exported) / `cuda_best_walker_density_histogram` (not exported) | `_cuda_best_walker_density_histogram` → `hist_kernel!` | 1-D atomic histogram of `best_walker` |
| `prepare_path_raster(ticks, walkers, CUDABackend())` | `_cuda_prepare_path_raster` → `raster2d_kernel!` | 2-D `(walker bin, tick bin)` occupancy counts with `CUDA.@atomic` |
| `prepare_spike_overlay(ticks, walkers, weights, CUDABackend())` | `_cuda_prepare_spike_overlay` → `spike2d_kernel!` | atomic per-bin weight sums and counts; the mean is taken on the host |

`summarise_run` and `pairwise_summary` take a `backend` **keyword** (default `CPUBackend()`) and pass it on to `compute_run_stats` / `compute_pairwise_deltas`. `compute_delta_per_tick`, `prepare_path_raster` and `prepare_spike_overlay` take the backend as a **positional** argument.

GPU math runs in `Float32` (inputs are converted with `Float32.(...)`), and results are converted back to `Float64`/`Int` on the host.

Sources: [src/kernels.jl#L59-L119](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L59-L119), [src/Surrogate_Viz.jl#L83-L121](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl#L83-L121), [ext/CUDABackendExt.jl#L9-L215](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/ext/CUDABackendExt.jl#L9-L215)

## How a call reaches the GPU

Every `CUDABackend` method checks two things before using the GPU: `has_cuda()` (which loads CUDA by its package id and calls `CUDA.functional()`), and `Base.get_extension(Surrogate_Viz, :CUDABackendExt)`. The extension functions are then called through `Base.invokelatest` to avoid world-age errors.

```mermaid
flowchart TD
    Call["Call with CUDABackend()"] --> Has{"has_cuda()?"}
    Has -->|"false"| WarnA["@warn: CUDA is not functional"]
    Has -->|"true"| Ext{"CUDABackendExt loaded?"}
    Ext -->|"no"| WarnB["@warn: extension not loaded, run using CUDA"]
    Ext -->|"yes"| GPU["invokelatest(ext._cuda_...)"]
    WarnA --> CPU["Plain-Julia CPU kernel"]
    WarnB --> CPU
    CPU --> Out["Same result shape"]
    GPU --> Out
```

The warning text differs by group:

- **Visual kernels** (walker density, path raster, spike overlay) name the reason. They say either "CUDA is not functional; using CPU fallback for the …" or "CUDA is functional but the CUDABackendExt extension is not loaded; … Run `using CUDA` to enable the GPU path." Each warning uses `maxlog = 1`. Walker density keeps its own dispatcher (`_walker_histogram_dispatch`, #57). Path raster and spike overlay share `_visual_kernel_dispatch`.
- **Summary kernels** (`compute_pairwise_deltas`, `compute_run_stats`, `compute_delta_per_tick`) use one message for both cases: "CUDABackend requested but CUDA unavailable; using CPUBackend".

Passing `CPUBackend()` to `prepare_path_raster` / `prepare_spike_overlay` uses the CPU path with no warning. `walker_density_bins_and_counts` has no backend argument: it always tries the GPU first and warns when it falls back.

Sources: [src/backend.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/backend.jl), [src/kernels.jl#L146-L191](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L146-L191), [src/kernels.jl#L340-L359](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L340-L359)

## Path raster and spike overlay (#63)

Both functions bin `(tick, best_walker)` pairs onto a grid of `n_walker_bins × n_tick_bins` (defaults 128 × 256, `max_walker = 2047`) and return named tuples:

| Function | Returns | Rule |
|---|---|---|
| `prepare_path_raster(ticks, walkers[, backend])` | `(; tick_edges, walker_edges, counts)` | Count of finite `(tick, walker)` pairs per bin |
| `prepare_spike_overlay(ticks, walkers, weights[, backend])` | `(; tick_edges, walker_edges, intensity)` | Mean of finite weights per bin; empty bins are `0.0` |
| `prepare_spike_overlay(ticks, walkers[, backend])` | same | Every walker visit counts as weight 1 ("walker is a spike") |

`is_finite_visual(x)` rejects `missing`, `NaN` and `Inf`. Non-finite coordinates and weights are skipped, so the grids never contain `NaN`. Quiet ticks (firing rate 0.0, entropy 1.0) are finite and stay in the grid as real samples. Tick edges span the finite tick range. A single-tick input gets a width of 1, and an all-non-finite input falls back to `[0, 1]`. The default backend is `CUDABackend()`, so a call with no backend argument goes through the dispatch above. Empty inputs on the GPU path go straight to the CPU implementation.

On the GPU the grids are flattened 1-D buffers (so each atomic uses one linear index) and reshaped to `(n_walker_bins, n_tick_bins)` to match the CPU layout. Launches use 256 threads and `min(1024, cld(n, 256))` blocks, with a grid-stride loop.

Sources: [src/kernels.jl#L213-L466](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl#L211-L466), [ext/CUDABackendExt.jl#L100-L215](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/ext/CUDABackendExt.jl#L100-L215)

## Who uses it

- **`plot_latent_space.jl`** is the only script that picks `CUDABackend`. It uses `CUDABackend()` when `has_cuda()` is true and otherwise uses `CPUBackend()`, and adds " (CUDA)" to panel titles on the GPU path. See [Latent Space Plotting](Latent-Space-Plotting).
- The paired-run scripts (`plot_saaq1_5_validation.jl`, `compare_*.jl`) and the SR scripts do not pass a backend, so `summarise_run` / `pairwise_summary` run on the CPU default.

Sources: [plot_latent_space.jl#L79-L111](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_latent_space.jl#L79-L111)

## Setup

```julia
using Pkg
Pkg.add("CUDA")      # optional; never installed by Pkg.instantiate()
using CUDA           # attaches CUDABackendExt
using Surrogate_Viz
compute_delta_per_tick(features, CUDABackend())
prepare_path_raster(ticks, walkers)          # CUDABackend() is the default here
```

The extension does **not** define a public `cuda_best_walker_density_histogram`. An earlier version did, and that replaced the parent method when the extension loaded (the "Method overwriting is not permitted during Module precompilation" error). The comment at the end of the extension explains this.

Sources: [ext/CUDABackendExt.jl#L217-L232](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/ext/CUDABackendExt.jl#L217-L232)

## Testing

`test/runtests.jl` covers the CPU kernels, the fallback warnings and the GPU path when it is available:

- `CUDA path (if available)` and `CUDABackend falls back to CPU when CUDA is absent`
- `walker density histogram — CPU kernel correctness`, `walker_density_bins_and_counts — edges and dispatch`, `walker density — GPU fallback is announced, not silent`
- `is_finite_visual — quiet ticks vs NaN`, `prepare_path_raster — occupancy, NaN skip, CPUBackend`, `prepare_spike_overlay — NaN-robust mean, quiet zeros`, `path raster / spike overlay — GPU fallback is announced`
- `first OLMoE math_logic tick raster — no NaN in grids`: reads the 10,000 tick rows of `data/math_logic_tick_telemetry.txt` and checks the raster sums to 10,000 with no `NaN` in the overlay

On the self-hosted GPU runner, the `cuda-visuals` job runs [.github/scripts/run_cuda_visuals.sh](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/.github/scripts/run_cuda_visuals.sh) inside `nvidia/cuda:13.2.0-devel-ubuntu22.04` with Julia 1.12.0. The script asserts `CUDA.functional()` and runs all three visual kernels on 100 synthetic ticks. It checks the raster sums to 100 and the overlay is all finite, then renders `plot_latent_space.jl` headlessly. See [CI, Docker, and Runners](CI-Docker-and-Runners).

Sources: [test/runtests.jl#L585-L884](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl#L585-L884)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; Project.toml has no version field, julia = "1.12")*
