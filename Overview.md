# Overview

Hub for **Surrogate_Viz.jl**, the Julia SymbolicRegression and visualisation workbench for corinth-canal SAAQ telemetry and grok-ozempic validation bundles.

| | |
|--|--|
| **Repo** | https://github.com/rmems/Surrogate_Viz.jl |
| **Package tip** | `5128175` (no `version` in `Project.toml`) |
| **Julia** | 1.12 |

## Start here

- [Home](Home)
- [Getting Started](Getting-Started)
- [Project Structure](Project-Structure)
- [Architecture Overview](Architecture-Overview)
- [Compute Backends](Compute-Backends) / [CUDA Acceleration](CUDA-Acceleration)
- [Symbolic Regression Workbench](Symbolic-Regression-Workbench)

## Mission

Read artifacts from corinth-canal and grok-ozempic without writing back to them. Normalise them into `runs`, `metrics` and `warnings` tables, and produce PNG and HTML dashboards plus SymbolicRegression Pareto fronts under `outputs/`. Per the script headers, only `SAAQ_quality_discovery.jl` fits a measured target. `SAAQ_latent_discovery.jl` fits a formula-generated column, and `SAAQ_discovery.jl` uses a synthetic proxy.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
