# CI, Docker, and Runners

How this repo's CI is split between GitHub-hosted runners and the self-hosted
GPU runner — and why. **Source:** `.github/workflows/julia.yml`,
and `.github/RUNNER.md`.

## What runs where

| Job | Workflow | Runner | GPU? |
|-----|----------|--------|------|
| `test-cpu` | `julia.yml` | `ubuntu-latest` | no |
| `test` | `julia.yml` | self-hosted (`Surrogate-Viz-sm120`) | yes — adds CUDA, runs the CUDA testset |
| `gpu-preflight` | `julia.yml` | self-hosted | yes — host + container `nvidia-smi` |
| `cuda-visuals` | `julia.yml` | self-hosted | yes. Runs `.github/scripts/run_cuda_visuals.sh` in `nvidia/cuda:13.2.0-devel-ubuntu22.04` with Julia 1.12.0: asserts `CUDA.functional()`, runs walker density, path raster and spike overlay on 100 synthetic ticks (#63), then renders `plot_latent_space.jl` under `xvfb-run` |

**GPU jobs use the self-hosted runner.** The hosted CPU job remains the path for fork PRs.

`test-cpu` is the only job that runs for **fork** pull requests, and the only
one whose result can be trusted as a gate on external contributions.

## Runner details (`.github/RUNNER.md`)

- Labels: `self-hosted, Linux, X64, GPU, docker, julia-cuda, sm120`
- Mode: persistent (ephemeral off), supervised by a systemd **user** service
  `github-runner-surrogate-viz` — no root, no `sudo`
- The doc records the threat model: what the fork-protection controls do and
  do **not** cover (closes #44's documentation criterion)

## Docker use in CI

Docker remains part of GPU preflight and CUDA visual testing in `julia.yml`. Standalone image build and publish workflows were removed.

## Toolchain

- **Julia:** 1.12 (`[compat]` in `Project.toml`)
- **CUDA:** `CUDA.jl` 6.1 as a weakdep, `CUDABackendExt` extension; optional at
  runtime with announced CPU fallback — see [Compute Backends](Compute-Backends)

## Related

- [Test Suite Overview](Test-Suite-Overview)
- [Getting Started](Getting-Started)
- [Compute Backends](Compute-Backends)

## Self-hosted job guard

`test`, `gpu-preflight` and `cuda-visuals` run only on `push`, or on pull requests whose head repo is this repository (`github.event.pull_request.head.repo.full_name == github.repository`). The `test` job sets `JULIA_DEPOT_PATH=${RUNNER_TEMP}/julia_depot` through `$GITHUB_ENV`, so every job gets a fresh depot. It then runs `Pkg.instantiate(); Pkg.add("CUDA")` and `Pkg.test()`.

---

*Last updated: 2026-10-15*
*Sources: package tip `5128175` (main; julia = "1.12")*

## Current CI and runner topology

The standalone Docker build and publish workflows were removed. The Julia workflow still defines GPU/Docker preflight and GPU test jobs for the self-hosted environment. A scheduled runner check detects jobs stalled in the queue. Consult the workflow and runner guide for eligibility and the distinction between hosted checks and maintainer-controlled GPU execution.

[.github/workflows/julia.yml](https://github.com/rmems/Surrogate_Viz.jl/blob/5b1cf698a79984cf0028e6e3fdc5e3aa2ffb154a/.github/workflows/julia.yml) | [.github/RUNNER.md](https://github.com/rmems/Surrogate_Viz.jl/blob/5b1cf698a79984cf0028e6e3fdc5e3aa2ffb154a/.github/RUNNER.md)
