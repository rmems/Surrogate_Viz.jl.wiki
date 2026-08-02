<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-saaq15-validation-dashboard mirrored_by=Grok Build: Grok 4.5 (high) -->

# SAAQ 1.5 Validation Dashboard

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/summary.json)
</details>

# SAAQ 1.5 Validation Dashboard

The SAAQ 1.5 Validation Dashboard is a visualization and reporting module within the `Surrogate_Viz.jl` workbench. Its primary purpose is to validate Symbolic Regression (SR) discoveries and paired-run telemetry emitted by the `corinth-canal` Rust simulator. It consumes dual-SAAQ CSVs and tick telemetry to produce paired-run validation reports, particularly focusing on the `SaaqV1_5SqrtRate` rule and its impact on model behavior.

Sources: [README.md:1-6](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:144-149](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Pipeline Architecture and Data Flow

The dashboard generation follows a strict one-way data flow where simulator outputs from `corinth-canal` are ingested, normalized into tabular formats, and then rendered into static HTML or Markdown reports. The system supports both CPU and GPU-accelerated backends for computing deltas and metrics across runs.

### Telemetry Ingestion Flow

The following diagram illustrates how raw run artifacts are processed into the final dashboard:

```mermaid
flowchart TD
    A[corinth-canal Artifacts] --> B[ingest_saaq_bundles.jl]
    B --> C[(Normalized CSV Tables)]
    C --> D[build_saaq_dashboard.jl]
    D --> E[Static HTML Dashboard]
    D --> F[Summary Markdown]
    
    subgraph "Artifact Components"
        A1[run_manifest.json] -.-> A
        A2[summary.json] -.-> A
        A3[latent_telemetry.csv] -.-> A
        A4[tick_telemetry.txt] -.-> A
    end

    subgraph "Normalized Tables"
        C1[runs_table.csv] -.-> C
        C2[metrics_table.csv] -.-> C
        C3[warnings_table.csv] -.-> C
    end
```
Sources: [README.md:105-132](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:179-188](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Core Components and Artifacts

### Bundle Structure
Each SAAQ validation bundle represents a single execution of the simulator and must contain specific files to be considered valid for dashboard inclusion.

| File | Requirement | Purpose |
| :--- | :--- | :--- |
| `run_manifest.json` | Mandatory | Identity, model metadata, SAAQ rules, and telemetry source. |
| `summary.json` | Mandatory | High-level metrics: ticks, timing, and determinism. |
| `latent_telemetry.csv` | Optional/Paired | 508-neuron latent telemetry or RE4 path tracing data. |
| `tick_telemetry.txt` | Optional | Raw tick-by-tick logs from the simulator. |

Sources: [README.md:105-112](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:35-40]()

### Key Metrics Tracked
The dashboard calculates several delta metrics between "baseline" (heartbeat off) and "treatment" (heartbeat on) runs to validate the `SaaqV1_5SqrtRate` rule implementation.

*   **Mean/Max Delta:** The difference in SAAQ target values between paired runs.
*   **Routing Entropy:** Measures the distribution of routing probabilities, often using the `routing_entropy` column.
*   **Ticks Completed:** Ensures both runs in a pair processed the same amount of telemetry.
*   **Repeat Determinism:** A status check (e.g., "matched") confirming the simulator produced consistent results across repeats.

Sources: [outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md:10-25](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md), [test/fixtures/bundles/successful_synthetic/summary.json:15-22]()

## Multi-Model Comparison (Full Lineup)

The dashboard provides a "Full Lineup" view to compare the effects of SAAQ 1.5 across different Mixture-of-Experts (MoE) models. This comparison is used to track how different architectures (e.g., Olmoe, Qwen3Moe, Gemma4) respond to heartbeat controls.

```mermaid
sequenceDiagram
    participant S as Script: compare_full_lineup.jl
    participant D as Data: corinth_runs/
    participant O as Output: dashboards/
    
    S->>D: Load baseline/treatment pairs for all Slugs
    D-->>S: Return latent_telemetry.csv (off vs on)
    S->>S: Compute Delta (on - off)
    S->>S: Generate PNG Comparison Plots
    S->>O: Write full_lineup_saaq15_comparison.md
```
Sources: [README.md:155-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:1-10](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

### Supported Model Slugs
The dashboard currently tracks several active MoE models:
1. `olmoe_1b_7b_f16`
2. `qwen3_moe_iq3_m`
3. `gemma4_26b_a4b_iq4_nl`
4. `deepseek_coder_v2_lite_q6_k_l`
5. `llama_3_2_dark_champion_q5_k_m`

Sources: [README.md:37-52](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Configuration and Execution

Validation and dashboard building are handled through specific Julia scripts. The `MODEL` environment variable is used to target specific model outputs during dashboard generation.

```bash
# Example: Generate SAAQ 1.5 validation for Qwen3
MODEL="qwen3_moe_iq3_m" julia plot_saaq1_5_validation.jl

# Example: Ingest bundles and build report
julia --project=. scripts/ingest_saaq_bundles.jl test/fixtures/bundles/ /tmp/saaq_normalized/
julia --project=. scripts/build_saaq_dashboard.jl /tmp/saaq_normalized/ /tmp/reports/
```
Sources: [README.md:21-23](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:54-55](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:120-132](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Summary
The SAAQ 1.5 Validation Dashboard serves as the primary verification layer for `Surrogate_Viz.jl`, ensuring that telemetry emitted by the Rust simulator aligns with symbolic regression discoveries. By providing automated ingestion and paired-run delta analysis, it allows developers to quantify the impact of heartbeat signals on routing entropy and SAAQ target rates across various MoE architectures.

Sources: [README.md:4-6](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:179-188](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:150-157](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
