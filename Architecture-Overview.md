# Architecture Overview

<details>
<summary>Relevant source files</summary>

- [src/Surrogate_Viz.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl)
- [src/kernels.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl)
- [src/grok_ozempic.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/grok_ozempic.jl)
- [src/normalizers/SaaqNormalizer.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/normalizers/SaaqNormalizer.jl)
- [src/normalizers/GrokOzempicNormalizer.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/normalizers/GrokOzempicNormalizer.jl)
- [ext/CUDABackendExt.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/ext/CUDABackendExt.jl)
- [import_corinth_runs.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/import_corinth_runs.jl)
- [test/fixtures/grok_ozempic/warnings_only/validation.report.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/grok_ozempic/warnings_only/validation.report.json)
</details>

`Surrogate_Viz.jl` analyses artifacts that other repos produce: corinth-canal SAAQ runs and grok-ozempic validation reports. Data flows one way. Artifacts are imported or ingested, normalised into tables, then turned into dashboards and SR results under `outputs/`. Nothing is written back to the producing repos.

## System map

```mermaid
flowchart TD
    CC["corinth-canal run artifacts"] -->|"import_corinth_runs.jl"| Runs["data/corinth_runs/ + imported_runs_index.csv"]
    CC -->|"bundle dirs"| SaaqB["SAAQ bundles: run_manifest.json, summary.json"]
    GO["grok-ozempic validation.report.json"] --> GoB["grok-ozempic bundles"]
    QS["grok-ozempic tau-sweep quality CSV"] --> QD["SAAQ_quality_discovery.jl"]
    Tick["data/*_tick_telemetry.txt"] --> PLS["plot_latent_space.jl"]

    SaaqB -->|"load_saaq_bundle"| SN["SaaqNormalizer"]
    GoB -->|"load_grok_ozempic_bundle"| GN["GrokOzempicNormalizer"]
    SN --> Tables["runs / metrics / warnings tables"]
    GN --> Tables
    Tables -->|"scripts/ingest_*.jl"| CSVs["CSV files in an output dir"]

    Runs --> LD["SAAQ_latent_discovery.jl"]
    Runs --> Paired["plot_saaq1_5_validation.jl, compare_*.jl"]
    Paired -->|"summarise_run, pairwise_summary"| Dash["outputs/model/dashboards, outputs/full_lineup"]
    CSVs --> HTML["scripts/build_saaq_dashboard.jl normalized_dir report_dir"]
    HTML --> HtmlOut["static HTML dashboard"]

    LD --> SR["SymbolicRegression.jl"]
    QD --> SR
    SR --> SRout["outputs/model/sr_results, outputs/quality_discovery"]

    PLS -->|"prepare_path_raster, prepare_spike_overlay, walker density"| Disp{"CUDABackend usable?"}
    Disp -->|"yes"| Ext["ext/CUDABackendExt.jl"]
    Disp -->|"no"| CPU["src/kernels.jl CPU kernels"]
    Ext --> PNG["3-panel PNG"]
    CPU --> PNG
```

## Layers

| Layer | Code | Notes |
|---|---|---|
| Import contract | `IMPORT_ROOT`, `validate_path_component`, `imported_latent_path`, `load_latent_df` in `src/Surrogate_Viz.jl`; `import_corinth_runs.jl` | Every path component is validated, and traversal is rejected (tested) |
| Bundle models | `RunStatus` (`real`, `synthetic`, `skipped`, `failed`), `RunManifest`, `RunMetrics`, `RunWarning`, `SaaqBundle`, `load_saaq_bundle`, `validate_saaq_bundle`; `GrokOzempicReport` and friends in `src/grok_ozempic.jl` | Unknown manifest keys are kept in `extra` |
| Provenance | `telemetry_provenance`, `is_measured_telemetry` | Classifies the `telemetry_source` string. #53 made it independent of `run_status`. See [Telemetry Schema](Telemetry-Schema). |
| Normalisers | `SaaqNormalizer`, `GrokOzempicNormalizer` | Produce the `runs`, `metrics` and `warnings` tables. Since #62, bundles that fail to load are reported instead of skipped. |
| Paired-run statistics | `detect_delta_column`, `maybe_entropy_column`, `summarise_run`, `pairwise_summary`, `fmt` | Backend keyword, default `CPUBackend()` |
| Compute backends | `src/backend.jl`, `src/kernels.jl`, `ext/CUDABackendExt.jl` | See [Compute Backends](Compute-Backends) and [CUDA Acceleration](CUDA-Acceleration) |
| Labels | `src/labels.jl` | `pretty_*`, `KNOWN_MODEL_SLUGS`, `classify_walkers`; see [Label Registry](Label-Registry) |
| SR drivers | `SAAQ_discovery.jl`, `SAAQ_latent_discovery.jl`, `SAAQ_quality_discovery.jl` | Standalone scripts; see [Symbolic Regression Workbench](Symbolic-Regression-Workbench) |

## Grok-Ozempic report fields

`GrokOzempicReport` (`src/grok_ozempic.jl`) fields: `status` (default `"UNKNOWN"`), `source_tensor_count`, `artifact_tensor_count`, `router_count`, `protected_router_violations`, `protected_norm_violations`, `expert_association_count`, `unknown_unresolved_warning_count`, `checksum_coverage`, `source_total_bytes`, `artifact_total_bytes`, `byte_accounting_result`, `failures`, `warnings`, `extra`. Failures and warnings each have `category`, `tensor` (which may be `nothing`) and `message`. See [Grok-Ozempic Bundle Ingestion](Grok-Ozempic-Bundle-Ingestion).

Sources: [src/grok_ozempic.jl#L1-L34](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/grok_ozempic.jl#L1-L34)

## Dependencies

| Package | Use |
|---|---|
| `SymbolicRegression` (1.13.2) | SR drivers |
| `DataFrames` (1.6), `CSV` (0.10.16) | Tables |
| `Plots` (1.41) | PNG dashboards (GR, headless via `GKSwstype=100`) |
| `JSON` (1.6.0), `TOML` | Manifests, reports, `selected_runs.toml` |
| `CUDA` (6.1, weakdep) | `CUDABackendExt` only |

Sources: [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
