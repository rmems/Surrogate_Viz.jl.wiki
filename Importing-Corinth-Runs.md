# Importing Corinth Runs

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [import_corinth_runs.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/import_corinth_runs.jl)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
</details>

Importing Corinth runs is the process of migrating SAAQ (Spiking Adaptive Activity Quantization) telemetry and artifacts from the `corinth-canal` simulator into the `Surrogate_Viz.jl` workbench. This data flow allows the visualization system to consume telemetry produced by the Rust-based simulator to perform Symbolic Regression (SR.jl) and generate paired-run validation dashboards.

The system facilitates a one-way data flow where the simulator acts as the producer of raw CSV and JSON artifacts, and `Surrogate_Viz.jl` acts as the consumer and analyst. This separation ensures that simulator logic remains isolated from visualization and discovery logic.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Import Mechanism and Workflow

The import process is primarily driven by the `import_corinth_runs.jl` script. It identifies "blessed" or selected runs and establishes a local directory structure within the `data/corinth_runs/` directory.

### Selection and Path Mapping
The script uses a configuration file, `data/selected_runs.toml`, to determine which specific runs from the `corinth-canal` artifacts tree should be imported. These runs are mapped to deterministic local paths to ensure consistency across analysis scripts.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Data Transfer Strategy
The import process prioritizes efficiency and storage preservation by attempting to use symbolic links for the core telemetry files. If symbolic links are not supported by the environment, the system falls back to physical file copies.

| Priority | Method | Description |
| :--- | :--- | :--- |
| 1 | **Symlink** | Points to the original file in the `corinth-canal/artifacts/` tree. |
| 2 | **Copy** | Creates a physical duplicate if symlinks fail. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Data Structure and Schema

Imported runs are organized into a hierarchical structure based on model metadata and run conditions.

### Local Directory Hierarchy
The standard path for an imported run follows this template:
`data/corinth_runs/<model>/<telemetry_source>/<condition>/<run_id>/`

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Core Artifacts
Every imported run bundle must contain specific files to be considered valid for analysis:

| File Name | Description |
| :--- | :--- |
| `run_manifest.json` | Contains run identity, model details, SAAQ rules, and router policy. |
| `summary.json` | Contains metrics such as ticks completed, timing, and determinism data. |
| `latent_telemetry.csv` | High-dimensional neuron latent telemetry. |
| `tick_telemetry.txt` | Per-tick telemetry emitted by the simulator. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Manifest Schema Example
The `run_manifest.json` provides the metadata necessary to link telemetry back to the model architecture and specific SAAQ parameters.

```json
{
  "run_id": "test_synthetic_20260528T120000",
  "model_slug": "test-llama-3.2-1b",
  "saaq_rule": "SaaqV1_5SqrtRate",
  "telemetry_source": "csv_re4_path_tracing_telemetry",
  "generated_files": [
    "run_manifest.json",
    "summary.json",
    "tick_telemetry.txt",
    "latent_telemetry.csv"
  ]
}
```
Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:2-22](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json#L2-L22)

## Import Execution and Automation

The import can be triggered manually via the Julia CLI. The system supports an overwrite mode for refreshing data.

### Commands
To perform a standard import:
```bash
julia --project=. import_corinth_runs.jl
```

To force a re-import and overwrite existing local files:
```bash
FORCE_IMPORT=true julia import_corinth_runs.jl
```
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Integration Flow
The following diagram illustrates the relationship between the `corinth-canal` producer and the `Surrogate_Viz.jl` consumer during the import process.

```mermaid
flowchart TD
    subgraph CorinthCanal[corinth-canal Repo]
        A[Rust Simulator] --> B[Artifacts Tree]
        B --> B1[latent_telemetry.csv]
        B --> B2[run_manifest.json]
    end

    subgraph S_Viz[Surrogate_Viz.jl Repo]
        C[import_corinth_runs.jl]
        D[data/corinth_runs/]
        E[Analysis Scripts]
    end

    B1 -.->|Symlink/Copy| D
    B2 -.->|Symlink/Copy| D
    C -->|Reads| B
    D --> E
```
This diagram shows the one-way data flow where telemetry files are linked or copied into the local data directory for analysis.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Historical and Legacy Imports
The system maintains compatibility with legacy "full_lineup" runs. These runs often utilized a `condition_signal` (heartbeat control) with `baseline` and `treatment` labels. While modern runs use `sviz_*` prompt conditions, the import process still handles these historical artifacts for comparative analysis.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Legacy Model Lineup
Imported runs are typically categorized by their "slugs" as defined in the `selected_runs.toml`. Common model slugs include:
*   `olmoe_1b_7b_f16`
*   `qwen3_moe_iq3_m`
*   `deepseek_coder_v2_lite_q6_k_l`

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Summary
Importing Corinth runs is a critical bridge between simulation and visualization. By standardizing the local directory structure and using a manifest-driven approach, `Surrogate_Viz.jl` ensures that complex Mixture-of-Experts (MoE) telemetry can be reliably ingested, validated, and processed for symbolic regression and dashboard generation. This decoupling allows developers to iterate on simulation rules in `corinth-canal` while maintaining a stable analysis environment in Julia.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
