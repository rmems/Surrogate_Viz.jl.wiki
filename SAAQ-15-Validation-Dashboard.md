# SAAQ 1.5 Validation Dashboard

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)
- [outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/fixtures/bundles/successful_synthetic/summary.json)
</details>

The SAAQ 1.5 Validation Dashboard is a visualization and reporting module within the `Surrogate_Viz.jl` workbench. Its primary purpose is to validate Symbolic Regression (SR) discoveries and paired-run telemetry emitted by the `corinth-canal` Rust simulator. It consumes dual-SAAQ CSVs and tick telemetry to produce paired-run validation reports, particularly focusing on the `SaaqV1_5SqrtRate` rule and its impact on model behavior.

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Pipeline Architecture and Data Flow

The dashboard generation follows a strict one-way data flow where simulator outputs from `corinth-canal` are ingested, normalized into tabular formats, and then rendered into static HTML or Markdown reports. The system supports both CPU and GPU-accelerated backends for computing deltas and metrics across runs.

### Telemetry Ingestion Flow

```mermaid
flowchart TD
    A[corinth-canal Artifacts] --> B[ingest_saaq_bundles.jl]
    B --> C[(Normalized CSV Tables)]
    C --> D[build_saaq_dashboard.jl]
    D --> E[Static HTML Dashboard]
    D --> F[Summary Markdown]
```
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Core Components and Artifacts

### Bundle Structure

| File | Requirement | Purpose |
| :--- | :--- | :--- |
| `run_manifest.json` | Mandatory | Identity, model metadata, SAAQ rules, and telemetry source. |
| `summary.json` | Mandatory | High-level metrics: ticks, timing, and determinism. |
| `latent_telemetry.csv` | Optional/Paired | Population-level SAAQ latent telemetry or RE4 path tracing data. |
| `tick_telemetry.txt` | Optional | Raw tick-by-tick logs from the simulator. |

Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

### Key Metrics Tracked

*   **Mean/Max Delta:** The difference in SAAQ target values between paired runs.
*   **Routing Entropy:** Measures the distribution of routing probabilities.
*   **Ticks Completed:** Ensures both runs in a pair processed the same amount of telemetry.
*   **Repeat Determinism:** Confirming the simulator produced consistent results across repeats.

Sources: [outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/outputs/olmoe_1b_7b_f16/dashboards/saaq15_re4_heartbeat_comparison.md)

## Multi-Model Comparison (Full Lineup)

The dashboard provides a "Full Lineup" view to compare the effects of SAAQ 1.5 across different Mixture-of-Experts (MoE) models.

### Supported Model Slugs

The lineup is declared once in `src/labels.jl` (`KNOWN_MODEL_SLUGS`) — see
[Label Registry](Label-Registry). Do not copy the slug list into new code;
use `pretty_model` / `Surrogate_Viz.KNOWN_MODEL_SLUGS`.

## Badges: telemetry provenance, not validation status (#53)

The dashboard renders **two distinct badge families** (separate CSS classes in
`scripts/build_saaq_dashboard.jl`, so they can never be confused):

- `badge-real` / `badge-synthetic` / `badge-skipped` / `badge-failed` — run
  `status`
- `prov-*` — **telemetry provenance** (where the data actually came from)

Since #53 the badges headline *provenance*, not validation status: a run can
be `completed` (green status) while its telemetry is synthetic, and the
dashboard now says so up front instead of letting a green badge imply real
hardware data.

## `plot_saaq1_5_validation.jl` is a single-run PNG

Despite its name, `plot_saaq1_5_validation.jl` plots **one** run. It does not draw a baseline-versus-treatment comparison.

- Arguments: `latent_telemetry.csv` (required), `tick_telemetry.txt` (required), and an optional output path. If either input is missing, the script stops with an error that points to `data/corinth_runs/<slug>/csv_re4_path_tracing_telemetry/sviz_math_logic/<run_id>/…`.
- Required latent columns: `timestamp_ms`, `avg_pop_firing_rate_hz`, `routing_entropy`, `gpu_temp_c`, `gpu_power_w`, `cpu_tctl_c`, `cpu_package_power_w`. Tick lines must also carry the hardware fields (`tick=… best_walker=… elapsed_us=… gpu_temp_c=… gpu_power_w=… cpu_tctl_c=… cpu_package_power_w=…`).
- Output: four stacked panels: "SAAQ 1.5 Validation: Firing Rate", "Routing Entropy", "Walker Activity", and "Raw Telemetry Channels". The last panel puts °C and W series on one axis labelled "Telemetry". The default path is `outputs/<MODEL>/dashboards/<yyyymmdd_HHMMSS>_<6 random chars>/saaq1_5_validation_dashboard.png`. `MODEL` defaults to the first `KNOWN_MODEL_SLUGS` entry, and an unknown value only produces a warning.
- `scaled_overlay` is defined in the file but never called. `main()` is not guarded, so `include`-ing the file runs it.

The paired-run comparison is `compare_saaq1_5_baseline_pair.jl` (blessed baseline and treatment runs, `SV.pairwise_summary`, written to `outputs/olmoe_1b_7b_f16/dashboards/`). For the 8-model view, see [Full Lineup Comparison](Full-Lineup-Comparison).

Sources: [plot_saaq1_5_validation.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_saaq1_5_validation.jl), [compare_saaq1_5_baseline_pair.jl#L29](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/compare_saaq1_5_baseline_pair.jl#L29)

## Configuration and Execution

```bash
MODEL="qwen3_moe_iq3_m" julia plot_saaq1_5_validation.jl <run>/latent_telemetry.csv <run>/tick_telemetry.txt
julia --project=. scripts/ingest_saaq_bundles.jl test/fixtures/bundles/ /tmp/saaq_normalized/
julia --project=. scripts/build_saaq_dashboard.jl /tmp/saaq_normalized/ /tmp/reports/
```
Sources: [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md), [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/README.md)

## Summary

The SAAQ 1.5 Validation Dashboard serves as the primary verification layer for `Surrogate_Viz.jl`, ensuring that telemetry emitted by the Rust simulator aligns with symbolic regression discoveries.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
