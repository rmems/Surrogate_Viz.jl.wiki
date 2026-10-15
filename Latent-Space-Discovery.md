# Latent Space Discovery

<details>
<summary>Relevant source files</summary>

- [SAAQ_latent_discovery.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_latent_discovery.jl)
- [src/Surrogate_Viz.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl)
- [import_corinth_runs.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/import_corinth_runs.jl)
- [data/corinth_runs/imported_runs_index.csv](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/data/corinth_runs/imported_runs_index.csv)
- [test/runtests.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl)
</details>

`SAAQ_latent_discovery.jl` runs `SymbolicRegression.jl` over the population-level latent telemetry of corinth-canal runs that have been imported into `data/corinth_runs/`. It processes one run at a time, picked from `data/selected_runs.toml`.

> **Limitation (from the code):** the target column `saaq_delta_q_target` was produced by the hand-written SAAQ formula. A search over it can only rediscover that formula, so it cannot show whether SAAQ predicts quantization quality. To fit a measured quality target, use [SAAQ Quality Discovery](SAAQ-Quality-Discovery) (#64).

## Inputs

| Item | Value |
|---|---|
| Run list | `data/selected_runs.toml` (`[[runs]]` entries; the file is gitignored, so it is local only) |
| Telemetry file | `imported_latent_path(run)` = `data/corinth_runs/<model>/<telemetry_source>/<condition>/<id>/latent_telemetry.csv`, where every component is checked by `validate_path_component` |
| Required columns | `avg_pop_firing_rate_hz`, `membrane_dv_dt`, `routing_entropy`, `saaq_delta_q_prev`, `saaq_delta_q_target` |
| Features | `avg_pop_firing_rate_hz`, `membrane_dv_dt`, `routing_entropy`, `saaq_delta_q_prev` |
| Target | `saaq_delta_q_target` |

Run selection uses environment variables. `RUN_ID` picks one run. Otherwise any combination of `MODEL`, `CAMPAIGN`, `CONDITION`, `REPEAT_IDX`, `TELEMETRY_SOURCE` and `RULE` filters the list, and no match is an error. `SR_ITERATIONS` defaults to `30`; `0` writes the manifest only.

Sources: [SAAQ_latent_discovery.jl#L1-L48](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_latent_discovery.jl#L1-L48), [SAAQ_latent_discovery.jl#L150-L170](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_latent_discovery.jl#L150-L170), [src/Surrogate_Viz.jl#L21-L27](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl#L21-L27)

## Flow

```mermaid
flowchart TD
    CC["corinth-canal run artifacts"] -->|"import_corinth_runs.jl"| Imp["data/corinth_runs/model/source/condition/id/"]
    Sel["data/selected_runs.toml"] --> Pick["select_runs: RUN_ID or metadata filters"]
    Pick --> Path["imported_latent_path(run)"]
    Imp --> Path
    Path -->|"file missing: warn and skip"| Next["next run"]
    Path --> Val["validate_columns REQUIRED_COLS"]
    Val --> Mat["build_feature_matrix"]
    Mat --> Meta["outputs/model/sr_results/id/sr_manifest.json"]
    Meta -->|"SR_ITERATIONS > 0"| SR["equation_search, Pareto front"]
    SR --> Front["pareto_front.csv"]
```

SR options: binary `+ - * /`, unary `exp`, `sqrt`, `square`, `maxsize = 15`, `parsimony = 0.01`, `npopulations = 20`, `output_directory` set to the run's output directory. Discovery does not use the `ComputeBackend` layer; the SR search runs on the CPU.

Sources: [SAAQ_latent_discovery.jl#L104-L230](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_latent_discovery.jl#L104-L230)

## Imported runs

`data/corinth_runs/imported_runs_index.csv` is tracked and lists the imported runs, with columns `id, model, family, telemetry_source, condition, repeat_idx, rule, blessed, import_mode`. The rows use telemetry source `csv_re4_path_tracing_telemetry`, prompt-profile conditions such as `sviz_math_logic` and `sviz_rust_syntax`, and rule `SaaqV1_5SqrtRate`. See [Importing Corinth Runs](Importing-Corinth-Runs).

The model roster is `KNOWN_MODEL_SLUGS` in `src/labels.jl` (8 slugs); see [Label Registry](Label-Registry).

## Hardware-telemetry prototype (`SAAQ_discovery.jl`, #60)

`SAAQ_discovery.jl` is a separate prototype. Its `main()` is guarded by a `PROGRAM_FILE` check, and it uses the current `SymbolicRegression.jl` API. Its header states its limits: the SNN firing-rate feature is a stand-in derived from GPU temperature, and the target is a normalised power sum built from the same hardware channels in `data/hardware_telemetry.csv`, not an observed compression level. It is a pipeline exercise, not evidence about the SNN.

Sources: [SAAQ_discovery.jl#L1-L16](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_discovery.jl#L1-L16)

## Tests

`SAAQ_latent_discovery — column validation with fixture`, `— feature matrix shape` and `— run selection by RUN_ID` in `test/runtests.jl`. The smoke tests load the script without running `main()`.

Sources: [test/runtests.jl#L325-L364](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl#L325-L364)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
