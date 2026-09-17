<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-test-suite mirrored_by=Grok Build: Grok 4.5 (high) -->

# Test Suite Overview

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
</details>

# Test Suite Overview

Validates shared utilities: telemetry ingestion, bundle normalization, and compute backend abstractions. Uses synthetic fixtures under `test/fixtures/` so tests do not require a live corinth-canal run.

Sources: [README.md:144-150](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:29-31](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Execution

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. -e 'using Pkg; Pkg.test()'
```
Sources: [README.md:14-18](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Coverage Areas

* Module exports and utility functions (`fmt`, `to_float64_vec`, `to_int_ms`)
* Column detection (`detect_delta_column`, `maybe_entropy_column`)
* Paired-run mechanics on `CPUBackend`
* Bundle loader (`load_saaq_bundle` / `validate_saaq_bundle`) / SaaqNormalizer / Grok-Ozempic fixtures
* CUDA backend parity when available, graceful fallback otherwise
* Centralized label registry (#49): `KNOWN_MODEL_SLUGS` ↔ `MODEL_DISPLAY` consistency asserted — roster drift is a test failure
* Script load smoke tests (#52): `test/smoke_scripts_test.jl` loads every guarded script entry point without executing pipelines
* Telemetry provenance (`test/telemetry_provenance_test.jl`)

Sources: [README.md:154-167](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Synthetic Fixtures

Manifests under `test/fixtures/bundles/` cover successful synthetic, skipped, unknown-extras, and failed-run cases so schema evolution stays robust.

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
