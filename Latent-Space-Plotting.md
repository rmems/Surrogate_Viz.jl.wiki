<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-latent-space-plotting mirrored_by=Grok Build: Grok 4.5 (high) -->

# Latent Space Plotting

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/scripts/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
</details>

# Latent Space Plotting

Latent Space Plotting within the `Surrogate_Viz.jl` project serves as a visualization workbench for exploring and validating telemetry emitted by the `corinth-canal` simulator. It focuses on population-level latent telemetry and SAAQ delta signals generated during model runs.

Sources: [README.md:1-8](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:130-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Architecture and Data Flow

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
Sources: [README.md:120-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:183-195](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Key Components and Tools

| Dependency | Purpose |
|---|---|
| `Plots` | Primary visualization engine |
| `DataFrames` | Structured manipulation of latent telemetry CSVs |
| `CSV` | Ingestion of `latent_telemetry.csv` |
| `SymbolicRegression` | Latent discovery patterns |

### Primary Plotting Scripts

| Script | Functionality |
|---|---|
| `plot_latent_space.jl` | Explores the population-level latent telemetry space |
| `plot_saaq1_5_validation.jl` | Paired-run validation dashboards |
| `compare_full_lineup_saaq1_5.jl` | Cross-model comparison plots |

Sources: [README.md:120-134](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:5-15](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Metric Visualization

*   **SAAQ Delta:** columns like `saaq_delta_q_v15_target`
*   **Routing Entropy:** `routing_entropy` column
*   **Heartbeat Comparisons:** `heartbeat_on` vs `heartbeat_off`

## Validation Dashboards

Dashboards via `scripts/build_saaq_dashboard.jl` typically include:
1. Run overview table
2. Metric trends over time
3. Paired treatment vs baseline comparison

Sources: [README.md:104-115](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
