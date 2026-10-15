# SAAQ Quality Discovery

<details>
<summary>Relevant source files</summary>

- [SAAQ_quality_discovery.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_quality_discovery.jl)
- [SAAQ_latent_discovery.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_latent_discovery.jl)
- [test/smoke_scripts_test.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/smoke_scripts_test.jl)
</details>

`SAAQ_quality_discovery.jl` (added in #64) runs `SymbolicRegression.jl` against a **measured quantization-quality target**. It sits beside `SAAQ_latent_discovery.jl` and exists to avoid that script's circular fit.

## Why it exists

`SAAQ_latent_discovery.jl` fits `TARGET_COL = :saaq_delta_q_target`, which is the column the hand-written SAAQ formula produced. A search over it can only find that formula again, so it cannot show whether SAAQ predicts quality. The script header cites grok-ozempic bead `goz-otdnlk` for this.

This script reads the τ-sweep quality CSV written by grok-ozempic `scripts/grok1_tau_quality_sweep.py`, or any CSV with a real quality column. By default it fits `reconstruction_cosine`, which is `cos(w, α·t)` at the optimal scale, against signals that are available at quantization time.

The header says that any formula it finds is **candidate SAAQ 2.0 evidence only**. Results must not replace the `SaaqV1_5SqrtRate` coefficients in corinth-canal `src/latent.rs`. The same note is written into every `sr_manifest.json`.

Sources: [SAAQ_quality_discovery.jl#L1-L31](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_quality_discovery.jl#L1-L31)

## Configuration (environment variables)

| Variable | Default | Meaning |
|---|---|---|
| `QUALITY_CSV` | **required** | Path to the quality CSV; the script errors if it is unset or missing |
| `TARGET_COL` | `reconstruction_cosine` | Column to predict |
| `FEATURE_COLS` | `gif_threshold,rms,kurtosis,mean_abs,std` | Comma-separated feature columns |
| `SR_ITERATIONS` | `30` | `0` is a dry run (validate and write the manifest only); negative values are an error |
| `OUT_DIR` | `outputs/quality_discovery/<csv-stem>/` | The CSV stem must match `^[A-Za-z0-9._-]+$` and must not be only dots; otherwise the script errors instead of rewriting the name |

`sparsity` is left out of the defaults on purpose, because it is a τ outcome and fitting cosine against it would be leakage. You can add it back through `FEATURE_COLS`. If the CSV has been joined with corinth-canal latent telemetry first, you can also list `avg_pop_firing_rate_hz`, `membrane_dv_dt` and `routing_entropy`.

Sources: [SAAQ_quality_discovery.jl#L52-L106](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_quality_discovery.jl#L52-L106)

## Flow

```mermaid
flowchart TD
    Env["QUALITY_CSV, TARGET_COL, FEATURE_COLS, SR_ITERATIONS, OUT_DIR"] --> Guard{"TARGET_COL in FEATURE_COLS?"}
    Guard -->|"yes"| Err["error: circular self-fit"]
    Guard -->|"no"| Read["CSV.read and validate_columns"]
    Read --> Drop["drop_nonfinite_rows on features and target"]
    Drop --> Mat["build_feature_matrix: X features x rows, y target"]
    Mat --> Clear["remove stale pareto_front.csv"]
    Clear --> Meta["write sr_manifest.json"]
    Meta --> Iter{"SR_ITERATIONS > 0?"}
    Iter -->|"no"| Dry["dry run: stop"]
    Iter -->|"yes"| SR["SymbolicRegression.equation_search"]
    SR --> Front["calculate_pareto_frontier"]
    Front --> CSVOut["pareto_front.csv: complexity, loss, equation"]
```

- Rows with a missing or non-finite value in any selected column are dropped, and the count is printed. The sweep writes `NaN` cosine for degenerate tensors and `NaN` kurtosis for constant tensors. If no rows are left, the script errors.
- An old `pareto_front.csv` is deleted before the new manifest is written. This way a dry run or a rerun never pairs a stale front with a new manifest.
- SR options: binary `+ - * /`, unary `exp`, `sqrt`, `square`, `maxsize = 15`, `parsimony = 0.01`, `npopulations = 20`, `output_directory = OUT_DIR`. The feature names are passed as `variable_names`.
- `sr_manifest.json` keys: `source_csv`, `discovery_mode = "external_quality_target"`, `feature_columns`, `target_column`, `niterations`, `goz_otdnlk`, `binary_operators`, `unary_operators`, `maxsize`, `parsimony`.

Sources: [SAAQ_quality_discovery.jl#L108-L204](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_quality_discovery.jl#L108-L204)

## Running

```bash
QUALITY_CSV=path/to/tau_sweep.csv SR_ITERATIONS=0 julia SAAQ_quality_discovery.jl   # dry run
QUALITY_CSV=path/to/tau_sweep.csv julia SAAQ_quality_discovery.jl                   # 30 iterations
```

`Pkg.activate(@__DIR__)` and `Pkg.instantiate()` run only when the file is executed directly. `test/smoke_scripts_test.jl` loads the file in a sandbox module and checks three things: `main()` does not run, the active project does not change, and the entry-point guard is present. The suite has no fixture-based test of the fit itself.

## Comparison with the other SR drivers

| Script | Target | Data | Output |
|---|---|---|---|
| `SAAQ_discovery.jl` | normalised power sum (constructed) | `data/hardware_telemetry.csv` hardware channels plus a synthetic firing proxy | prototype; see [Symbolic Regression Workbench](Symbolic-Regression-Workbench) |
| `SAAQ_latent_discovery.jl` | `saaq_delta_q_target` (formula-generated) | imported corinth-canal `latent_telemetry.csv` | `outputs/<model>/sr_results/<run_id>/` |
| `SAAQ_quality_discovery.jl` | `reconstruction_cosine` (measured) | grok-ozempic τ-sweep quality CSV | `outputs/quality_discovery/<csv-stem>/` |

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
