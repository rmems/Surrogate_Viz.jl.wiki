<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-latent-space-plotting mirrored_by=Grok Build: Grok 4.5 (high) -->

# Latent Space Plotting

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/scripts/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
</details>

# Latent Space Plotting

Latent Space Plotting within the `Surrogate_Viz.jl` project serves as a visualization workbench for exploring and validating telemetry emitted by the `corinth-canal` simulator. It specifically focuses on 508-neuron latent telemetry and SAAQ (Stochastic Activation-Aggregation Quantization) delta signals generated during model runs.

The system consumes CSV-formatted latent telemetry and produces visual artifacts, such as paired-run validation dashboards and exploration plots. These plots allow researchers to compare different model behaviors (e.g., Mixture-of-Experts) and analyze the impact of control signals like the "heartbeat" on latent state dynamics.

Sources: [README.md:1-8](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:130-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Architecture and Data Flow

The plotting system acts as a consumer in a one-way data flow pipeline. It ingests artifacts produced by the `corinth-canal` SNN simulator and transforms them into visual insights using Julia's plotting ecosystem.

### Data Ingestion Pipeline

The plotting logic depends on normalized data structures derived from raw simulator outputs. Data is imported from external sources into local deterministic paths before being processed by plotting scripts.

```mermaid
flowchart TD
    A[corinth-canal Artifacts] -->|import_corinth_runs.jl| B[Local Data Store]
    B --> C{Plotting Scripts}
    C --> D[plot_latent_space.jl]
    C --> E[plot_saaq1_5_validation.jl]
    D --> F[Latent Exploration Plots]
    E --> G[Validation Dashboards]
    F & G --> H[outputs/ Model Slug /]
```

The flow ensures that raw telemetry is preserved while allowing the `Surrogate_Viz.jl` workbench to iterate on visualization techniques without altering the source data.

Sources: [README.md:120-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:183-195](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Key Components and Tools

The plotting system utilizes several core Julia packages and internal scripts to handle high-dimensional latent data.

### Core Dependencies

The environment is configured via `Project.toml` to support data manipulation and visualization:

| Dependency | Purpose |
|---|---|
| `Plots` | Primary visualization engine for generating PNG and HTML artifacts. |
| `DataFrames` | Used for structured manipulation of latent telemetry CSVs. |
| `CSV` | Handles ingestion of `latent_telemetry.csv` files. |
| `SymbolicRegression` | Analyzes latent discovery patterns for plotting discoveries. |

Sources: [Project.toml:5-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [scripts/Project.toml:3-6](https://github.com/rmems/Surrogate_Viz.jl/blob/main/scripts/Project.toml)

### Primary Plotting Scripts

| Script | Functionality |
|---|---|
| `plot_latent_space.jl` | Explores the 508-neuron latent telemetry space. |
| `plot_saaq1_5_validation.jl` | Generates paired-run validation dashboards. |
| `compare_full_lineup_saaq1_5.jl` | Produces cross-model comparison plots for a full lineup. |

Sources: [README.md:120-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:173-178](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Latent Telemetry Analysis

Plotting logic frequently focuses on specific columns within the `latent_telemetry.csv` files, which capture the internal state of the models during inference.

### Metric Visualization

Plots typically visualize the relationship between time (ticks/ms) and various model metrics:

*   **SAAQ Delta:** Represented by columns like `saaq_delta_q_v15_target`. It measures the quantization delta across ticks.
*   **Routing Entropy:** Represented by the `routing_entropy` column, showing the distribution of expert activation in MoE models.
*   **Heartbeat Comparisons:** Visualizes the difference between `heartbeat_on` and `heartbeat_off` conditions to identify behavioral shifts.

```mermaid
sequenceDiagram
    participant S as Script
    participant D as DataFrame
    participant P as Plots.jl
    S->>D: Load latent_telemetry.csv
    S->>D: Filter by run_id/condition
    D-->>S: Normalized Data
    S->>P: plot(time, delta_column)
    S->>P: plot!(time, entropy_column)
    P-->>S: PNG/HTML Object
    S->>S: Save to outputs/<slug>/dashboards/
```

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md:12-25](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md:130-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Validation Dashboards

A major output of the latent space plotting system is the static HTML dashboard. These dashboards combine tabular summaries with time-series plots.

### Dashboard Structure
Dashboards generated via `scripts/build_saaq_dashboard.jl` follow a standardized format:
1.  **Run Overview:** A table identifying the model slug, SAAQ rule, and telemetry source.
2.  **Metric Trends:** Plots showing Mean Delta, Max Delta, and Routing Entropy over time.
3.  **Comparison View:** For paired runs, it visualizes the delta between treatment and baseline (e.g., `on - off`).

Sources: [README.md:104-115](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md:1-10](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Conclusion

Latent Space Plotting in `Surrogate_Viz.jl` provides the essential visual feedback loop for SNN and MoE model research. By transforming high-dimensional telemetry from `corinth-canal` into structured dashboards and exploration plots, it enables the verification of SAAQ rules and the discovery of latent patterns through `SymbolicRegression.jl` integration.

Sources: [README.md:1-8](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:130-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
