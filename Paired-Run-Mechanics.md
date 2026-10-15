# Paired Run Mechanics

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md)
- [test/fixtures/selected_runs.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/selected_runs.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/summary.json)
</details>

Paired run mechanics refer to the architectural system within `Surrogate_Viz.jl` used to validate Mixture-of-Experts (MoE) models by comparing two distinct telemetry streams—typically a control run (baseline) and an experimental run (treatment). This system facilitates the detection of variance in routing behavior, SAAQ (Spiking Adaptive Activity Quantization) delta changes, and entropy shifts between different execution conditions.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md)

## Architecture and Data Flow

The system consumes paired datasets emitted by the Rust-based `corinth-canal` simulator. These datasets are organized into bundles that include identity manifests, metric summaries, and raw CSV telemetry. The core logic involves loading these bundles, detecting specific telemetry columns (such as `saaq_delta` or `routing_entropy`), and performing pairwise subtraction to compute deltas per tick.

### Core Comparison Logic

The analysis pipeline follows a specific flow where runs are ingested, normalized into DataFrames, and then compared across shared time steps (ticks).

```mermaid
flowchart TD
    A[corinth-canal Artifacts] --> B{Bundle Loader}
    B -->|run_manifest.json| C[Run Identity]
    B -->|summary.json| D[Metrics & Determinism]
    B -->|latent_telemetry.csv| E[Raw Signal Tables]
    
    C --> F[SaaqNormalizer]
    D --> F
    E --> F
    
    F --> G[summarise_run]
    G --> H[pairwise_summary]
    H --> I[Validation Dashboard]
```
The workflow ensures that only "blessed" or matching runs are compared by validating `repeat_idx`, `model_slug`, and `telemetry_source` across the pair.

Since #59, `compare_saaq1_5_baseline_pair.jl` **explains why the baseline-pair
filter matched nothing** instead of dying silently: "no blessed runs matched",
"expected exactly 1 baseline run, found N", or "expected exactly 1 treatment
run, found N" — the actual cause is in the message, not in a fixed narrative.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [test/fixtures/selected_runs.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/selected_runs.toml)

## Key Components and Functions

The implementation relies on several key modules and functions to handle the mathematical comparison of paired runs.

| Function/Struct | Description |
| :--- | :--- |
| `summarise_run` | Generates high-level stats for a single run, including row counts and timestamp ranges. |
| `pairwise_summary` | Computes the differential between two runs (e.g., Treatment - Baseline). |
| `compute_delta_per_tick` | Calculates row-by-row differences in SAAQ targets or routing entropy. |
| `detect_delta_column` | Automatically identifies columns like `saaq_delta_q_v15_target` for analysis. |
| `load_saaq_bundle` / `validate_saaq_bundle` | Validates the integrity and directory structure of ingested SAAQ artifacts. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Paired Run Data Schema

Each run within a pair is defined by its manifest and summary files. For a comparison to be valid, specific fields must align between the two runs.

### Manifest Structure (`run_manifest.json`)
The manifest identifies the architectural parameters of the run to ensure the "Treatment" and "Baseline" are comparable.
*   **model_slug**: The specific MoE model (e.g., `olmoe-1b-7b`).
*   **saaq_rule**: The quantization rule used (e.g., `SaaqV1_5SqrtRate`).
*   **telemetry_source**: The origin of the data (e.g., `csv_re4_path_tracing_telemetry`).
*   **repeat_idx**: Used to ensure comparisons happen between the same deterministic repeat iteration.

Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:1-35](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json#L1-L35), [test/fixtures/selected_runs.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/selected_runs.toml)

### Summary Metrics (`summary.json`)
The summary provides the statistical data points used in the final dashboard tables.
*   **ticks_completed**: Total duration of the run.
*   **latent_rows**: Number of rows in the telemetry CSV.
*   **repeat_determinism**: A status flag indicating if the run matches previous iterations.

Sources: [test/fixtures/bundles/successful_synthetic/summary.json:1-20](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/summary.json#L1-L20)

## Comparison Metrics

The primary output of the Paired Run Mechanics is a set of differential metrics. These allow researchers to see the impact of features like the "heartbeat control" or different prompt profiles.

| Metric | Calculation | Significance |
| :--- | :--- | :--- |
| **Mean Delta (on - off)** | Average difference in SAAQ target values across all ticks. | Measures global shift in quantization error. |
| **Max Abs Delta** | The largest absolute difference found at any single tick. | Identifies transient spikes or instabilities. |
| **Mean Entropy Delta** | Difference in routing entropy between experimental conditions. | Shows how much the "heartbeat" or signal affects expert routing diversity. |
| **Paired Rows** | Total number of ticks where both runs have overlapping data. | Validates the temporal alignment of the telemetry. |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md)

## Compute Backend Abstraction

To handle large telemetry files (e.g., 2000+ rows per run across multiple models), the system uses a `ComputeBackend` abstraction.

```mermaid
sequenceDiagram
    participant S as Scripts
    participant B as Backend (CPU/CUDA)
    participant K as Kernels
    S->>B: pairwise_summary(df_on, df_off)
    activate B
    B->>K: dispatch compute_delta(rows)
    K-->>B: delta_vector
    deactivate B
    B-->>S: summary_metrics
```

`summarise_run` and `pairwise_summary` take `backend` as a keyword that defaults to `CPUBackend()`. `CUDABackend()` moves only the mean and max reductions to the GPU (in `Float32`). No paired-run script in the repo passes a backend, and SR is not routed through this layer. See [Compute Backends](Compute-Backends).

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Summary

Paired Run Mechanics provide a standardized framework for validating model performance against baselines within the `Surrogate_Viz.jl` workbench. By utilizing structured bundles and a unified normalization pipeline, the system generates automated dashboards that highlight subtle shifts in routing entropy and quantization deltas, ensuring deterministic and reproducible analysis of MoE telemetry.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
