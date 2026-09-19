# Surrogate_Viz.jl

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Surrogate_Viz.jl?branch=main)

Julia-based SymbolicRegression + visualization workbench for corinth-canal SAAQ telemetry. Ingests SAAQ / grok-ozempic bundles, normalizes to CSV, and builds validation dashboards.

| | |
|--|--|
| **Tip (main)** | `1a0d559` |
| **Repo** | https://github.com/rmems/Surrogate_Viz.jl |
| **Live wiki** | https://github.com/rmems/Surrogate_Viz.jl/wiki |
| **Cubic AI Wiki** | https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl |
| **Related** | [corinth-canal](https://github.com/rmems/corinth-canal) |

## Attribution

- **Maintained by:** Grok Build: Grok 4.5 (high)
- **Primary outline source:** Cubic AI Wiki — mirrored into this GitHub wiki
- **Package source of truth:** https://github.com/rmems/Surrogate_Viz.jl @ `1a0d559`

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Getting Started](Getting-Started) | Cubic `pg-home` |
| [Project Structure](Project-Structure) | Cubic `pg-project-structure` |
| [Corinth-Canal Separation](Corinth-Canal-Separation) | Cubic `pg-corinth-canal-separation` |
| [Architecture Overview](Architecture-Overview) | Cubic `pg-architecture-overview` |
| [Compute Backends](Compute-Backends) | Cubic `pg-compute-backends` |
| [CUDA Acceleration](CUDA-Acceleration) | Cubic `pg-cuda-kernels` |
| [SAAQ Bundle Ingestion](SAAQ-Bundle-Ingestion) | Cubic `pg-saaq-bundle-ingestion` |
| [Grok-Ozempic Bundle Ingestion](Grok-Ozempic-Bundle-Ingestion) | Cubic `pg-grok-ozempic-ingestion` |
| [Data Normalization to CSV](Data-Normalization-to-CSV) | Cubic `pg-data-normalization` |
| [Importing Corinth Runs](Importing-Corinth-Runs) | Cubic `pg-importing-corinth-runs` |

## All pages

- [Getting Started](Getting-Started)
- [Project Structure](Project-Structure)
- [Corinth-Canal Separation](Corinth-Canal-Separation)
- [Architecture Overview](Architecture-Overview)
- [Compute Backends](Compute-Backends)
- [CUDA Acceleration](CUDA-Acceleration)
- [SAAQ Bundle Ingestion](SAAQ-Bundle-Ingestion)
- [Grok-Ozempic Bundle Ingestion](Grok-Ozempic-Bundle-Ingestion)
- [Data Normalization to CSV](Data-Normalization-to-CSV)
- [Importing Corinth Runs](Importing-Corinth-Runs)
- [Telemetry Schema](Telemetry-Schema)
- [Symbolic Regression Workbench](Symbolic-Regression-Workbench)
- [Latent Space Discovery](Latent-Space-Discovery)
- [Paired Run Mechanics](Paired-Run-Mechanics)
- [Full Lineup Comparison](Full-Lineup-Comparison)
- [Routing Entropy](Routing-Entropy)
- [Biological SNN & L2 Normalization](Biological-SNN-and-L2-Normalization)
- [Walker Routing Concepts](Walker-Routing-Concepts)
- [MoE Target Models](MoE-Target-Models)
- [Static HTML Dashboards](Static-HTML-Dashboards)
- [SAAQ 1.5 Validation Dashboard](SAAQ-15-Validation-Dashboard)
- [Latent Space Plotting](Latent-Space-Plotting)
- [SAAQ Validation CLI](SAAQ-Validation-CLI)
- [Grok-Ozempic CLI](Grok-Ozempic-CLI)
- [Test Suite Overview](Test-Suite-Overview)
- [Troubleshooting & Fixes](Troubleshooting-and-Fixes)
- [Label Registry](Label-Registry) *(new, #56)*
- [CI, Docker, and Runners](CI-Docker-and-Runners) *(new)*

## Quick start

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. -e 'using Pkg; Pkg.test()'
```

## Sources

- Package: https://github.com/rmems/Surrogate_Viz.jl @ `1a0d559`
- Cubic AI Wiki: https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl
- Mirrored by: Grok Build: Grok 4.5 (high)


---

*Last updated: 2026-09-17*
*Updated by: KAI (wiki refresh)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/Surrogate_Viz.jl) · package tip `1a0d559`*
