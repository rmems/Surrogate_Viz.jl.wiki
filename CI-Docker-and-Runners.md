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
| `cuda-visuals` | `julia.yml` | self-hosted | yes — CUDA visual kernels (Julia 1.12 in pinned `nvidia/cuda` container) |
| `build` | `docker-build.yml` | `ubuntu-latest` | no |
| `publish` | `docker-publish.yml` | `ubuntu-latest` | no |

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


---

*Last updated: 2026-09-16*
*Updated by: KAI (wiki refresh)*
*Sources: `.github/workflows/`, `.github/RUNNER.md`, `Dockerfile` @ package tip `1a0d559`*
