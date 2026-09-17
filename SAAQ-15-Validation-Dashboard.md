<!-- Cubic wiki source=rmems/Surrogate_Viz.jl pageRef=pg-saaq15-validation-dashboard mirrored_by=Grok Build: Grok 4.5 (high) -->

# SAAQ 1.5 Validation Dashboard

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/README.md)
- [outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md)
- [outputs/full_lineup/full_lineup_saaq15_comparison.md](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/outputs/full_lineup/full_lineup_saaq15_comparison.md)
- [test/fixtures/bundles/synthetic_smokescreen/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/synthetic_smokescreen/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/run_manifest.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/run_manifest.json)
- [test/fixtures/bundles/successful_synthetic/summary.json](https://github.com/rmems/Surrogate_Viz.jl/blob/e01be2e65b9235c4c01a71499b9dfa0ffc187338/test/fixtures/bundles/successful_synthetic/summary.json)
</details>

# SAAQ 1.5 Validation Dashboard

The SAAQ 1.5 Validation Dashboard is a visualization and reporting module within the `Surrogate_Viz.jl` workbench. Its primary purpose is to validate Symbolic Regression (SR) discoveries and paired-run telemetry emitted by the `corinth-canal` Rust simulator. It consumes dual-SAAQ CSVs and tick telemetry to produce paired-run validation reports, particularly focusing on the `SaaqV1_5SqrtRate` rule and its impact on model behavior.

Sources: [README.md:1-6](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:144-149](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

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
Sources: [README.md:105-132](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:179-188](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Core Components and Artifacts

### Bundle Structure

| File | Requirement | Purpose |
| :--- | :--- | :--- |
| `run_manifest.json` | Mandatory | Identity, model metadata, SAAQ rules, and telemetry source. |
| `summary.json` | Mandatory | High-level metrics: ticks, timing, and determinism. |
| `latent_telemetry.csv` | Optional/Paired | Population-level SAAQ latent telemetry or RE4 path tracing data. |
| `tick_telemetry.txt` | Optional | Raw tick-by-tick logs from the simulator. |

Sources: [README.md:105-112](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

### Key Metrics Tracked

*   **Mean/Max Delta:** The difference in SAAQ target values between paired runs.
*   **Routing Entropy:** Measures the distribution of routing probabilities.
*   **Ticks Completed:** Ensures both runs in a pair processed the same amount of telemetry.
*   **Repeat Determinism:** Confirming the simulator produced consistent results across repeats.

Sources: [outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md:10-25](https://github.com/rmems/Surrogate_Viz.jl/blob/main/outputs/olmoe-1b-7b/dashboards/saaq15_re4_heartbeat_comparison.md)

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

## Configuration and Execution

```bash
MODEL="qwen3_moe_iq3_m" julia plot_saaq1_5_validation.jl
julia --project=. scripts/ingest_saaq_bundles.jl test/fixtures/bundles/ /tmp/saaq_normalized/
julia --project=. scripts/build_saaq_dashboard.jl /tmp/saaq_normalized/ /tmp/reports/
```
Sources: [README.md:21-23](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:54-55](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md), [README.md:120-132](https://github.com/rmems/Surrogate_Viz.jl/blob/main/README.md)

## Summary

The SAAQ 1.5 Validation Dashboard serves as the primary verification layer for `Surrogate_Viz.jl`, ensuring that telemetry emitted by the Rust simulator aligns with symbolic regression discoveries.

---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
