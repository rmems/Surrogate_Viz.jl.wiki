# Grok-Ozempic CLI

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
</details>

Specialized toolset within `Surrogate_Viz.jl` to ingest, validate, and normalize Grok-Ozempic / MoE validation report bundles (`validation.report.json`), auditing tensor counts, router violations, and expert associations.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Commands

| Task | Command |
|---|---|
| Validate single bundle | `julia --project=. scripts/validate_grok_ozempic_bundle.jl /path/to/bundle_dir` |
| Ingest directory tree | `julia --project=. scripts/ingest_grok_ozempic_bundles.jl <input_dir> <output_dir>` |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Report Schema (high level)

| Field | Description |
|---|---|
| `status` | Audit result (`PASS` / `FAIL`) |
| `source_tensor_count` | Source tensors |
| `artifact_tensor_count` | Artifact tensors |
| `protected_router_violations` | Protected router violation count |
| `byte_accounting_result` | `match` / `mismatch` |
| `failures` / `warnings` | Detailed issue vectors |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Normalized Tables

1. `runs_table.csv`
2. `metrics_table.csv`
3. `issues_table.csv`

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
