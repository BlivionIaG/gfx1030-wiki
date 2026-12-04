# RDNA2 fork — Overview

> **WIP:** See [Verification status](../reference/verification.md#llama-cpp-rdna2).

[`edwinbrowwn/llama.cpp-rdna2`](https://github.com/edwinbrowwn/llama.cpp-rdna2) is a community fork of
[llama.cpp](https://github.com/ggml-org/llama.cpp) with RDNA2-specific optimization work, developed on
**ROCm 7.14 / Ubuntu Server 26** and validated primarily on **four Radeon PRO V620 (`gfx1030`)** GPUs.
The focus is **tensor parallel (TP)** and **MMQ/MMVQ** (quantized matmul) kernels.

> Actively evolving and experimental. Treat throughput claims as needing your own matched before/after
> runs. See [Benchmarks](rdna2-benchmarks.md). `#llamacpp` (Sep 2026): **RDNA3 (`gfx11xx`) support**
> is landing on the fork soon — this wiki still focuses on `gfx1030` / V620 until that path is documented.

## What it does

A **native RDNA2 profile activates automatically at runtime** — unsupported models, shapes, quants, and
topologies fall back to stock llama.cpp. Headline areas:

- **MMQ / MMVQ:** RDNA2 expert-width MMQ, Q4_0 DOT8 MMVQ, MXFP4/NVFP4 native arithmetic, MTP/DFlash paths.
- **FlashAttention:** native tiled RDNA2 arithmetic/reductions.
- **Tensor parallel:** RCCL tuner + P2P all-reduce schedules, embedding-sharded LM head, TP4 P2P fusion.
- **Graph fusion:** ADD/RMSNorm, Q8_1 reuse, SwiGLU→Q8_1, GDN sibling projection (Qwen3.5/3.6 MoE).

### Optimization highlights (author-reported)

- **RCCL tensor-parallel all-reduce** — `GGML_CUDA_ALLREDUCE=nccl`; reported **+10% tgen / +20% prefill**
  on Qwen 122B.
- **DFlash2** speculative decoding with ngram helpers — see [Speculative decoding](rdna2-speculative.md).
- **RCCL autotuner**, parallel multi-GPU weight uploads, AMD checkpoint backports for Qwen.

See the fork's `README.md` and `docs/gfx1030-*` / `docs/rdna2-*` for the authoritative list.

## Requirements

- Linux, CMake, ROCm with HIP clang and **RCCL**.
- Validated path: four V620 / `gfx1030` with tensor splitting.
- Compatible main GGUF; optional DFlash/MTP draft GGUF.
- Fastest fork quants in `#llamacpp` / `#harnesses` are **Q4_0** and **Q8_0** (native MMVQ paths).
  Q6 / UD-Q4_K can be slower even when they "fit". **MXFP4** has been reported a bit faster than
  Q4_0 on some 27B runs — A/B on your cards.
- For GPU-side sampling paths, install **`hipcub-devel`** (package name varies by distro) before
  building — otherwise TOP_K / draft sampling falls back to CPU.

## Build

```bash
git clone https://github.com/edwinbrowwn/llama.cpp-rdna2.git
cd llama.cpp-rdna2
./scripts/build-rdna2-portable.sh
```

Override discovery when needed:

```bash
ROCM_PATH=/path/to/rocm TARGET_ARCH=gfx1030 BUILD_DIR=build ./scripts/build-rdna2-portable.sh
```

Maintainer helper for gfx1030 / ROCm 7.14: `scripts/build-rdna2-rocm.sh` (defaults: ROCm
`/opt/rocm/core-7.14`, target `gfx1030`).

## Other RDNA patch series

`#llamacpp` (29 Nov) pointed at
[`stew675/llama-cpp-rdna-boosts`](https://github.com/stew675/llama-cpp-rdna-boosts):
upstream llama.cpp plus a linear patch series (weekly rebase), not a long-lived
divergent fork. The project README marks **gfx1030 as best-effort**; RDNA3 /
RDNA3.5 / RDNA4 are the supported arches. `#llamacpp` (3 Dec): one **2× W6800 Pro**
host found the series **unstable** without extra config — Flash-Next was **slower
than vanilla** llama.cpp; Qwen 27B was only a little faster. That is **not** a
replacement for `edwinbrowwn/llama.cpp-rdna2` on V620. **Needs verify** if you try
it on gfx1030 — [resources](../meta/resources.md).

## Next steps

- [Benchmarks](rdna2-benchmarks.md) — author-reported numbers (PR #10 / #12 merged).
- [Serving](rdna2-serving.md) — launch commands and Docker.
- [Speculative decoding](rdna2-speculative.md) — DFlash2, MTP, ngram configs.
