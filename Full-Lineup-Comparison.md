# Full Lineup Comparison

<details>
<summary>Relevant source files</summary>

- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml)
- [outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md)
- [test/fixtures/bundles/unknown_extras/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/unknown_extras/run_manifest.json)
- [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)
</details>

Full Lineup Comparison is a legacy analytical framework within the `Surrogate_Viz.jl` workbench used to evaluate the impact of heartbeat control signals across multiple Mixture-of-Experts (MoE) models. It specifically focuses on comparing paired runs—one with heartbeat telemetry active (`heartbeat_on`) and one without (`heartbeat_off`)—to validate the behavior of the SAAQ (Spiking Adaptive Activity Quantization) 1.5 rule across the entire campaign lineup.

This module consumes telemetry data emitted by the Rust-based `corinth-canal` simulator, specifically focusing on `csv_re4_path_tracing_telemetry`. While newer experiments have shifted toward prompt-profile conditions, the full lineup comparison remains the primary method for historical paired-run analysis and cross-model delta tracking.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Analytical Architecture

The comparison logic operates by ingesting dual telemetry streams for a specific repeat index (typically `0`) and a defined SAAQ rule (e.g., `SaaqV1_5SqrtRate`). The system calculates deltas between baseline and treatment conditions to ensure model stability and rule consistency.

```mermaid
flowchart TD
    subgraph Input_Data [Corinth-Canal Runs]
        A[heartbeat_off run]
        B[heartbeat_on run]
    end

    subgraph Processing [Surrogate_Viz logic]
        C[summarise_run]
        D[pairwise_summary]
        E[compute_delta_per_tick]
    end

    subgraph Outputs [Visualizations & Reports]
        F[Comparison MD]
        G[Model PNG Plots]
        H[Delta Cheat Sheet]
    end

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
```
The data flow involves importing runs from the `corinth-canal` artifacts tree into local paths under `data/corinth_runs/`, followed by the execution of comparison scripts that generate Markdown summaries and PNG artifacts.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)

## Target Models and Families

The comparison covers a diverse set of MoE architectures. Since #56 the lineup
is **declared exactly once** in [`src/labels.jl`](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/labels.jl)
(`KNOWN_MODEL_SLUGS`, in canonical presentation order) — the old per-script
`MODEL_ORDER` / `MODELS` copies are gone. See [Label Registry](Label-Registry).

| Slug | Display name |
| :--- | :--- |
| `olmoe_1b_7b_f16` | OLMoE 1B-7B |
| `qwen3_moe_iq3_m` | Qwen3 MoE |
| `gemma4_26b_a4b_iq4_nl` | Gemma4 26B-A4B |
| `deepseek_coder_v2_lite_q6_k_l` | DeepSeek Coder V2 Lite |
| `llama_3_2_dark_champion_q5_k_m` | Llama 3.2 Dark Champion |
| `zaya1_8b_q8_0` | Zaya 1.8B |
| `kimi_vl_a3b_q6_k` | Kimi VL A3B |
| `marco_nano_base_q8_0` | Marco Nano Base |

## Key Metrics and Data Structures

The comparison focuses on three primary telemetry dimensions:
1.  **SAAQ Delta**: Measured via the `saaq_delta_q_v15_target` column, representing the quantization variance.
2.  **Routing Entropy**: Tracked via `routing_entropy` to monitor the distribution of expert activation.
3.  **Temporal Consistency**: Validating the range of `First ms` to `Last ms` across a consistent number of rows (typically 2000 ticks).

### Paired-Run Summary Structure
The `pairwise_summary` function generates a comparison between the `on` and `off` states.

| Metric | Definition |
| :--- | :--- |
| Paired Rows | The number of overlapping ticks between runs. |
| Mean Delta (on - off) | Average difference in SAAQ delta across all ticks. |
| Max Abs Delta | The peak deviation between the two conditions. |
| Final Entropy Delta | The difference in routing entropy at the final tick. |

Sources: [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md), [outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Implementation and Ingestion

The comparison relies on the `SaaqNormalizer` to convert raw CSV and JSON telemetry into `DataFrames`. This process is critical for the `compare_full_lineup_saaq1_5.jl` script.

### Bundle Manifest Example
Each run is defined by a `run_manifest.json` which contains the metadata necessary for pairing.
```json
{
  "run_id": "test_unknown_extras_20260528T120004",
  "model_slug": "test-llama-3.2-1b",
  "saaq_rule": "SaaqV1_5SqrtRate",
  "telemetry_source": "csv_re4_path_tracing_telemetry",
  "telemetry_row_count": 512,
  "repeat_idx": 0
}
```
Sources: [test/fixtures/bundles/unknown_extras/run_manifest.json:2-19](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/unknown_extras/run_manifest.json#L2-L19), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Execution Workflow
1.  **Import**: `julia --project=. import_corinth_runs.jl` populates `data/corinth_runs/`.
2.  **Compare**: `julia --project=. compare_full_lineup_saaq1_5.jl` iterates through the lineup.
3.  **Output**: Generates `outputs/full_lineup/full_lineup_saaq15_comparison.md` and associated model PNGs.

`compare_full_lineup_saaq1_5.jl` is **not** guarded: it calls `Pkg.activate(@__DIR__)` on line 2 and `main()` on its last line, so `include`-ing it runs the whole comparison. It does not accept `--help`. The #52/#61 guards cover other scripts; see [Project Structure](Project-Structure#script-entry-points).

The system requires `CSV.jl`, `DataFrames.jl`, and `Plots.jl` to handle the analytical pipeline. The script passes no compute backend, so the paired-run statistics use the `CPUBackend()` default.
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [Project.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/Project.toml), [dev/Manifest.toml](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/dev/Manifest.toml)

## Conclusion
Full Lineup Comparison provides a standardized method for evaluating model stability under differing control conditions. By aggregating delta metrics into a "Cross-Model Delta Cheat Sheet," the project maintains a high-level view of how SAAQ rules impact various MoE architectures, ensuring that architectural differences do not lead to divergent quantization behavior.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
