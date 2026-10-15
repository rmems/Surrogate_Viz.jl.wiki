# Corinth-Canal Separation

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)
- [src/Surrogate_Viz.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl) (Derived from [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md) project structure)
- [import_corinth_runs.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/import_corinth_runs.jl)
</details>

Corinth-Canal Separation refers to the strict architectural boundary between the `corinth-canal` repository (the data producer) and `Surrogate_Viz.jl` (the data consumer). `corinth-canal` manages the Rust-based SNN simulator, SAAQ rules, and telemetry emission, while `Surrogate_Viz.jl` serves as a Julia-based workbench for symbolic regression and visualization of that telemetry.

The relationship is defined by a one-way data flow where simulator outputs land in specific `data/` directories in the visualization repo. The separation ensures that simulator code and raw emission logic are not modified or committed from the visualization side, maintaining a clean interface between the simulation engine and the analytical tools.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Architectural Ownership

The project maintains a clear division of responsibilities to avoid coupling between the simulation logic and the analytical dashboarding.

### Ownership Matrix

| Concern | Owner Repository |
| :--- | :--- |
| SNN simulator, SAAQ rules, CSV emission | `corinth-canal` |
| Simulator unit/integration tests | `corinth-canal` |
| Dual-SAAQ + telemetry schema | `corinth-canal` |
| SymbolicRegression.jl driver scripts | `Surrogate_Viz.jl` |
| Plots / dashboards / exploratory notes | `Surrogate_Viz.jl` |
| `pareto_front.csv` + PNG artifacts | `Surrogate_Viz.jl/outputs/` |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Data Flow Model

The data flow is strictly unidirectional. `Surrogate_Viz.jl` imports selected runs but never feeds data back into the simulator.

```mermaid
flowchart TD
    subgraph Corinth_Canal_Repo[Corinth-Canal Repository]
        RS[Rust Simulator] --> SAAQ[SAAQ Rules]
        SAAQ --> TEL[Telemetry Emission]
        TEL --> ART[Artifacts Directory]
    end

    subgraph SViz_Repo[Surrogate_Viz.jl Repository]
        IMP[import_corinth_runs.jl]
        DATA[(data/corinth_runs/)]
        SR[SymbolicRegression.jl]
        PLOT[Plotting/Dashboards]
        
        DATA --> SR
        DATA --> PLOT
    end

    ART -- "Import (Symlink/Copy)" --> IMP
    IMP --> DATA
```

The diagram illustrates the flow from Rust-based telemetry emission to the Julia-based analysis environment.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Data Ingestion and Normalization

`Surrogate_Viz.jl` consumes telemetry via specific ingestion scripts that handle the transition from raw simulator outputs to normalized DataFrames.

### SAAQ Bundle Components
A standard run bundle imported from `corinth-canal` contains specific metadata and telemetry files:
*   `run_manifest.json`: Contains run identity, model information, SAAQ rules, and router policies.
*   `summary.json`: Contains metrics such as ticks completed, latent rows, and timing.
*   `latent_telemetry.csv`: The primary data source for analysis (e.g., `saaq_delta_q_v15_target` and `routing_entropy`).

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

### Normalization Process
The normalization logic (located in `src/normalizers/`) converts these bundles into three primary CSV tables for the dashboard:
1.  **runs_table.csv**: Identity and status per run.
2.  **metrics_table.csv**: Numerical values and categories.
3.  **warnings_table.csv**: Error and severity tracking.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Import Mechanics

The bridge between the two repositories is managed by `import_corinth_runs.jl`. This script orchestrates the movement of files from the `corinth-canal` artifacts tree to the local `data/corinth_runs/` directory.

*   **Preference for Symlinks**: The import process prefers creating symlinks for `latent_telemetry.csv`, `tick_telemetry.txt`, and `summary.json` to save space and maintain a reference to the source.
*   **Fallback to Copies**: If symlinks are unavailable, the script performs a full copy.
*   **Deterministic Paths**: Runs are organized by `<model>/<telemetry_source>/<condition>/<run_id>/`.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Integration Status and Fixtures

As of the current build, the integration is in a transitional phase:
*   **Synthetic Fixtures**: Real integration is pending; currently, SAAQ bundles are sourced from synthetic fixtures under `test/fixtures/bundles/`.
*   **Slug Management**: Active model experimentation targets specific slugs (e.g., `olmoe_1b_7b_f16`, `deepseek_coder_v2_lite_q6_k_l`) listed in `selected_runs.toml`.
*   **Environment Configuration**: The active model for analytical scripts is selected via the `MODEL` environment variable.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Conclusion

The separation between `corinth-canal` and `Surrogate_Viz.jl` provides a modular architecture where the high-performance Rust simulator remains decoupled from the exploratory Julia visualization environment. This allows for independent scaling of simulation complexity and analytical depth while maintaining a stable data interface via normalized telemetry bundles.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
