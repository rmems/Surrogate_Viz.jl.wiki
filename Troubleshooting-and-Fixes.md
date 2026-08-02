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

## Environment Fix

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```
Sources: [README.md:14-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
