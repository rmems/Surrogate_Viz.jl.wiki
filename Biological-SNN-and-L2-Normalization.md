<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-biological-snn-model mirrored_by=Grok Build: Grok 4.5 (high) -->

# Biological SNN & L2 Normalization

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Research%20notes/notes.md)
- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
</details>

# Biological SNN & L2 Normalization

The Biological Spiking Neural Network (SNN) integration within `Surrogate_Viz.jl` focuses on simulating neural routing behaviors applied to Mixture-of-Experts (MoE) models. A critical component of this architecture is the application of L2 Normalization, which prevents the hardware from entering a "lazy resting state" by forcing adaptation to varying input stimuli, such as specific programming syntax or natural language prompts.

This system consumes telemetry emitted by a Rust-based simulator (`corinth-canal`) to perform symbolic regression and paired-run validation. The L2 Normalization mechanism ensures that the SNN routing behaves dynamically rather than settling into a static output regardless of the input vector.

Sources: [README.md:1-5](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Research notes/notes.md:1-5]()

## SNN Architecture and Routing Logic

The SNN operates in a `spiking_sim` routing mode where it processes prompt embeddings to determine expert activation in MoE lineups. The telemetry captures the interaction between the SNN simulator and the underlying hardware, tracking metrics like routing entropy and delta targets.

### Expert Routing Workflow
The system uses specific SAAQ (Surrogate-Assisted Activation Quantization) rules, primarily `SaaqV1_5SqrtRate`, to govern how signals propagate through the network. The routing decisions are derived from routing tensors, typically targeting weights in the Feed-Forward Network (FFN) gate inputs.

```mermaid
flowchart TD
    Input[Prompt Text/Embedding] --> SNN[Spiking SNN Simulator]
    SNN --> L2Norm{L2 Normalization}
    L2Norm --> Adaptation[Hardware Adaptation]
    Adaptation --> Expert[Expert Selection/Routing]
    Expert --> Telemetry[Telemetry CSV Generation]
    Telemetry --> Viz[Surrogate_Viz Analysis]
```
The diagram shows the flow from input prompt to the analysis of normalized telemetry.
Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:20-30](), [Research notes/notes.md:1-6]()

### Key Manifest Configuration
Each SNN run is defined by a `run_manifest.json` which specifies the routing parameters and model context.

| Field | Description |
|---|---|
| `routing_mode` | Mode of operation, typically `spiking_sim` for biological SNN experiments. |
| `saaq_rule` | The activation rule applied, e.g., `SaaqV1_5SqrtRate`. |
| `routing_tensor_name` | The specific layer weight used for routing, e.g., `blk.0.ffn_gate_inp.weight`. |
| `synapse_source` | The source of synaptic weights (real or dequantized). |

Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:7-27](), [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:7-27]()

## L2 Normalization and Adaptation

L2 Normalization acts as a constraint that forces the SNN to distinguish between different input vectors. In experimental observations, changing the input prompt from general math/logic to specific Rust syntax (`fn main ()`) resulted in distinct graph outputs, confirming that L2 Normalization prevents the system from defaulting to a uniform resting state.

### Impact on Hardware Telemetry
Without effective normalization, the hardware might fail to adopt the specific "language of SNN," leading to redundant results across different tests. The project utilizes `Surrogate_Viz.jl` to detect these differences via delta columns and routing entropy in `latent_telemetry.csv`.

```mermaid
sequenceDiagram
    participant RustSim as Rust Simulator (corinth-canal)
    participant SNN as SNN Logic
    participant L2 as L2 Normalization Layer
    participant Hardware as Hardware/Telemetry
    
    RustSim->>SNN: Feed Prompt Embedding
    SNN->>L2: Generate Raw Spikes
    L2->>L2: Apply L2 Vector Constraint
    L2->>Hardware: Force Adaptive Signal
    Hardware-->>RustSim: Emit latent_telemetry.csv
```
The sequence shows how L2 Normalization forces the hardware to emit unique telemetry signals based on the SNN logic.
Sources: [Research notes/notes.md:1-5](), [outputs/full_lineup/full_lineup_saaq15_comparison.md:15-25](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Telemetry and Validation Metrics

The performance of the SNN and the effectiveness of L2 Normalization are validated through paired-run comparisons. These comparisons evaluate models with and without "heartbeat" control signals or different prompt profiles.

### Primary Metrics
*   **Mean Delta:** The average difference in activation (on vs off or baseline vs treatment).
*   **Routing Entropy:** A measure of the diversity of expert routing; values near 1.0 indicate high distribution across experts.
*   **Latent Rows:** The number of telemetry ticks captured, often standardized to 2000 rows for comparison.

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md:10-40](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md:105-115](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Cross-Model Comparison (Legacy Lineup)
Legacy tests for the `full_lineup` campaign show the impact of these rules across various MoE families.

| Model | Architecture | Delta Target | Observed Entropy |
| --- | --- | --- | --- |
| `olmoe_baseline` | OLMoE | `saaq_delta_q_v15_target` | 0.999985 |
| `qwen3_moe_i1_iq3_m` | Qwen3Moe | `saaq_delta_q_v15_target` | 1.0 |
| `llama_3_2_dark` | LlamaMoe | `saaq_delta_q_v15_target` | 1.0 |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md:70-90](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md:40-50](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Implementation Details

The `Surrogate_Viz` package provides the necessary abstractions to process these biological SNN outputs.

### Dependencies for Normalization
The `Project.toml` identifies key packages used for processing the SNN data:
*   `CSV.jl` & `DataFrames.jl`: Ingesting and structuring telemetry.
*   `SymbolicRegression.jl`: Discovering symbolic representations of the SNN routing logic.
*   `CUDA.jl` (Optional): Accelerating F16/F32 kernel searches for telemetry analysis.

Sources: [Project.toml:5-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [README.md:80-90](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Research notes/notes.md:1-3]()

### Telemetry Processing Logic
The ingestion scripts walk directory trees to find `run_manifest.json` and `latent_telemetry.csv`, then apply normalization logic to produce the `runs_table.csv` and `metrics_table.csv` used in dashboards.

Sources: [README.md:120-135](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Conclusion
The Biological SNN and L2 Normalization module represents a critical bridge between high-level MoE model routing and low-level hardware telemetry. By enforcing L2 constraints, the system ensures that the SNN remains responsive to specific input prompts, allowing `Surrogate_Viz.jl` to accurately map and visualize the underlying symbolic relationships of the neural simulation.

Sources: [Research notes/notes.md:1-5](), [README.md:180-190](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
