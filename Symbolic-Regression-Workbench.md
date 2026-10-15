# Symbolic Regression Workbench

<details>
<summary>Relevant source files</summary>

- [SAAQ_discovery.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_discovery.jl)
- [SAAQ_latent_discovery.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_latent_discovery.jl)
- [SAAQ_quality_discovery.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_quality_discovery.jl)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [outputs/20260414_194227_v2pNMk/pareto_front.csv](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/20260414_194227_v2pNMk/pareto_front.csv)
</details>

`Surrogate_Viz.jl` uses `SymbolicRegression.jl` (compat `1.13.2`) to search for closed-form expressions over SAAQ telemetry. The search runs in three standalone root scripts. The `Surrogate_Viz` module itself has no SR code; it provides loaders, path validation and labels.

## The three drivers

| Script | Reads | Target | Writes |
|---|---|---|---|
| `SAAQ_discovery.jl` | `data/hardware_telemetry.csv` (GPU/CPU power and temperature) | normalised power sum (constructed) | prints the hall of fame to stdout only (no files); `ROW_LIMIT` default 1000 rows |
| `SAAQ_latent_discovery.jl` | `data/corinth_runs/<model>/<source>/<condition>/<id>/latent_telemetry.csv`, runs chosen from `data/selected_runs.toml` | `saaq_delta_q_target` (formula-generated) | `outputs/<model>/sr_results/<id>/{sr_manifest.json, pareto_front.csv}` |
| `SAAQ_quality_discovery.jl` (#64) | grok-ozempic τ-sweep quality CSV (`QUALITY_CSV`) | `reconstruction_cosine` (measured) by default | `outputs/quality_discovery/<csv-stem>/{sr_manifest.json, pareto_front.csv}` |

How far to trust each driver, according to the code:

- `SAAQ_discovery.jl` uses a firing-rate feature derived from GPU temperature, and its target is built from the same hardware channels. Its header calls it "a pipeline exercise, not evidence about the SNN".
- `SAAQ_latent_discovery.jl` fits the column that the SAAQ formula generated, so it can only rediscover that formula (grok-ozempic `goz-otdnlk`).
- `SAAQ_quality_discovery.jl` fits a measured outcome. Its results are labelled **candidate SAAQ 2.0 evidence only** and must not replace the corinth-canal `SaaqV1_5SqrtRate` coefficients.

Details: [Latent Space Discovery](Latent-Space-Discovery), [SAAQ Quality Discovery](SAAQ-Quality-Discovery).

Sources: [SAAQ_discovery.jl#L1-L16](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_discovery.jl#L1-L16), [SAAQ_latent_discovery.jl#L1-L48](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_latent_discovery.jl#L1-L48), [SAAQ_quality_discovery.jl#L1-L31](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/SAAQ_quality_discovery.jl#L1-L31)

## Shared search settings

The latent and quality drivers use the same `SymbolicRegression.Options`. `SAAQ_discovery.jl` uses only the binary operators, `npopulations = 20` and `parsimony = 0.01`:

| Option | Value |
|---|---|
| `binary_operators` | `+, -, *, /` |
| `unary_operators` | `exp, sqrt, square` |
| `maxsize` | 15 |
| `parsimony` | 0.01 |
| `npopulations` | 20 |
| `niterations` | `SR_ITERATIONS`, default 30; `0` writes the manifest only |

After the search, `calculate_pareto_frontier` gives the non-dominated equations. They are printed and written to `pareto_front.csv` with columns `complexity,loss,equation`. SR runs on the CPU; the `ComputeBackend` layer is not involved.

```mermaid
flowchart LR
    Data["telemetry or quality CSV"] --> Check["validate columns"]
    Check --> XY["build_feature_matrix: X is features x rows"]
    XY --> Manifest["sr_manifest.json"]
    Manifest --> Search["SymbolicRegression.equation_search"]
    Search --> Pareto["calculate_pareto_frontier"]
    Pareto --> Out["pareto_front.csv"]
```

## Tracked historical outputs

`outputs/20260414_194227_v2pNMk/pareto_front.csv` and `outputs/20260416_232439_RN5oWH/hall_of_fame.csv` are tracked SR output folders from April 2026. The code does not record which driver or data produced them, so do not read them as current results.

## Related

- [Telemetry Schema](Telemetry-Schema): bundle and manifest fields
- [Importing Corinth Runs](Importing-Corinth-Runs)
- [Label Registry](Label-Registry): the `KNOWN_MODEL_SLUGS` roster

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
