<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-troubleshooting mirrored_by=Grok Build: Grok 4.5 (high) -->

# Troubleshooting & Fixes

<details>
<summary>Relevant source files</summary>

- [test/fixtures/bundles/failed_run/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/failed_run/summary.json)
- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
</details>

# Troubleshooting & Fixes

Identify failures in the SAAQ telemetry pipeline, resolve ingestion errors, and manage compute backend fallbacks.

## Run Failure Identification

Inspect `summary.json` in the bundle:

| Field | Description |
|---|---|
| `status` | Often `"FAILED"` on error |
| `error` | Failure message |
| `stacktrace` | Trace at failure |
| `ticks_completed` | Ticks before failure |

Sources: [test/fixtures/bundles/failed_run/summary.json:1-10]()

## Validation Exit Codes

| Script | Exit 0 | Exit 1 |
|---|---|---|
| `validate_saaq_bundle.jl` | Valid | Errors |
| `validate_grok_ozempic_bundle.jl` | Valid | Errors |

Sources: [README.md:154-156](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:182-184](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Compute Backend Fallbacks

If `CUDABackend()` is unavailable, the system warns and falls back to `CPUBackend`.

Sources: [README.md:120-138](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Walker-density fallback is announced (#57)

`walker_density_bins_and_counts` chooses the GPU path only when CUDA is
functional; otherwise it falls back to CPU **with a `@warn` naming the reason**
(CUDA not functional, or `CUDABackendExt` not loaded — in which case `using
CUDA` is suggested). If you see that warning, check the CUDA installation or
`using CUDA` first.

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
Sources: [README.md:14-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-16*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
