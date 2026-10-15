# Troubleshooting & Fixes

<details>
<summary>Relevant source files</summary>

- [test/fixtures/bundles/failed_run/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/failed_run/summary.json)
- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
</details>

Identify failures in the SAAQ telemetry pipeline, resolve ingestion errors, and manage compute backend fallbacks.

## Run Failure Identification

Inspect `summary.json` in the bundle:

| Field | Description |
|---|---|
| `status` | Often `"FAILED"` on error |
| `error` | Failure message |
| `stacktrace` | Trace at failure |
| `ticks_completed` | Ticks before failure |

Sources: [test/fixtures/bundles/failed_run/summary.json:1-10](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/failed_run/summary.json#L1-L10)

## Validation Exit Codes

| Script | Exit 0 | Exit 1 |
|---|---|---|
| `validate_saaq_bundle.jl` | Valid | Errors |
| `validate_grok_ozempic_bundle.jl` | Valid | Errors |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Compute Backend Fallbacks

If `CUDABackend()` is unavailable, the system warns and falls back to `CPUBackend`.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Walker-density fallback is announced (#57)

`walker_density_bins_and_counts` chooses the GPU path only when CUDA is
functional; otherwise it falls back to CPU **with a `@warn` naming the reason**
(CUDA not functional, or `CUDABackendExt` not loaded — in which case `using
CUDA` is suggested). If you see that warning, check the CUDA installation or
`using CUDA` first.

The same two warnings, worded the same way, apply to `prepare_path_raster` and `prepare_spike_overlay` ("… for the path raster" / "… for the spike overlay", #63). Each warning is logged once per session (`maxlog = 1`). The paired-run reductions (`compute_run_stats`, `compute_pairwise_deltas`, `compute_delta_per_tick`) use one message for both cases: "CUDABackend requested but CUDA unavailable; using CPUBackend". To skip the warning on purpose, pass `CPUBackend()` to the visual kernels.

## Bundle load failures

- **grok-ozempic (#62):** bundles that fail to load are now reported, not
  skipped silently. A missing `validation.report.json` errors loudly.
- **Baseline-pair filter (#59):** "no blessed runs matched" / "expected exactly
  1 baseline run, found N" / "expected exactly 1 treatment run, found N" now
  name the actual cause — check `repeat_idx`, `model_slug`, and
  `telemetry_source` alignment across the pair.

## Environment Fix

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
