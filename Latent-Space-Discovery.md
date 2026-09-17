<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-latent-space-discovery mirrored_by=Grok Build: Grok 4.5 (high) -->

# Latent Space Discovery

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [dev/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)

</details>

# Latent Space Discovery

Latent Space Discovery in `Surrogate_Viz.jl` refers to the systematic exploration and symbolic modeling of high-dimensional internal activations within Mixture-of-Experts (MoE) models. The process utilizes telemetry data—specifically latent row data and routing entropy—emitted by the `corinth-canal` Rust simulator to discover symbolic relationships through `SymbolicRegression.jl`.

The primary goal of this module is to analyze how specific control signals, such as SAAQ (Spiking Adaptive Activity Quantization) rules, influence the latent representation and routing behavior across various model families like OLMoE, Qwen, and DeepSeek.

Sources: [README.md:1-12](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:112-118](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:1-10](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Architecture and Data Flow

The discovery pipeline follows a one-way data flow where synthetic or real telemetry is ingested, normalized, and then processed via Symbolic Regression or visualization scripts.

```mermaid
flowchart TD
    A[corinth-canal Simulator] -->|Telemetry CSV/TXT| B(data/corinth_runs/)
    B --> C{Ingestion Scripts}
    C -->|Normalizes| D[Normalized CSV Tables]
    D --> E[SAAQ_latent_discovery.jl]
    D --> F[plot_latent_space.jl]
    E -->|Symbolic Search| G[Hall-of-Fame Results]
    F -->|Visualization| H[Latent Space Plots]
    G --> I[outputs/sr_results/]
```
The diagram shows the transition from raw simulator output to symbolic discovery and visualization. 
Sources: [README.md:112-118](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:143-154](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Telemetry Components
Latent Space Discovery relies on two primary telemetry streams imported from the simulator:

| Component | File Source | Description |
|---|---|---|
| **Latent Telemetry** | `latent_telemetry.csv` | Contains population-level SAAQ telemetry (`avg_pop_firing_rate_hz`, `membrane_dv_dt`, `routing_entropy`, SAAQ delta columns). |
| **Tick Telemetry** | `tick_telemetry.txt` | Provides fine-grained timing and event data per execution tick. |
| **Run Summary** | `summary.json` | Includes metadata on ticks completed, latent rows, and determinism. |

Sources: [README.md:166-175](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:12-20](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Symbolic Regression over Latent Space

The project utilizes `SymbolicRegression.jl` to find mathematical expressions that describe the behavior of the latent space under different SAAQ conditions.

*   **Script:** `SAAQ_latent_discovery.jl` performs SR over population-level latent telemetry.
*   **Target Variables:** A key target is the `saaq_delta_q_v15_target`, which represents the quantization delta influenced by SAAQ rules.
*   **Features:** The population-level columns `avg_pop_firing_rate_hz`, `membrane_dv_dt`, `routing_entropy`, `saaq_delta_q_prev`.

Sources: [README.md:113](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:19-20](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md), [Project.toml:13](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

### `SAAQ_discovery.jl` refactor (#60)

The hardware-telemetry discovery prototype now has a `main()` guarded by a
`PROGRAM_FILE` check — loading the file (e.g. from the test suite) no longer
activates a project or runs the pipeline as a side effect. It uses the modern
`SymbolicRegression.jl` API, and its header is explicit about what the script
does *not* prove: the SNN firing-rate feature is a stand-in derived from GPU
temperature, and the target is a normalized power sum, not an observed
compression level. Read that header before trusting any output.

### Backend Abstraction
Discovery tasks can be accelerated depending on available hardware, managed through a `ComputeBackend` abstraction.

```mermaid
classDiagram
    class ComputeBackend {
        <<interface>>
        +summarise_run()
        +pairwise_summary()
    }
    class CPUBackend {
        +Pure Julia implementation
    }
    class CUDABackend {
        +CUDA.jl acceleration
        +CPU Fallback
    }
    ComputeBackend <|-- CPUBackend
    ComputeBackend <|-- CUDABackend
```
The discovery engine supports both standard CPU execution and optional GPU acceleration via CUDA. 
Sources: [README.md:122-132](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [dev/Project.toml:7-9](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Project.toml)

## Comparative Analysis and Validation

Latent Space Discovery involves comparing "baseline" vs "treatment" runs (traditionally `heartbeat_off` vs `heartbeat_on`) to observe shifts in the latent manifold.

### Key Metrics for Discovery
When exploring latent spaces, the following metrics are tracked across the "Full Lineup" of models:

*   **Mean/Max Delta:** The difference in quantization targets between paired runs.
*   **Routing Entropy:** A measure of expert distribution in the MoE architecture.
*   **Paired Rows:** The count of synchronized telemetry steps between two runs.

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md:22-35](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md:135-141](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Active Model Lineup
The discovery process is currently targeted at the following MoE families:
1.  **Olmoe:** `olmoe_1b_7b_f16`
2.  **Qwen3Moe:** `qwen3_moe_iq3_m`
3.  **Gemma4:** `gemma4_26b_a4b_iq4_nl`
4.  **DeepSeek2:** `deepseek_coder_v2_lite_q6_k_l`
5.  **LlamaMoe:** `llama_3_2_dark_champion_q5_k_m`

Sources: [README.md:37-47](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:83-90](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Summary
Latent Space Discovery in this workbench provides the tooling to translate high-dimensional MoE activation telemetry into interpretable symbolic models. By integrating `SymbolicRegression.jl` with normalized telemetry from the `corinth-canal` simulator, the system enables researchers to validate the impact of SAAQ rules on model routing and activation precision.

Sources: [README.md:4-8](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:156-160](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
