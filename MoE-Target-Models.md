# MoE Target Models

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/grok_ozempic/warnings_only/validation.report.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/grok_ozempic/warnings_only/validation.report.json)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)
</details>

The `Surrogate_Viz.jl` workbench targets a specific lineup of Mixture-of-Experts (MoE) models for SAAQ telemetry analysis and symbolic regression discoveries. These models represent the active experimental surface for `corinth-canal` SAAQ telemetry, involving both real-world large language models and synthetic fixtures used for pipeline validation.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Active Model Lineup

The project maintains a curated list of MoE models organized by "slugs" which correspond to directories in the data and output storage systems. Following a hygiene cleanup (GH#40), only active model slugs are retained, while unused placeholders have been removed.

### Primary Experimental Models

The following table details the primary MoE models currently supported by the workbench:

| Model Slug | Model Family / Notes |
|:---|:---|
| `olmoe_1b_7b_f16` | OLMoE baseline (1B-7B parameters) |
| `qwen3_moe_iq3_m` | Qwen3-MoE family |
| `gemma4_26b_a4b_iq4_nl` | Gemma 4 (26B-A4B) |
| `deepseek_coder_v2_lite_q6_k_l` | DeepSeek Coder V2 Lite |
| `llama_3_2_dark_champion_q5_k_m` | Llama 3.2 family |
| `zaya1_8b_q8_0` | Zaya-1 8B |
| `kimi_vl_a3b_q6_k` | Kimi VL |
| `marco_nano_base_q8_0` | Qwen3-MoE family variant |

> Since #56 this table's source of truth is the code, not prose:
> [`src/labels.jl`](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/labels.jl)
> declares the roster once as `KNOWN_MODEL_SLUGS` (with `pretty_model` display
> names); `known_model_slugs_consistent()` asserts the roster and
> `MODEL_DISPLAY` never drift apart. See [Label Registry](Label-Registry).

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

### Model Environment Configuration

Users can select the active model for scripts by setting the `MODEL` environment variable. For example:
`MODEL="qwen3_moe_iq3_m" julia plot_saaq1_5_validation.jl <latent_telemetry.csv> <tick_telemetry.txt>` (both paths are required; `MODEL` only picks the output folder)

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Model Artifact Structure

MoE models are processed as "bundles" containing specific identity and telemetry files. The structure is standardized to ensure compatibility with the `SaaqNormalizer` and the bundle-loader functions (`load_saaq_bundle` / `validate_saaq_bundle` in `src/Surrogate_Viz.jl`).

### Data Flow and Storage

Telemetry produced by the `corinth-canal` simulator is imported into local paths. The following diagram illustrates the relationship between model slugs and the file system.

```mermaid
graph TD
    DataRoot[data/corinth_runs/] --> ModelSlug[model_slug/]
    ModelSlug --> TelemetrySource[telemetry_source/]
    TelemetrySource --> Condition[condition/]
    Condition --> RunID[run_id/]
    RunID --> LT[latent_telemetry.csv]
    RunID --> TT[tick_telemetry.txt]
    RunID --> RM[run_manifest.json]
    RunID --> SM[summary.json]

    OutputRoot[outputs/] --> ModelSlug
    ModelSlug --> Dashboards[dashboards/]
    ModelSlug --> SRResults[sr_results/]
```
The diagram shows the hierarchical directory structure used to store model-specific telemetry and the resulting analysis artifacts.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Run Manifest Specification

Every MoE target run includes a `run_manifest.json` which defines the model's architectural properties and the SAAQ rules applied during simulation.

| Field | Description | Example Value |
|:---|:---|:---|
| `model_slug` | Unique identifier for the model | `olmoe-1b-7b` |
| `model_family` | High-level architecture family | `olmoe` |
| `architecture` | Specific architecture type | `olmoe` |
| `routing_tensor_name` | The weight tensor used for MoE gating | `blk.0.ffn_gate_inp.weight` |
| `checkpoint_format` | Format of the source model | `gguf` |
| `saaq_rule` | The SAAQ rule applied to the model | `SaaqV1_5SqrtRate` |

Sources: [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json:4-16](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json#L4-L16), [test/fixtures/bundles/successful_synthetic/run_manifest.json:4-16](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json#L4-L16)

## Validation and Analysis Systems

The workbench provides specific subsystems to handle different aspects of MoE model validation, particularly focusing on routing and tensor accounting.

### Grok-Ozempic Validation

For specific MoE models (like Grok-Ozempic), the system ingests validation reports to check for router violations and expert associations.

```mermaid
classDiagram
    class GrokOzempicReport {
        +String status
        +Int64 source_tensor_count
        +Int64 artifact_tensor_count
        +Int64 router_count
        +Int64 protected_router_violations
        +Int64 expert_association_count
        +String byte_accounting_result
        +Vector failures
        +Vector warnings
    }
    class Issue {
        +String category
        +String tensor
        +String message
    }
    GrokOzempicReport *-- Issue : contains
```
This diagram represents the data structure used to track integrity for large-scale MoE model weights and router configurations.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [test/fixtures/grok_ozempic/warnings_only/validation.report.json:2-15](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/grok_ozempic/warnings_only/validation.report.json#L2-L15)

### Paired-Run Mechanics

For MoE models, comparison analysis often involves "heartbeat" paired runs (legacy) or prompt-profile runs. The system calculates deltas between different conditions (e.g., `heartbeat_on` vs `heartbeat_off`) to assess the impact of SAAQ rules on routing entropy.

| Metric | Target Column | Significance |
|:---|:---|:---|
| SAAQ Delta | `saaq_delta_q_v15_target` | Measures the intensity of SAAQ intervention |
| Routing Entropy | `routing_entropy` | Measures the distribution of expert activation |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Conclusion

The MoE Target Models in `Surrogate_Viz.jl` encompass a range of architectures from OLMoE to Qwen and DeepSeek. By standardizing these models into identifiable slugs and structured telemetry bundles, the workbench enables automated ingestion, validation of router integrity through Grok-Ozempic reports, and comparative analysis of SAAQ rule performance across different model families.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
