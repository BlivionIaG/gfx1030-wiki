# Building the Images

This page answers which repo builds which image.

Hub [`blivioniag/vllm-rdna:v0.31.0-extras`](https://hub.docker.com/r/blivioniag/vllm-rdna) (11 Oct 2026, ROCm 7.14 / torch 2.12 / Triton 3.7.1) came from [`opengfx1030/vllm-rdna-docker`](https://github.com/opengfx1030/vllm-rdna-docker) (moved from [`BlivionIaG/vllm-rdna-docker`](https://github.com/BlivionIaG/vllm-rdna-docker)). That bake repo is the historical Hub path.

Current tip images are **not** built there. The fork README at [`4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/README.md) says application images publish from `docker/Dockerfile.rdna` in [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) to `ghcr.io/opengfx1030/vllm-rdna`, and that `vllm-rdna-docker` is not involved in those builds. [`Dockerfile.rdna` @ `4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/docker/Dockerfile.rdna) bases on `docker.io/blivioniag/rocm-rdna:7.14.0`. The image workflow still sets `ROCM_VERSION: 10.2.0` ([workflow @ `4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/.github/workflows/docker-image.yml)); that label is not the Dockerfile base.

`#announcements` (11 Oct 2026): Hub **`v0.31.0-extras`** is the current published extras bake
(ROCm 7.14 / torch 2.12 / Triton 3.7.1; Flash-Next MTP-2 served). The Sep 14–15 note about a
pending **0.28** bake is **historical** — that line shipped as `v0.28.0-extras` and is now
superseded by 0.31. Stay on Triton **3.7.1** with torch **2.12.0+rocm7.14.0**. That pin is the fork README install block. [Triton 3.9.0](https://github.com/triton-lang/triton/releases/tag/v3.9.0) drops gfx10. `#vllm-rdna` (15 Dec): a CI base-image rebuild with newer Triton failed `causal_conv1d.py` (`unsupported target: 'gfx1030'`). Do not bump Triton past **3.8**. See [troubleshooting](../troubleshooting/vllm.md#triton-unsupported-target-gfx1030).

`#vllm-rdna` (1 Nov 2026): the **source** repo also publishes
`ghcr.io/opengfx1030/vllm-rdna:nightly` from
[`.github/workflows/docker-image.yml`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/.github/workflows/docker-image.yml)
(`docker/Dockerfile.rdna`). That is a **HEAD snapshot**, not a new `vllm-rdna-docker` Hub
bake — [Running](running.md#ghcr-nightly). Merged
[`#189`](https://github.com/opengfx1030/vllm-rdna/pull/189) (16 Nov): that Dockerfile now
builds [`opengfx1030/vllm-gguf-plugin`](https://github.com/opengfx1030/vllm-gguf-plugin)
for **gfx1030** (pinned `GGUF_PLUGIN_REF`) so `flashnext-gguf-mtp0` works in the image.
[`#198`](https://github.com/opengfx1030/vllm-rdna/pull/198) (24 Nov): also
`:nightly-0.34.0-rocm7.14.0`. Git-tag **`:v0.34.0`** is 19 Nov (**no Inkling**). Current tip is [`4569f249`](https://github.com/opengfx1030/vllm-rdna/commit/4569f249bdfbecd2959912cdd384e5a457fbafca), not `#232`. [`#245`](https://github.com/opengfx1030/vllm-rdna/pull/245)
(29 Nov) builds release `vllm-rs` into `Dockerfile.rdna` and wires wheel SDK
`LD_LIBRARY_PATH` so `RUST_FRONTEND=1` recipes resolve in the image.

## Layout of the Hub bake repo

These files are [`opengfx1030/vllm-rdna-docker`](https://github.com/opengfx1030/vllm-rdna-docker), the October Hub path. They are not `docker/Dockerfile.rdna` in the fork.

| File | Purpose |
|---|---|
| `Dockerfile.base` | The ROCm + PyTorch + Triton base (`rocm-rdna`). |
| `Dockerfile.vllm` | Clones and builds vLLM on top of a base image (`vllm-rdna`). |
| `docker-bake.hcl` | **Source of truth** — defines every target, tag, and build arg. |
| `patches/*.patch` | RDNA-specific fixes applied after the vLLM clone. |
| `.github/workflows/build.yml` | CI: builds on tag push (`v*`) and manual dispatch. |

The seven RDNA archs `gfx1030;gfx1100;gfx1101;gfx1150;gfx1151;gfx1200;gfx1201` are baked into every image
via `PYTORCH_ROCM_ARCH`.

## Build locally

Everything runs through stock `docker buildx bake`:

```bash
# Build everything (bases + vLLM images)
docker buildx bake --file docker-bake.hcl all

# Just the base images, or just the vLLM images
docker buildx bake --file docker-bake.hcl all-bases
docker buildx bake --file docker-bake.hcl all-vllm

# A single target
docker buildx bake --file docker-bake.hcl vllm-0271-rocm720

# Print the plan without building
docker buildx bake --file docker-bake.hcl --print all
```

Targets are named `vllm-<source>-<base>`, e.g. `vllm-0271-rocm720`, `vllm-0271-rocm720-extras`. Groups:
`all`, `all-bases`, `all-vllm`.

## Key build arguments (`Dockerfile.vllm`)

Set per-target in `docker-bake.hcl`:

| ARG | Purpose |
|---|---|
| `BASE_IMAGE` | Published base image, e.g. `blivioniag/rocm-rdna:7.2.0`. |
| `VLLM_REPOSITORY` / `VLLM_REF` | vLLM clone URL and git ref (tag or branch). Current extras bakes (`v0.28.0-extras`, `v0.31.0-extras`) clone [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) @ `rdna_extras`. Older `v0.26` / `v0.27.1-extras*` targets still point at the removed personal `BlivionIaG/vllm` @ `rdna2_extras` clone (404 today). |
| `VLLM_COMMIT` | Full 40-char commit; the build fails if `HEAD` doesn't match (reproducibility). |
| `VLLM_VARIANT` | `upstream` or `extras-fork` (recorded as an image label). |
| `PYTORCH_ROCM_ARCH` | Semicolon-joined gfx targets. |
| `TORCH_BACKEND` | `uv --torch-backend` value, e.g. `rocm7.2`. |
| `FLASH_ATTENTION_INSTALL` | `base` \| `vllm` \| `none`, plus `FLASH_ATTENTION_REPO` / `_REF`. |
| `USE_SCCACHE` | `1` to wrap HIP compilation in sccache (base must also be built with it). |
| `VLLM_PATCH_FILE` | A `.patch` in `patches/` applied after the clone (empty = none). |

## The `patches/` directory

vLLM occasionally needs small RDNA fixes (e.g. platform detection so consumer Radeon cards are picked up).
The repo keeps these as versioned diffs, for example:

- `patches/v0.26.0-rocm-platforms.patch`
- `patches/v0.27.1-rocm-platform-detect.patch`
- `patches/v0.27.1-amdsmi-wrapper-guard.patch`
- `patches/v0.27.1-extras-*.patch`

To add one for a new vLLM release: reproduce the fix against a fresh clone, `git diff` the changed
file(s) into `patches/`, verify it applies against a clean checkout of that tag, then point the target's
`VLLM_PATCH_FILE` at it.

## Adding a new base or vLLM source

- **New base:** copy a `target "base-<id>"` block, set the ROCm/PyTorch/Triton versions and index URL,
  and add the id to `all-bases` + `all-vllm`.
- **New vLLM source:** add a `target "vllm-<source>-<base>"` block per base with `VLLM_REPOSITORY`,
  `VLLM_REF`, `VLLM_COMMIT`, `VLLM_VARIANT`, `IMAGE_TAG`, and add the ids to `all-vllm`.

See the [`vllm-rdna-docker` README](https://github.com/opengfx1030/vllm-rdna-docker) for the full,
authoritative instructions.

## CI

`.github/workflows/build.yml` builds and pushes to `docker.io/blivioniag/` on tag push (`v*`), and
supports manual dispatch of a single target (optionally pushing). It uses stock `docker/setup-buildx`,
`docker/login`, `docker/metadata`, and `docker/bake` actions with GitHub Actions cache.
