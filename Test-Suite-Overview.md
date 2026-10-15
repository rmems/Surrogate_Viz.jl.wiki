# Test Suite Overview

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
</details>

Validates shared utilities: telemetry ingestion, bundle normalization, and compute backend abstractions. Uses synthetic fixtures under `test/fixtures/` so tests do not require a live corinth-canal run.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)

## Execution

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. -e 'using Pkg; Pkg.test()'
```
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Coverage Areas

* Module exports and utility functions (`fmt`, `to_float64_vec`, `to_int_ms`)
* Column detection (`detect_delta_column`, `maybe_entropy_column`)
* Paired-run mechanics on `CPUBackend`
* Bundle loader (`load_saaq_bundle` / `validate_saaq_bundle`) / SaaqNormalizer / Grok-Ozempic fixtures
* CUDA backend parity when available, graceful fallback otherwise
* Visual kernels (#57, #63): walker-density histogram correctness and edges; announced GPU→CPU fallbacks; `is_finite_visual`; `prepare_path_raster` occupancy and NaN skipping; `prepare_spike_overlay` NaN-robust mean with quiet zeros; a no-NaN raster over the 10,000-row `data/math_logic_tick_telemetry.txt`
* Import contract: `selected_runs.toml` parsing, `local_run_dir` layout, `IMPORT_ROOT` normalisation, path-traversal rejection
* `GrokOzempicNormalizer — load failures are reported, not swallowed` (#62)
* Centralized label registry (#49): `KNOWN_MODEL_SLUGS` ↔ `MODEL_DISPLAY` consistency asserted — roster drift is a test failure
* Script load smoke tests (#52, #64): `test/smoke_scripts_test.jl` loads `import_corinth_runs.jl`, `SAAQ_latent_discovery.jl` and `SAAQ_quality_discovery.jl` in sandbox modules. It asserts that `main()` does not run and the active project is unchanged, checks for the entry-point guard (also in `plot_latent_space.jl`), and checks that scripts declare their own imports
* Telemetry provenance (`test/telemetry_provenance_test.jl`)

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Synthetic Fixtures

`test/fixtures/bundles/` has seven SAAQ bundles: `successful_synthetic`, `synthetic_fallback_run`, `synthetic_smokescreen`, `skipped_run`, `failed_run`, `missing_optional` and `unknown_extras`. `test/fixtures/grok_ozempic/` has `pass`, `fail`, `warnings_only` and `missing_optional`. The fixtures directory also holds `latent_telemetry.csv`, `tick_telemetry.txt`, `summary.json` and `selected_runs.toml` for the import and discovery tests.

At tip `5128175` the suite has 52 top-level testsets in `runtests.jl`, 3 in `smoke_scripts_test.jl` (one of them has a nested testset per script) and 4 in `telemetry_provenance_test.jl`. `test/runtests.jl` includes the other two files at its end. CI runs it as `test-cpu` (GitHub-hosted, no CUDA) and as `test` (self-hosted GPU, after `Pkg.add("CUDA")`); see [CI, Docker, and Runners](CI-Docker-and-Runners).

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
