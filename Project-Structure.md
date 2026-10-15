# Project Structure

<details>
<summary>Relevant source files</summary>

- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [src/Surrogate_Viz.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl)
- [scripts/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/scripts/Project.toml)
- [dev/Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Project.toml)
- [test/smoke_scripts_test.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/smoke_scripts_test.jl)
- [.gitignore](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/.gitignore)
</details>

`Surrogate_Viz.jl` is a Julia package named `Surrogate_Viz` (`Project.toml` has a uuid but **no `version` field**; `julia = "1.12"`). Around it sit standalone root scripts, a `scripts/` workspace for the bundle CLIs, and a `dev/` workspace for the language server. The package reads artifacts produced by corinth-canal and grok-ozempic; it never writes into those repos.

## Layout

| Path | Contents |
|---|---|
| `src/Surrogate_Viz.jl` | Module root (414 lines). Holds the import contract (`IMPORT_ROOT = data/corinth_runs`, `validate_path_component`, `imported_latent_path`), the paired-run helpers (`summarise_run`, `pairwise_summary`, `fmt`, …), the SAAQ bundle types and loader, `telemetry_provenance`, and all exports. |
| `src/backend.jl` | `ComputeBackend`, `CPUBackend`, `CUDABackend`, `has_cuda()` |
| `src/kernels.jl` | CPU kernels, `CUDABackend` shims, walker density, path raster, spike overlay |
| `src/grok_ozempic.jl` | grok-ozempic validation-report types and loader |
| `src/normalizers/SaaqNormalizer.jl`, `src/normalizers/GrokOzempicNormalizer.jl` | Bundle → `runs` / `metrics` / `warnings` tables |
| `src/labels.jl` | Label registry, `KNOWN_MODEL_SLUGS`, walker groups |
| `ext/CUDABackendExt.jl` | GPU implementations, loaded only after `using CUDA` |
| Root `*.jl` scripts | `import_corinth_runs.jl`, `SAAQ_discovery.jl`, `SAAQ_latent_discovery.jl`, `SAAQ_quality_discovery.jl`, `plot_latent_space.jl`, `plot_saaq1_5_validation.jl`, `compare_full_lineup_saaq1_5.jl`, `compare_saaq1_5_baseline_pair.jl` |
| `scripts/` | `ingest_saaq_bundles.jl`, `validate_saaq_bundle.jl`, `ingest_grok_ozempic_bundles.jl`, `validate_grok_ozempic_bundle.jl`, `build_saaq_dashboard.jl` plus its own `Project.toml` |
| `dev/` | `Project.toml` (adds `CUDA` for LanguageServer), `Manifest.toml`, `runserver.jl` |
| `test/` | `runtests.jl` (includes `smoke_scripts_test.jl` and `telemetry_provenance_test.jl`), `fixtures/` |
| `data/` | Tracked: `math_logic_tick_telemetry.txt`, `english_snn_tick_telemetry.txt`, `hardware_telemetry.csv`, `snn_latent_telemetry.csv`, `corinth_runs/imported_runs_index.csv`. Gitignored: `selected_runs.toml` and the imported run folders. |
| `outputs/` | Gitignored (`outputs/*`, except `outputs/root_artifacts/`), but 20 files are tracked anyway, for example `outputs/full_lineup/` and `outputs/olmoe_1b_7b_f16/dashboards/` |
| `docs/validation.md`, `Research notes/` | Validation notes and research notes |
| `.github/` | `workflows/` (`julia.yml`, `docker-build.yml`, `docker-publish.yml`), `scripts/run_cuda_visuals.sh`, `RUNNER.md` |
| `Dockerfile` | `nvidia/cuda:${CUDA_VERSION}-devel-ubuntu22.04` + Julia 1.12.0 |

Sources: [src/Surrogate_Viz.jl#L1-L20](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl#L1-L20), [src/Surrogate_Viz.jl#L380-L414](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/Surrogate_Viz.jl#L380-L414), [.gitignore#L56-L77](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/.gitignore#L56-L77)

## Environments

The root `Project.toml` declares a Julia workspace with `projects = ["dev", "scripts"]`. Both members point back at the package with `[sources] Surrogate_Viz = {path = ".."}`.

```mermaid
graph TD
    Root["Project.toml: Surrogate_Viz, julia 1.12"] -->|"workspace member"| Scripts["scripts/Project.toml: CSV, DataFrames, Surrogate_Viz"]
    Root -->|"workspace member"| Dev["dev/Project.toml: CUDA, Surrogate_Viz"]
    Root -->|"weakdep CUDA"| Ext["ext/CUDABackendExt.jl"]
    Scripts -.->|"sources path .."| Root
    Dev -.->|"sources path .."| Root
```

Root scripts call `Pkg.activate(@__DIR__)`, which activates the root project. `SAAQ_latent_discovery.jl`, `plot_saaq1_5_validation.jl`, both `compare_*.jl` scripts and `scripts/build_saaq_dashboard.jl` load the module with `include(".../src/Surrogate_Viz.jl")`. `plot_latent_space.jl` and the four bundle CLIs in `scripts/` use `import Surrogate_Viz as SV` instead.

## Script entry points

| Script | `main()` guarded by `PROGRAM_FILE`? | `Pkg.activate` guarded? | `--help` |
|---|---|---|---|
| `import_corinth_runs.jl`, `compare_saaq1_5_baseline_pair.jl`, `SAAQ_discovery.jl`, `SAAQ_latent_discovery.jl`, `SAAQ_quality_discovery.jl` | yes | yes | no |
| `plot_latent_space.jl` | yes | **no** (line 2) | no |
| `compare_full_lineup_saaq1_5.jl`, `plot_saaq1_5_validation.jl` | **no**: `main()` runs when the file is loaded | no | no |
| `scripts/ingest_*.jl`, `scripts/validate_*.jl` (four CLIs) | yes (#61) | — | yes |
| `scripts/build_saaq_dashboard.jl` | **no**: `main()` runs when the file is loaded | — | no |

`test/smoke_scripts_test.jl` loads `import_corinth_runs.jl`, `SAAQ_latent_discovery.jl` and `SAAQ_quality_discovery.jl` in sandbox modules and fails if loading changes the active project. It also checks for the entry-point guard in those three and in `plot_latent_space.jl`, and checks that scripts declare their own imports.

Sources: [test/smoke_scripts_test.jl#L59-L136](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/smoke_scripts_test.jl#L59-L136)

## Related

- [Architecture Overview](Architecture-Overview)
- [Corinth-Canal Separation](Corinth-Canal-Separation)
- [CI, Docker, and Runners](CI-Docker-and-Runners)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
