# Surrogate_Viz.jl

![Layered translucent latent-space contours with tiny trajectories sweeping across a qualitative field](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Surrogate_Viz.jl?branch=main)

Julia workbench for **SymbolicRegression and visualisation of corinth-canal SAAQ telemetry**. It ingests SAAQ and grok-ozempic bundles, normalises them to CSV tables, builds dashboards, renders walker-routing PNGs (with optional CUDA kernels), and runs three SR drivers.

| | |
|--|--|
| **Tip (main)** | `5128175` |
| **Package** | `Surrogate_Viz` (uuid `0e7d9c34-…`). `Project.toml` has **no `version` field**. |
| **Julia** | `julia = "1.12"`; CI uses `"1.12"`, and the GPU container uses 1.12.0 |
| **CUDA** | optional weakdep (`CUDA = "6.1"`) → `ext/CUDABackendExt.jl` |
| **Repo** | https://github.com/rmems/Surrogate_Viz.jl |
| **Related** | [corinth-canal](https://github.com/rmems/corinth-canal), [grok-ozempic](https://github.com/rmems/grok-ozempic) |

## What changed since `1a0d559`

- **#63 `ea6b086`: CUDA path raster and spike overlay.** Adds `prepare_path_raster`, `prepare_spike_overlay` and `is_finite_visual` (exported), with CPU kernels in `src/kernels.jl` and `raster2d_kernel!` / `spike2d_kernel!` in the extension. `plot_latent_space.jl` now draws a three-panel PNG and takes an optional latent CSV for a firing-rate overlay. The `cuda-visuals` CI job asserts all three kernels. See [CUDA Acceleration](CUDA-Acceleration) and [Latent Space Plotting](Latent-Space-Plotting).
- **#64 `5128175`: `SAAQ_quality_discovery.jl`.** SR against a measured `reconstruction_cosine` target from the grok-ozempic τ sweep, which avoids the latent script's circular fit. See [SAAQ Quality Discovery](SAAQ-Quality-Discovery).

## Quick start

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. -e 'using Pkg; Pkg.test()'
julia plot_latent_space.jl data/math_logic_tick_telemetry.txt map_olmoe_math_logic.png
```

## Pages

**Start:** [Overview](Overview) · [Getting Started](Getting-Started) · [Project Structure](Project-Structure) · [Architecture Overview](Architecture-Overview) · [Corinth-Canal Separation](Corinth-Canal-Separation)

**Compute:** [Compute Backends](Compute-Backends) · [CUDA Acceleration](CUDA-Acceleration)

**Data:** [SAAQ Bundle Ingestion](SAAQ-Bundle-Ingestion) · [Grok-Ozempic Bundle Ingestion](Grok-Ozempic-Bundle-Ingestion) · [Data Normalization to CSV](Data-Normalization-to-CSV) · [Importing Corinth Runs](Importing-Corinth-Runs) · [Telemetry Schema](Telemetry-Schema)

**Discovery:** [Symbolic Regression Workbench](Symbolic-Regression-Workbench) · [Latent Space Discovery](Latent-Space-Discovery) · [SAAQ Quality Discovery](SAAQ-Quality-Discovery)

**Analysis and dashboards:** [Paired Run Mechanics](Paired-Run-Mechanics) · [Full Lineup Comparison](Full-Lineup-Comparison) · [Static HTML Dashboards](Static-HTML-Dashboards) · [SAAQ 1.5 Validation Dashboard](SAAQ-15-Validation-Dashboard) · [Latent Space Plotting](Latent-Space-Plotting)

**Concepts:** [Routing Entropy](Routing-Entropy) · [Biological SNN & L2 Normalization](Biological-SNN-and-L2-Normalization) · [Walker Routing Concepts](Walker-Routing-Concepts) · [MoE Target Models](MoE-Target-Models) · [Label Registry](Label-Registry)

**CLIs and operations:** [SAAQ Validation CLI](SAAQ-Validation-CLI) · [Grok-Ozempic CLI](Grok-Ozempic-CLI) · [Test Suite Overview](Test-Suite-Overview) · [CI, Docker, and Runners](CI-Docker-and-Runners) · [Troubleshooting & Fixes](Troubleshooting-and-Fixes)

---

*Last updated: 2026-10-15*
*Sources: package tip `5128175` (main; no version in Project.toml; julia = "1.12")*

## Latest documentation refresh

- [Current CI and runner topology](CI-Docker-and-Runners#current-ci-and-runner-topology)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Surrogate_Viz.jl?branch=main)
- [Repository revision reviewed](https://github.com/rmems/Surrogate_Viz.jl/tree/5b1cf698a79984cf0028e6e3fdc5e3aa2ffb154a)

*Wiki updates by Codex (OpenAI).*
