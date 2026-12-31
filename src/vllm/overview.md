# vLLM on RDNA — Overview

This page answers where to start the **secondary** vLLM path on gfx1030, and how a recipe becomes a kernel. Main engine: [Radiance](../radiance.md). Custom engine: [hix2](../hix2.md).

Not sure which engine? Start with [Choose a stack](../choose-a-stack.md).

Two ways to run the fork [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`:

- Hub [`blivioniag/vllm-rdna:v0.31.0-extras`](https://hub.docker.com/r/blivioniag/vllm-rdna) — the 11 Oct 2026 extras bake (ROCm 7.14, torch 2.12, Triton 3.7.1). It is not the current tip.
- Tip [`4569f249`](https://github.com/opengfx1030/vllm-rdna/commit/4569f249bdfbecd2959912cdd384e5a457fbafca) (vLLM 0.34.0 + RDNA port; restores the 7.14.0 base) via GHCR `nightly` or a [host venv](./host-venv.md). Kernel audit pin [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123) stays on [Fork](./fork.md).

```mermaid
flowchart LR
  recipe["recipes/NAME.env"] --> serve["serve_rdna.sh"]
  serve --> engine["api_server or cli serve"]
  engine --> dec["Decode: fdot2 W4A16, QSA HIP or FA-RDNA2"]
  engine --> pre["Prefill: prefill GEMM or W4A8 sdot4, QSA split-K stays Triton"]
```

Detail and file links: [Fork](./fork.md#kernel-dispatch-on-gfx1030). Pin stays ROCm 7.14 / torch 2.12.0+rocm7.14.0 / Triton 3.7.1. Library `VLLM_RDNA_AR` stays 0. EXL3 stays mul1. APC stays off on a command you write yourself.

## Where to start

| Goal | Page |
|---|---|
| **First serve on a V620** (Docker or fork + launcher) | [Onboard on V620](./onboarding.md) |
| Pull an image and run your first model | [Running (Docker)](./running.md) |
| Which image / model / card count (27B, presets) | [Recipes](./recipes.md) |
| Inkling-2-Mini (HEAD recipes, not Hub 0.31) | [Inkling-2-Mini](./inkling.md) |
| Hy4-flash HI2 (`RECIPE=hy4-flash-hi2-tp4-rust`, HEAD `#253`/`#258`) | [Hy4-flash](./hy4-flash.md) |
| Qwen4-35B-A3B (after the 4 Dec pin, `#264`–`#270`) | [Qwen4](./qwen4.md) |
| GLM-5.3-Flash on 8× (local 0.30 fork) | [Recipes — GLM-5.3-Flash](./recipes.md#glm-53-flash) |
| Qwen3.8 Flash-Next (benchmarks and serve lines) | [Flash-Next](./flash-next.md) |
| Flash-Next MonoKernel (`--monokernel`, HEAD) | [MonoKernel](./flash-next-serve.md#flash-next-monokernel) |
| Flash-Next DFlash2 (`RECIPE=flashnext-dflash2`, HEAD) | [DFlash2](./flash-next-serve.md#flash-next-dflash2) |
| Flash-Next LeapQuant (`RECIPE=flashnext-leapquant-mtp2`, HEAD `#168`/`#170`) | [LeapQuant](./flash-next-serve.md#flash-next-leapquant) |
| Flash-Next GGUF (`RECIPE=flashnext-gguf-mtp0`, HEAD `#169`/`#189`) | [GGUF](./flash-next-serve.md#flash-next-gguf) |
| Flash-Next FITQ (`flashnext-fitq-mtp0`, `flashnext-fitq-dflash2`, `#261`/`#263`) | [Serve scripts](./serve-scripts.md) |
| 2× 27B HI2 (`RECIPE=27b-hi2-tp2`, HEAD `#171`) | [Quantization](./quantization.md) / [serve scripts](./serve-scripts.md) |
| Flash-Next **2×** expert offload (`serve_offload.sh`, HEAD `#146`) | [2× MoE offload](./flash-next-serve.md#flash-next-2x-moe-offload) |
| Env vars, CUDA graphs, Docker Compose | [Configuration](./configuration.md) |
| GPTQ vs AWQ, KV cache, MTP, INT4 | [Quantization](./quantization.md) |
| Custom RDNA2 HIP kernels (`-extras`) | [vLLM forks](./fork.md) |
| What shipped vs HEAD vs backlog | [Fork progress](./fork-progress.md) |
| Which fork is official vs historical | [Fork landscape](./fork.md#fork-landscape) |
| Host `uv` venv (pin ROCm 7.14 / torch 2.12 / Triton 3.7.1) | [Host venv](./host-venv.md) |
| One launcher for Flash-Next / 27B / EXL3 (`serve_rdna.sh`) | [Serve scripts](./serve-scripts.md) |
| Rebuild or extend Docker images | [Building images](./images.md) |
| Something broke | [vLLM troubleshooting](../troubleshooting/vllm.md) |

## Image variants

| Variant | When to use |
|---|---|
| `v0.31.0-extras` / `v0.31.0-extras-rocm7.14.0` | Official extras on **vLLM 0.31.0** — [`rdna_extras`](./fork.md#the-rdna_extras-fork). `#announcements` (11 Oct 2026): published Hub extras bake (ROCm 7.14). Flash-Next MTP-2 (BF16 + INT4-disk) served from this tag. Same digest under both names. Start at [Onboard](./onboarding.md). Not the wiki default engine. |
| `v0.28.0-extras` / `v0.27.1-extras*` | Historical extras bakes. Source for 0.28 is [`rdna_extra/v0.28.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.28.0). Keep for A/B only. |
| `v0.27.1` / `v0.27.1-rocm7.14.0` | Stock upstream vLLM — baseline or comparison. `#vllm-rdna` Sep 24: plain **`v0.27.1-rocm7.14.0`** is **stale / removable**; prefer `-extras` or [host venv](./host-venv.md). |

Image tags are **refreshed in place** when fixes land — always `docker pull` before debugging. Confirm your
`-extras` image includes the latest extras commits (AWQ dispatch, GDN HIP, TP graph fix).
`#vllm-rdna` (Aug 31 2026): `blivioniag/vllm-rdna:v0.27.1-extras` was refreshed again — re-pull even if
you already had that tag.

> **vLLM source:** [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras` tip [`4569f249`](https://github.com/opengfx1030/vllm-rdna/commit/4569f249bdfbecd2959912cdd384e5a457fbafca) (README: upstream **v0.34.0**). Kernel audit pin remains [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123). Hub **`v0.31.0-extras`** is the October bake. First serve: [Onboard](./onboarding.md). Leapdragon’s Flash-Next container is not the kernel tree. Details: [Fork landscape](./fork.md#fork-landscape).
>
> **Upstream vLLM:** Official GPU docs still omit Navi 21 / gfx1030. Use this fork until they do.

## Related

- [Choose a stack](../choose-a-stack.md) — Radiance, hix2, vLLM, llama.cpp.
- [Flash-Next](./flash-next.md) — card counts, AutoRound, and serve lines.
- [Multi-GPU PCIe P2P](../tuning/p2p.md) — important for tensor parallel.
- [Environment variables](../reference/env-vars.md) — cheat-sheet.
- [Community recipe book](https://github.com/leapdragon/vllm-rdna2-recipe) (mirror
  [`opengfx1030/vllm-rdna2-recipe`](https://github.com/opengfx1030/vllm-rdna2-recipe)) — presets,
  patches, concurrent MTP PRs.
