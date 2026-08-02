<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-test-suite mirrored_by=Grok Build: Grok 4.5 (high) -->

# Test Suite Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/Project.toml)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/unknown_extras/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/unknown_extras/run_manifest.json)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/dev/Manifest.toml)
</details>

# Test Suite Overview

The `Surrogate_Viz.jl` test suite is designed to validate the shared utilities of the module, including telemetry data ingestion, bundle normalization, and compute backend abstractions. It utilizes synthetic fixtures to simulate real-world data from the `corinth-canal` simulator without requiring live simulator execution. The suite ensures that core logic for paired-run comparisons and hardware acceleration paths (CPU vs. CUDA) remains consistent and accurate across updates.

The testing infrastructure is integrated with Julia's package manager, allowing for standardized execution via `Pkg.test()`. It covers critical paths such as path validation, SAAQ and Grok-Ozempic bundle loading, and column detection within telemetry files.

Sources: [README.md:144-150](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [Project.toml:29-31](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Execution and Environment

Tests are executed using the Julia project environment. The suite relies on a set of `extras` defined in the project configuration to manage testing dependencies.

### Command Line Interface
To run the full test suite, users instantiate the environment and call the test command:
```bash
# Install dependencies
julia --project=. -e 'using Pkg; Pkg.instantiate()'

# Run the full test suite
julia --project=. -e 'using Pkg; Pkg.test()'
```
Sources: [README.md:14-18](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Dependency Configuration
The test target is defined within `Project.toml`, identifying specific packages required only during the testing phase.

| Package | Purpose |
| :--- | :--- |
| `Test` | Standard Julia testing framework |
| `TOML` | Parsing configuration files and manifests |

Sources: [Project.toml:25-31](https://github.com/rmems/Surrogate_Viz.jl/blob/main/Project.toml)

## Test Coverage Areas

The test suite is divided into specific sets, each targeting a different logical component of the `Surrogate_Viz` system.

### Core Utilities and Mechanics
This set validates the fundamental building blocks of the library, including number formatting and telemetry analysis.
*   **Module Exports:** Verifies all public-facing names are correctly exported.
*   **Utility Functions:** Tests `fmt`, `to_float64_vec`, and `to_int_ms`.
*   **Column Detection:** Validates the logic for `detect_delta_column` and `maybe_entropy_column`.
*   **Paired-Run Mechanics:** Tests `summarise_run` and `pairwise_summary` specifically using the `CPUBackend`.

Sources: [README.md:154-160](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Bundle Ingestion and Normalization
These tests ensure that data produced by external tools (like `corinth-canal`) is correctly ingested.
*   **SaaqBundleLoader:** Validates loading, schema validation, and handling of missing or extra fields.
*   **SaaqNormalizer:** Checks the conversion of bundles into DataFrames and directory-wide ingestion.
*   **GrokOzempic:** Tests loading and validation across four distinct fixture types.

Sources: [README.md:162-167](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Backend and Hardware Acceleration
The suite manages the abstraction between different compute backends to ensure functional parity.

```mermaid
flowchart TD
    TS[Test Suite] --> CB[ComputeBackend Tests]
    CB --> CPU[CPUBackend Check]
    CB --> CUDA[CUDABackend Check]
    CUDA -->|Available| GPUPath[GPU <-> CPU Parity]
    CUDA -->|Unavailable| Fallback[Graceful Fallback Warning]
```
The diagram above illustrates the logic used to test compute backends, ensuring the system behaves predictably regardless of GPU availability.

Sources: [README.md:68-75](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:164-166](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Synthetic Test Fixtures

Tests utilize JSON-based manifest fixtures to simulate run metadata. These fixtures allow the suite to test edge cases such as "unknown extra fields" or "successful synthetic" runs.

### Manifest Schema Example
Fixtures like `test/fixtures/bundles/successful_synthetic/run_manifest.json` provide the following metadata structure:

| Field | Type | Description |
| :--- | :--- | :--- |
| `run_id` | String | Unique identifier for the test run |
| `saaq_rule` | String | The SAAQ rule applied (e.g., `SaaqV1_5SqrtRate`) |
| `telemetry_source` | String | Source of the telemetry data |
| `ticks_effective` | Integer | Number of ticks processed in the simulation |

Sources: [test/fixtures/bundles/successful_synthetic/run_manifest.json:2-24]()

### Handling Schema Evolution
The suite specifically tests the robustness of the `SaaqBundleLoader` against unexpected fields using fixtures containing experimental data.
Sources: [test/fixtures/bundles/unknown_extras/run_manifest.json:25-29]()

## Automated Data Flow Validation

The test suite mirrors the operational data flow to ensure that scripts and programmatic APIs produce consistent results.

```mermaid
sequenceDiagram
    participant T as Test Runner
    participant BL as BundleLoader
    participant N as Normalizer
    participant DF as DataFrame
    T->>BL: Load(test/fixtures/bundles/...)
    BL-->>T: RunManifest Struct
    T->>N: normalize_saaq_to_tables(manifest)
    N->>DF: Create runs_table, metrics_table
    DF-->>T: Validated DataFrames
```
The sequence diagram shows the internal flow of bundle validation and normalization tests.

Sources: [README.md:118-128](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:162-163](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Summary of Test Targets

| Test Set | Scope | File References |
| :--- | :--- | :--- |
| **Path Validation** | Traversal and absolute path rejection | `src/Surrogate_Viz.jl` |
| **Compute Delta** | CPU-based delta computation per tick | `src/kernels.jl` |
| **Grok-Ozempic** | Normalization and directory ingestion | `src/normalizers/GrokOzempicNormalizer.jl` |
| **Legacy Compatibility** | Historical heartbeat-paired run analysis | `compare_full_lineup_saaq1_5.jl` |

Sources: [README.md:133-142](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:154-168](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `e01be2e`*
