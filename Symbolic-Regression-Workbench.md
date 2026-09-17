<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-symbolic-regression-workbench mirrored_by=Grok Build: Grok 4.5 (high) -->

# Symbolic Regression Workbench

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/unknown_extras/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/unknown_extras/run_manifest.json)
</details>

# Symbolic Regression Workbench

The Symbolic Regression (SR) Workbench, implemented within the `Surrogate_Viz.jl` project, is a Julia-based environment designed for analyzing SAAQ (Spiking Adaptive Activity Quantization) telemetry from the `corinth-canal` Rust simulator. It serves as a specialized driver for `SymbolicRegression.jl`, enabling the discovery of mathematical expressions that describe the behavior of Mixture-of-Experts (MoE) models and their underlying telemetry signals.

The workbench consumes dual-SAAQ CSVs and tick telemetry to produce "hall-of-fame" mathematical discoveries. These discoveries are integrated with paired-run validation dashboards to visualize model performance and signal deltas, particularly in the context of SAAQ 1.5 rule implementations.

Sources: [README.md:1-8](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:177-185](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## System Architecture and Data Flow

The workbench operates on a one-way data flow model where artifacts from the `corinth-canal` simulator are ingested, normalized, and then processed for symbolic regression and visualization.

### Data Ingestion Pipeline

The ingestion process transforms raw run bundles into normalized DataFrames. Each bundle typically contains identity information (`run_manifest.json`), performance metrics (`summary.json`), and raw telemetry data (`latent_telemetry.csv`, `tick_telemetry.txt`).

```mermaid
flowchart TD
    A[corinth-canal artifacts] --> B{SaaqNormalizer}
    B --> C[runs_table.csv]
    B --> D[metrics_table.csv]
    B --> E[warnings_table.csv]
    C & D & E --> F[SymbolicRegression.jl]
    F --> G[sr_results/]
    C & D & E --> H[plot_saaq1_5_validation.jl]
    H --> I[HTML Dashboards]
```
The diagram shows the transition from raw simulator outputs to normalized tables used by the regression engine and visualization scripts.
Sources: [README.md:92-113](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:187-194](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Compute Backends

The workbench abstracts computation to support both CPU and GPU execution. This is critical for handling the intensive mathematical searches performed by `SymbolicRegression.jl`.

| Backend | Implementation | Notes |
| :--- | :--- | :--- |
| `CPUBackend()` | Pure-Julia | Default; used for standard compute kernels. |
| `CUDABackend()` | `CUDA.jl` | Optional; falls back to CPU if hardware is unavailable. |

Sources: [README.md:73-86](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:13-16](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Core Components and Discovery

### Symbolic Regression Drivers
The workbench utilizes specific scripts to target different telemetry layers:
*   **`SAAQ_discovery.jl`**: Performs SR over raw RE4 telemetry.
*   **`SAAQ_latent_discovery.jl`**: Targets the population-level latent telemetry columns for expression discovery.

Sources: [README.md:65-66](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Target MoE Models
The workbench identifies and tracks several active Mixture-of-Experts models. These models are categorized by their "slugs" which determine the output directories for results.

| # | Slug | Notes |
| :--- | :--- | :--- |
| 1 | `olmoe_1b_7b_f16` | Baseline OLMoE 1B-7B |
| 2 | `qwen3_moe_iq3_m` | Qwen3 MoE family |
| 3 | `deepseek_coder_v2_lite_q6_k_l` | DeepSeek2 |
| 4 | `llama_3_2_dark_champion_q5_k_m` | Llama MoE |

Sources: [README.md:21-36](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:7-14](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Data Structures and Manifests

The `run_manifest.json` file is the primary data structure defining the context of a telemetry run for the regression engine.

### Run Manifest Schema
Significant fields used for analysis include:

| Field | Description | Example |
| :--- | :--- | :--- |
| `saaq_rule` | The quantization rule applied. | `SaaqV1_5SqrtRate` |
| `routing_tensor_name` | The weight tensor targeted for routing. | `blk.0.ffn_gate_inp.weight` |
| `telemetry_source` | Source of the data stream. | `csv_re4_path_tracing_telemetry` |
| `ticks_effective` | Number of simulation cycles processed. | `512` |

Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:1-30](), [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:1-25]()

### Validation and Comparison Logic
The workbench implements paired-run logic to compare "heartbeat_off" and "heartbeat_on" conditions. It calculates deltas and entropy metrics to validate the impact of SAAQ rules.

```mermaid
sequenceDiagram
    participant B as bundle loader (load_saaq_bundle)
    participant N as SaaqNormalizer
    participant S as SR_Engine
    
    B->>N: Load manifest + telemetry
    N->>N: Detect delta columns
    N->>S: Provide Normalized DataFrames
    S->>S: Run Symbolic Regression
    S-->>B: Produce Hall of Fame (Pareto Front)
```
The sequence illustrates how data is prepared for the Symbolic Regression engine and the eventual output of mathematical expressions.
Sources: [README.md:218-228](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:16-30](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Historical Lineup Analysis

The system maintains a legacy comparison path for "Full Lineup" analysis. This is used for historical heartbeat-paired runs where the campaign is identified as `full_lineup`. It evaluates metrics such as:
*   **Mean Delta**: The average difference between "on" and "off" conditions.
*   **Routing Entropy**: Analysis of how SAAQ rules affect the distribution of expert activation.
*   **Final Delta**: The state of the signal at the conclusion of the run.

Sources: [README.md:200-205](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:22-35](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Conclusion

The Symbolic Regression Workbench in `Surrogate_Viz.jl` provides a structured pipeline for converting low-level spiking simulator telemetry into high-level mathematical insights. By combining normalized data ingestion with flexible compute backends and the `SymbolicRegression.jl` engine, it facilitates the discovery of complex relationships within SAAQ-quantized Mixture-of-Experts architectures.

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
