<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-grok-ozempic-cli mirrored_by=Grok Build: Grok 4.5 (high) -->

# Grok-Ozempic CLI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)

</details>

# Grok-Ozempic CLI

The **Grok-Ozempic CLI** is a specialized toolset within the `Surrogate_Viz.jl` project designed to ingest, validate, and normalize report bundles. It focuses on auditing Mixture-of-Experts (MoE) models by processing validation reports that detail tensor counts, router violations, and expert associations.

The system facilitates a high-level auditing workflow, transforming raw JSON report data into structured formats suitable for downstream analysis and dashboard generation. While the broader project handles SAAQ telemetry and Symbolic Regression, the Grok-Ozempic module specifically targets the verification of artifact integrity and router policy compliance in large-scale model architectures.

Sources: [README.md:154-156](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Core Ingestion and Validation

The CLI provides entry points for both individual bundle validation and batch directory ingestion. A "bundle" in this context is defined as a directory containing a `validation.report.json` file.

### Operational Commands

The following commands are used to interact with the Grok-Ozempic subsystem via the Julia project environment:

| Task | Command |
|---|---|
| **Validate Single Bundle** | `julia --project=. scripts/validate_grok_ozempic_bundle.jl /path/to/bundle_dir` |
| **Ingest Directory Tree** | `julia --project=. scripts/ingest_grok_ozempic_bundles.jl <input_dir> <output_dir>` |

Sources: [README.md:158-160](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:175-181](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Logic Flow for Directory Ingestion
The ingestion process walks a directory tree recursively to identify report artifacts and generate normalized tables.

```mermaid
flowchart TD
    Start[Input Directory] --> Search[Find validation.report.json]
    Search --> Load[Load GrokOzempicReport Struct]
    Load --> Validate[Validate Report Status]
    Validate --> Normalize[Normalize to DataFrames]
    Normalize --> Export[Write CSV Tables]
    Export --> CSV1[runs_table.csv]
    Export --> CSV2[metrics_table.csv]
    Export --> CSV3[issues_table.csv]
```
The ingestion process transforms hierarchical JSON data into flat relational tables for analysis. 
Sources: [README.md:183-189](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Data Model and Schema

The system utilizes a structured data model defined by the `GrokOzempicReport` struct. This structure captures critical metrics regarding tensor byte accounting and router violations.

### GrokOzempicReport Schema
The report includes fields that track both metadata and specific failure/warning vectors.

| Field | Type | Description |
|---|---|---|
| `status` | `String` | Result of the audit (`PASS` or `FAIL`) |
| `source_tensor_count` | `Int64` | Total number of source tensors |
| `artifact_tensor_count` | `Int64` | Total number of artifact tensors |
| `protected_router_violations`| `Int64` | Count of violations in protected routers |
| `byte_accounting_result` | `String` | Result of byte comparison (`match` or `mismatch`) |
| `failures` | `Vector{GrokOzempicFailure}`| Detailed failure entries |
| `warnings` | `Vector{GrokOzempicWarning}`| Detailed warning entries |

Sources: [README.md:162-173](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Normalized Table structure
During the ingestion process, the `GrokOzempicNormalizer` produces three distinct tables:
1.  **runs_table.csv**: High-level bundle metadata including tensor counts and byte status.
2.  **metrics_table.csv**: Key-value pairs of metrics (e.g., `expert_association_count`) mapped to bundle paths.
3.  **issues_table.csv**: A granular list of failures and warnings, including categories and specific messages.

Sources: [README.md:185-189](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Architectural Components

The Grok-Ozempic functionality is modularized within the `src/` directory, separating the data structures from the normalization logic.

### Module Organization
The architecture relies on the main `Surrogate_Viz` module to export the programmatic API for external scripts.

```mermaid
classDiagram
    class Surrogate_Viz {
        +load_grok_ozempic_bundle()
        +validate_grok_ozempic_bundle()
        +normalize_grok_ozempic_to_tables()
    }
    class GrokOzempicNormalizer {
        +normalize_grok_ozempic_dir()
    }
    class GrokOzempicReport {
        +String status
        +Int64 source_tensor_count
        +Vector failures
    }
    Surrogate_Viz --> GrokOzempicReport : uses
    Surrogate_Viz --> GrokOzempicNormalizer : delegates
```
The interaction between the main module and the normalizers allows for both programmatic and CLI usage.
Sources: [README.md:96-103](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:191-205](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Dependency Integration

Grok-Ozempic operations rely on several core Julia packages for data handling and serialization.

- **JSON.jl**: Used for parsing the `validation.report.json` files.
- **DataFrames.jl**: Used to hold and manipulate the normalized data before export.
- **CSV.jl**: Used to write the final `runs_table`, `metrics_table`, and `issues_table`.

Sources: [Project.toml:5-14](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml), [dev/Manifest.toml:132-143](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Manifest.toml), [dev/Manifest.toml:440-449](https://github.com/rmems/Surrogate_Viz.jl/blob/main/dev/Manifest.toml)

## Conclusion

The Grok-Ozempic CLI serves as the primary auditing interface for MoE model validation within the `Surrogate_Viz.jl` ecosystem. By automating the transition from raw validation reports to normalized CSV tables, it enables scalable oversight of router policies and tensor integrity across complex model lineups.

Sources: [README.md:154-156](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
