# Static HTML Dashboards

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/scripts/Project.toml)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)

</details>

Static HTML Dashboards in `Surrogate_Viz.jl` serve as the primary visualization layer for validating Mixture-of-Experts (MoE) target models and SAAQ (Spiking Adaptive Activity Quantization) telemetry. These dashboards aggregate data from normalized CSV tables—generated from raw simulator outputs—into compact, human-readable formats including tables, metrics summaries, and paired-run comparison plots.

The dashboard system is designed to consume telemetry emitted by the Rust-based `corinth-canal` simulator, specifically focusing on paired-run validation where "baseline" and "treatment" conditions (or different prompt profiles) are compared. The output is a portable set of assets including HTML files, Markdown summaries, and supporting CSV data, localized by date and model slug.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Dashboard Generation Pipeline

The generation of a dashboard follows a strict three-step sequential process: ingestion, normalization, and building.

```mermaid
flowchart TD
    A[Raw SAAQ Bundles] -->|validate_saaq_bundle.jl| B{Validation}
    B -->|Passed| C[ingest_saaq_bundles.jl]
    C -->|Normalized CSVs| D[Normalized Directory]
    D -->|build_saaq_dashboard.jl| E[Report Directory]
    
    subgraph Output Assets
    E --> F[dashboard.html]
    E --> G[summary.md]
    E --> H[metrics_table.csv]
    end
```
*This diagram illustrates the flow from raw telemetry fixtures to final static dashboard assets.* 
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Data Ingestion and Normalization
Dashboards are not built directly from raw JSON/CSV telemetry. Instead, the `scripts/ingest_saaq_bundles.jl` script crawls a directory tree to find `run_manifest.json` files and converts them into a normalized schema. This schema consists of three core tables that the dashboard builder requires:

| Table Name | Description | Key Fields |
|:---|:---|:---|
| `runs_table.csv` | Metadata for each run. | `run_id`, `model`, `status`, `SAAQ rule` |
| `metrics_table.csv` | Numerical performance data. | `run_id`, `metric_name`, `value`, `category` |
| `warnings_table.csv` | Logged issues during simulation. | `run_id`, `severity`, `message` |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Component Architecture

The dashboard environment relies on a specific set of Julia dependencies managed via `scripts/Project.toml` and the main `Project.toml`. 

### Backend Dependencies
The visualization logic uses `Plots.jl` for generating graphical artifacts and `DataFrames.jl` for manipulating the normalized tables. `JSON.jl` and `CSV.jl` handle the data serialization between the Rust simulator outputs and the Julia workbench.

```mermaid
classDiagram
    class DashboardBuilder {
        +String normalized_dir
        +String report_dir
        +build()
    }
    class Normalizer {
        +ingest(input_dir)
        +write_csvs(output_dir)
    }
    DashboardBuilder ..> Plots : uses
    DashboardBuilder ..> DataFrames : uses
    Normalizer ..> CSV : generates
    DashboardBuilder ..> CSV : consumes
```
*Relationships between the builder scripts and the core Julia libraries.*
Sources: [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml), [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/scripts/Project.toml)

### Asset Structure
When `scripts/build_saaq_dashboard.jl` is executed, it produces a timestamped directory structure:
1.  **dashboard.html**: A compact view containing formatted tables.
2.  **summary.md**: A Markdown version of the run overview.
3.  **Data Copies**: Local copies of the `runs`, `metrics`, and `warnings` CSVs to ensure the report is self-contained.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Validation and Paired-Run Analysis

A critical feature of the dashboards is the comparison of paired runs, typically analyzing the impact of SAAQ rules on latent telemetry and routing entropy.

### Metrics Comparison
Dashboards summarize metrics such as Mean Delta, Max Delta, and Routing Entropy. For legacy "full_lineup" runs, the system compares `heartbeat_off` vs `heartbeat_on` conditions. In modern workflows, this usually involves comparing different prompt profiles or SAAQ versions.

| Metric | Context | Calculation |
|:---|:---|:---|
| **Mean Delta** | Latent Telemetry | `mean(on_rows - off_rows)` |
| **Max Abs Delta** | Precision Loss | `max(abs(on - off))` |
| **Routing Entropy** | Model Stability | Measured per tick/row |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Visual Artifacts
Dashboards embed PNG plots generated for specific models (e.g., `olmoe_baseline`, `qwen3_moe_iq3_m`). These plots typically visualize the delta per tick or routing behavior changes between paired runs.

```mermaid
sequenceDiagram
    participant S as Script (build_saaq_dashboard)
    participant D as DataFrames
    participant P as Plots.jl
    participant O as Output HTML
    S->>D: Load runs_table.csv
    S->>D: Load metrics_table.csv
    S->>P: Generate paired-run PNGs
    P-->>S: Save image to report_dir
    S->>O: Inject tables & <img> tags
```
*Sequence of events during the generation of visual dashboard components.*
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Execution Commands

Generating a dashboard requires the `Surrogate_Viz` environment and the normalized data path.

```bash
# Example execution for SAAQ dashboards
julia --project=. scripts/build_saaq_dashboard.jl /tmp/saaq_normalized/ /tmp/reports/

# Comparison reports for legacy lineups
julia --project=. compare_full_lineup_saaq1_5.jl
```
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

Static HTML Dashboards provide a standardized interface for developers to verify that SAAQ rule implementations and Mixture-of-Experts model integrations remain within expected telemetry bounds. By decoupling the simulation (Rust) from the visualization (Julia), the system maintains a high-performance compute pipeline while leveraging Julia's rich plotting ecosystem for reporting.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
