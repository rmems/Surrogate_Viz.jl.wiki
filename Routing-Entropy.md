# Routing Entropy

<details>
<summary>Relevant source files</summary>

- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [src/Surrogate_Viz.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl)
- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [test/runtests.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl)
- [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/notes.md)
</details>

Routing entropy is a critical telemetry metric within the Surrogate_Viz.jl project used to quantify the distribution and predictability of expert selection in Mixture-of-Experts (MoE) models. It is specifically tracked as part of the `latent_telemetry.csv` stream emitted during simulations of SAAQ (Spiking Adaptive Activity Quantization) rules.

The metric serves as a diagnostic tool to evaluate how hardware-level constraints, such as L2 Normalization, impact the "resting state" of a model's routing logic. High entropy suggests a diverse utilization of experts, while low entropy or static entropy across different prompts might indicate a failure in the hardware's adaptation to specific input signals.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/notes.md)

## Telemetry Integration

Routing entropy is ingested as a specific column within the telemetry dataframes. The system automatically detects this column using the `maybe_entropy_column` utility, which looks for the identifier `routing_entropy`.

### Data Flow for Entropy Analysis
The following diagram illustrates how routing entropy is extracted from raw telemetry and utilized in paired-run summaries.

```mermaid
graph TD
    A[corinth-canal Simulator] -->|Emits| B[latent_telemetry.csv]
    B --> C{maybe_entropy_column}
    C -->|Identified| D[routing_entropy Column]
    D --> E[summarise_run]
    E --> F[pairwise_summary]
    F --> G[Comparison Dashboards]
```
The telemetry ingestion process identifies the routing entropy column to calculate mean and final states across different experimental conditions.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Metrics and Comparison

In the context of MoE "Lineup" comparisons (e.g., SAAQ 1.5 Heartbeat Comparison), routing entropy is used to compare `heartbeat_off` (baseline) and `heartbeat_on` (treatment) runs. The system tracks several specific statistical measurements for entropy.

| Metric | Description |
| :--- | :--- |
| **Mean Entropy** | The average entropy value calculated across all recorded telemetry rows/ticks. |
| **Final Entropy** | The entropy value recorded at the final tick of the simulation. |
| **Mean entropy (on - off)** | The delta between the mean entropy of the treatment and baseline runs. |
| **Final entropy (on - off)** | The delta between the final entropy states of the treatment and baseline runs. |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Observed Behaviors across Models
Telemetric analysis across various MoE architectures shows distinct entropy signatures:

*   **Olmoe:** Exhibits slight variations (e.g., a final entropy delta of -1.0e-6) between heartbeat conditions.
*   **Qwen3Moe / Gemma4 / DeepSeek2:** Frequently show stable entropy values (often 1.0) indicating full distribution across experts under standard prompt profiles.

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Technical Implementation

Routing entropy analysis is implemented through shared utilities within the `Surrogate_Viz` module.

### Core Functions
*   **`maybe_entropy_column(cols)`**: Scans available telemetry columns to locate entropy data.
*   **`summarise_run`**: Aggregates telemetry, specifically capturing entropy statistics.
*   **`pairwise_summary`**: Computes the deltas in entropy between paired runs to detect behavioral shifts induced by SAAQ rules.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [test/runtests.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl)

### Hardware Adaptation Research
Research notes indicate that routing entropy (and its failure to change) is a key indicator of hardware "resting states." If entropy remains identical despite varying inputs (such as switching from math logic to Rust syntax prompts), it suggests that normalization layers may be creating a "lazy" state where the hardware fails to adapt to the signal.

```mermaid
sequenceDiagram
    participant P as Prompt Input
    participant S as SNN Simulator
    participant L2 as L2 Normalization
    participant E as Routing Entropy
    P->>S: Input Vector
    S->>L2: Hardware Constraints
    L2-->>S: Normalized Weights
    S->>E: Calculate Expert Distribution
    Note right of E: If Entropy is static across prompts, adaptation failed.
```
This diagram demonstrates the relationship between input signals, hardware normalization, and the resulting entropy metric used to validate adaptation.
Sources: [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/notes.md)

## Summary
Routing entropy provides a quantitative measure of expert selection health in MoE models. By tracking the `routing_entropy` column in `latent_telemetry.csv`, `Surrogate_Viz.jl` allows architects to verify that SAAQ rules and hardware normalization are effectively driving model adaptation rather than forcing the system into a static, non-responsive state.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
