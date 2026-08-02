<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-troubleshooting mirrored_by=Grok Build: Grok 4.5 (high) -->

# Troubleshooting & Fixes

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [test/fixtures/bundles/failed_run/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/failed_run/summary.json)
- [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Research%20notes/notes.md)
- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
</details>

# Troubleshooting & Fixes

Troubleshooting and fixes within `Surrogate_Viz.jl` involve identifying failures in the SAAQ telemetry pipeline, resolving ingestion errors for synthetic and real run bundles, and managing compute backend fallbacks. The system is designed to consume telemetry from the `corinth-canal` simulator and provide validation dashboards, necessitating robust error handling when bundles are malformed or execution environments lack specific hardware acceleration.

This section covers the common failure modes identified in run summaries, validation script exit codes, and historical hygiene cleanup efforts to maintain project structure.

## Run Failure Identification

The project utilizes a structured `summary.json` file within each run bundle to track the status of telemetry processing. A failed run is explicitly flagged in this metadata, providing a starting point for troubleshooting.

```mermaid
flowchart TD
    A[Run Execution] --> B{Check Status}
    B -- "status: 'FAILED'" --> C[Inspect summary.json]
    B -- "status: 'SUCCESS'" --> D[Proceed to Normalization]
    C --> E[Check Error Message]
    C --> F[Check Stacktrace]
    E --> G[Identify Component Failure]
```
*The diagram shows the decision flow when a run fails as recorded in the bundle metadata.*

### Key Failure Metadata
When a run fails, the `summary.json` file contains specific fields used to diagnose the issue:

| Field | Description |
|---|---|
| `status` | Set to `"FAILED"` during processing errors. |
| `error` | A string description of the failure. |
| `stacktrace` | Detailed execution trace at the time of failure. |
| `ticks_completed` | Number of successful simulator ticks before failure. |

Sources: [test/fixtures/bundles/failed_run/summary.json:1-10](), [README.md:144-150](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Validation and Ingestion Troubleshooting

Validation scripts are the primary tools for diagnosing local bundle issues. These scripts utilize exit codes to signal success or failure to the user or CI/CD pipelines.

### Validation Script Exit Codes
| Script | Command | Exit Code 0 | Exit Code 1 |
|---|---|---|---|
| `validate_saaq_bundle.jl` | `julia scripts/validate_saaq_bundle.jl <path>` | Bundle is valid | Bundle has errors |
| `validate_grok_ozempic_bundle.jl` | `julia scripts/validate_grok_ozempic_bundle.jl <path>` | Report is valid | Report has errors |

Sources: [README.md:154-156](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:182-184](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Ingestion Path Errors
Troubleshooting ingestion often revolves around path validation. The system explicitly rejects specific path types to prevent security risks or malformed data tree traversal:
*   **Traversal Rejection:** Paths attempting to move outside the intended directory.
*   **Absolute Path Rejection:** Ensures relative path safety within the data/output structure.

Sources: [README.md:275-276](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Compute Backend Fallbacks

`Surrogate_Viz.jl` supports optional GPU acceleration via `CUDABackend()`. A common "silent" fix implemented in the architecture is the automatic fallback mechanism when CUDA is unavailable.

```mermaid
sequenceDiagram
    participant User
    participant SV as Surrogate_Viz
    participant CUDA as CUDA.jl
    participant CPU as CPUBackend
    
    User->>SV: summarise_run(backend=CUDABackend())
    SV->>CUDA: Check for functional GPU
    alt CUDA Unavailable
        CUDA--xSV: Not Functional / Not Installed
        SV->>User: Emit Warning
        SV->>CPU: Execute on CPU
        CPU-->>User: Return Results
    else CUDA Functional
        CUDA-->>SV: GPU Available
        SV->>CUDA: Execute Kernels
        CUDA-->>User: Return Results
    end
```
*The sequence diagram illustrates the automatic fallback logic when the requested GPU backend fails to load or find hardware.*

Sources: [README.md:120-138](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Project Hygiene and Legacy Data Issues

Historical troubleshooting led to a significant "hygiene cleanup" (GH#40 / MET-115). This was required to resolve issues with GGUF-style placeholders and unused target models that produced no results.

### Resolved Maintenance Issues
*   **Placeholder Removal:** GGUF-style placeholder directories under `data/` and `outputs/` were deleted as they contained only `.gitkeep` files and caused confusion in the lineup.
*   **Unused Targets:** Models like `glm46v_flash_q8_0` were removed because they failed to produce results in the active lineup.
*   **Legacy Scripts:** The `compare_full_lineup_saaq1_5.jl` script now includes an early error check to prevent generating empty PNG artifacts if no matching legacy runs are found.

Sources: [README.md:65-90](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:225-230](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Environment and Dependency Fixes

If the project fails to load, ensure the Julia environment is correctly instantiated. The project strictly defines version compatibility for its dependencies.

### Dependency Constraints
| Dependency | Required Version |
|---|---|
| `julia` | `1.12` |
| `DataFrames` | `1.6` |
| `SymbolicRegression` | `1.13.2` |
| `CSV` | `0.10.16` |

Sources: [Project.toml:23-35](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

### Quick Fix Command
To resolve environment mismatches or missing packages:
```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```
Sources: [README.md:14-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Summary
Troubleshooting in `Surrogate_Viz.jl` primarily involves verifying the `status` field in `summary.json` for individual runs, utilizing validation scripts to catch bundle errors before ingestion, and relying on the built-in CPU fallback for compute backend issues. Maintenance fixes are largely automated through normalization scripts that convert raw, potentially inconsistent simulator outputs into clean, queryable CSV tables (`runs_table.csv`, `metrics_table.csv`, and `warnings_table.csv`).

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
