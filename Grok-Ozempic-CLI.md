<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-grok-ozempic-cli mirrored_by=Grok Build: Grok 4.5 (high) -->

# Grok-Ozempic CLI

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
</details>

# Grok-Ozempic CLI

Specialized toolset within `Surrogate_Viz.jl` to ingest, validate, and normalize Grok-Ozempic / MoE validation report bundles (`validation.report.json`), auditing tensor counts, router violations, and expert associations.

Sources: [README.md:154-156](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Commands

| Task | Command |
|---|---|
| Validate single bundle | `julia --project=. scripts/validate_grok_ozempic_bundle.jl /path/to/bundle_dir` |
| Ingest directory tree | `julia --project=. scripts/ingest_grok_ozempic_bundles.jl <input_dir> <output_dir>` |

Sources: [README.md:158-160](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:175-181](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Report Schema (high level)

| Field | Description |
|---|---|
| `status` | Audit result (`PASS` / `FAIL`) |
| `source_tensor_count` | Source tensors |
| `artifact_tensor_count` | Artifact tensors |
| `protected_router_violations` | Protected router violation count |
| `byte_accounting_result` | `match` / `mismatch` |
| `failures` / `warnings` | Detailed issue vectors |

Sources: [README.md:162-173](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Normalized Tables

1. `runs_table.csv`
2. `metrics_table.csv`
3. `issues_table.csv`

Sources: [README.md:185-189](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
