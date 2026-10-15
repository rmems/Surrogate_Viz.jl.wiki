# CI, Docker, and Runners

How this repo's CI is split between GitHub-hosted runners and the self-hosted
GPU runner — and why. **Source:** `.github/workflows/julia.yml`,
`docker-build.yml`, `docker-publish.yml`, and `.github/RUNNER.md`.

## What runs where

| Job | Workflow | Runner | GPU? |
|-----|----------|--------|------|
| `test-cpu` | `julia.yml` | `ubuntu-latest` | no |
| `test` | `julia.yml` | self-hosted (`Surrogate-Viz-sm120`) | yes — adds CUDA, runs the CUDA testset |
| `gpu-preflight` | `julia.yml` | self-hosted | yes — host + container `nvidia-smi` |
| `cuda-visuals` | `julia.yml` | self-hosted | yes. Runs `.github/scripts/run_cuda_visuals.sh` in `nvidia/cuda:13.2.0-devel-ubuntu22.04` with Julia 1.12.0: asserts `CUDA.functional()`, runs walker density, path raster and spike overlay on 100 synthetic ticks (#63), then renders `plot_latent_space.jl` under `xvfb-run` |
| `build` | `docker-build.yml` (pull requests to any branch, same-repo only; builds, `push: false`) | `ubuntu-latest` | no |
| `publish` | `docker-publish.yml` (push to `main`) | `ubuntu-latest` | no |

**Only GPU jobs run on the self-hosted host** (#50). The Docker jobs were moved
to GitHub-hosted runners deliberately: building a CUDA image needs no GPU, and
keeping `packages: write` + a registry credential next to `Pkg.instantiate()`
(on a shared host with other repos' runner credentials on disk) was an
unnecessary exposure. The self-hosted host is an NVIDIA RTX 5080 (sm_120);
`julia.yml`'s Julia depot is scoped per job (#55), and **all actions are pinned
to commit SHAs** (#55).

`test-cpu` is the only job that runs for **fork** pull requests, and the only
one whose result can be trusted as a gate on external contributions.

## Runner details (`.github/RUNNER.md`)

- Labels: `self-hosted, Linux, X64, GPU, docker, julia-cuda, sm120`
- Mode: persistent (ephemeral off), supervised by a systemd **user** service
  `github-runner-surrogate-viz` — no root, no `sudo`
- The doc records the threat model: what the fork-protection controls do and
  do **not** cover (closes #44's documentation criterion)

## Docker images

- **Base:** `nvidia/cuda:${CUDA_VERSION}-devel-ubuntu22.04` + Julia 1.12 installed
  in-image (`Dockerfile`)
- **Publish:** GHCR only — `ghcr.io/rmems/surrogate_viz.jl:<sha>` and `:main`
  (`docker-publish.yml`, on `push` to `main`). **No Docker Hub** — the workflows
  do not publish there.
- The publish job's `docker/build-push-action` steps are themselves SHA-pinned.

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
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
