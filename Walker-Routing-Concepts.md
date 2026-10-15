# Walker Routing Concepts

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Research notes/Physics_SNN.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/Physics_SNN.md)
- [Research notes/Graph_explaination.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/Graph_explaination.md)
- [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/notes.md)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
</details>

Walker Routing Concepts represent a physicalist approach to Mixture-of-Experts (MoE) routing within the `Surrogate_Viz.jl` project. The "Walker" (represented as the variable $Y$) serves as a pulse of electrical energy or a "spike" that traverses a network to identify optimal pathways based on the principle of least resistance. This conceptual framework is primarily used to analyze and visualize the behavior of Spiking Neural Network (SNN) simulators, specifically in the context of `corinth-canal` telemetry.

Sources: [Research notes/Graph_explaination.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/Graph_explaination.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Physical Modeling and SNN Simulation

The project treats the routing mechanism as a biological or physical system where energy flow is constrained rather than instantaneous. Walkers act as agents exploring a network of potentials. The goal is to discover an "Attractor" state where energy distribution allows for natural exploration of the network without causing routing collapse.

### Routing Dynamics
In this framework, routing behavior is categorized into two primary states based on the distribution of "voltage" energy:

*   **Routing Collapse:** Characterized by excessively high voltage energy concentrated on a single Walker ID (e.g., ID 620). This concentration creates a "blackhole" effect, preventing the network from utilizing diverse pathways.
*   **Attractor Discovery:** A stable state achieved through L2 normalization of voltage. This allows Walkers to explore the network naturally, settling into states of least resistance (e.g., Walker 2000) with secondary echoes in other nodes (e.g., Walkers 700 and 1450).

Sources: [Research notes/Physics_SNN.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/Physics_SNN.md), [Research notes/Graph_explaination.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/Graph_explaination.md)

### Energy Flow Visualization
The following diagram illustrates the transition from an unstable "Blackhole" state to a stable "Attractor" state:

```mermaid
flowchart TD
    subgraph Collapse [Routing Collapse]
        A[High Voltage] --> B[Walker ID 620]
        B --> C[Energy Blackhole]
    end

    subgraph Discovery [Attractor Discovery]
        D[L2 Normalization] --> E[Network Exploration]
        E --> F[Least Resistance Path]
        F --> G[Walker 2000]
        G -.-> H[Secondary Echo: Walker 700]
        G -.-> I[Secondary Echo: Walker 1450]
    end

    Collapse -.->|L2 Normalization Applied| Discovery
```
The diagram shows how L2 normalization prevents energy concentration and enables multi-node routing echoes.
Sources: [Research notes/Physics_SNN.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/Physics_SNN.md)

## Technical Implementation and Telemetry

Walker routing data is ingested through SAAQ (Spiking Adaptive Activity Quantization) bundles. These bundles contain telemetry emitted by a Rust-based simulator, which `Surrogate_Viz.jl` processes to build dashboards and discovery results.

### Core Metrics and Telemetry
Analysis of Walker routing relies on specific telemetry columns and metrics found in `latent_telemetry.csv` and `run_manifest.json`.

| Metric | Telemetry Source / Parameter | Description |
| :--- | :--- | :--- |
| **Routing Mode** | `routing_mode` | Set to `spiking_sim` for Walker-based simulations. |
| **SAAQ Delta** | `saaq_delta_q_v15_target` | The change in quantization state per tick. |
| **Entropy** | `routing_entropy` | Measures the distribution of routing choices across experts. |
| **Path Tracing** | `csv_re4_path_tracing_telemetry` | Source source for hardware-level routing paths. |

Sources: [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:28-35](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json#L28-L35), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Ingestion Pipeline
The software architected a pipeline to transform raw Walker telemetry into analytical tables.

```mermaid
sequenceDiagram
    participant Sim as Rust Simulator (corinth-canal)
    participant Bundle as SAAQ Bundle
    participant SViz as Surrogate_Viz.jl
    participant Tables as Normalized CSVs

    Sim->>Bundle: Emit tick_telemetry.txt
    Sim->>Bundle: Emit latent_telemetry.csv
    Bundle->>SViz: ingest_saaq_bundles.jl
    SViz->>Tables: runs_table.csv
    SViz->>Tables: metrics_table.csv
    Note over SViz, Tables: Extracts Mean/Max Delta & Entropy
```
The diagram outlines the data flow from the simulator through the ingestion scripts to normalized analysis tables.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## L2 Normalization and System Adaptation

Research notes indicate that L2 normalization is a critical component for hardware adaptation. Without it, the system risks entering a "lazy resting state" where the graph remains identical regardless of the input prompt. Testing has shown that changes in prompt embeddings (e.g., math logic vs. Rust syntax) result in distinct routing graphs when L2 normalization is active, confirming that the system is responding to the specific "resistance" of the input data.

Sources: [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/notes.md)

### Comparison of Routing Behaviors
| Feature | Legacy Condition (Off) | SAAQ 1.5 Active (On) |
| :--- | :--- | :--- |
| **Mean Delta** | Typically 0.0 in baseline | Non-zero values indicate active routing shifts |
| **Entropy** | High/Constant (e.g., 0.999) | Varies based on prompt complexity |
| **Hardware State** | Unforced/Lazy | Adopted via L2 Normalization |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/notes.md)

## Conclusion
Walker Routing Concepts provide the theoretical basis for observing how energy "spikes" navigate the MoE architecture. By applying L2 normalization to voltage potentials, the project prevents routing collapse and enables a discovery process that accurately reflects the underlying hardware telemetry and input prompt characteristics.

Sources: [Research notes/Physics_SNN.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/Physics_SNN.md), [Research notes/notes.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Research%20notes/notes.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
