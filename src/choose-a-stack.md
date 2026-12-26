# llama.cpp or vLLM

This page answers which engine to start with on a V620 (Navi 21, gfx1030, 32 GB) before you follow a recipe.

vLLM on this wiki means [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) branch `rdna_extras` at [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123) ([README](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/README.md)). llama.cpp multi-GPU work means [`edwinbrowwn/llama.cpp-rdna2`](https://github.com/edwinbrowwn/llama.cpp-rdna2) ([README](https://github.com/edwinbrowwn/llama.cpp-rdna2/blob/master/README.md)). Tok/s from chat, with no named receipt, are not copied here.

gfx1030 has no WMMA and no `v_dot2_f32_bf16`. The fork’s W4A16 decode kernel uses `v_dot2_f32_f16` ([`q_gemm_rdna2.cu`](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/csrc/rocm/q_gemm_rdna2.cu)). Dense prefill is the expensive part of a step. MoE and hybrid models spend less of the step there.

Locked advice this audit does not change: EXL3 **mul1**, W4A16 decode **fdot2**, library `VLLM_RDNA_AR` **0**, APC **off** on a serve you write yourself, and the pin **ROCm 7.14 / torch 2.12.0+rocm7.14.0 / Triton 3.7.1**. Recipe files may set all-reduce or prefix caching themselves; that is the file, not a new default.

```mermaid
flowchart TD
  start["Job on V620"] --> gguf{"GGUF, one stream, or weights must sit in host RAM?"}
  gguf -->|yes| llama["llama.cpp RDNA2 fork"]
  gguf -->|no| shape{"Card count and traffic"}
  shape -->|"4 cards, Flash-Next weights in VRAM"| fn["vLLM RECIPE=flashnext-mtp2"]
  shape -->|"3 cards"| pp3["vLLM flashnext-pp3 or flashnext-pp3-mtp2"]
  shape -->|"1 card Inkling or 27B"| small["vLLM inkling2-mini-tp1 or 27b-awq-tp1-rust, or llama.cpp GGUF"]
  shape -->|"many streams"| conc["vLLM"]
  other["Strata or Cilla"] --> exp["Experimental HIP stacks. Not a default."]
```

## Which stack

| Workload | Prefer | Why |
|---|---|---|
| GGUF, single stream, or CPU/RAM expert offload | **[llama.cpp](./llama-cpp/overview.md)** | Fork README launch path is `llama-server` plus `HSA_OVERRIDE_GFX_VERSION=10.3.0`. |
| Concurrent requests on weights that fit | **[vLLM](./vllm/overview.md)** | `serve_rdna.sh` plus a recipe. Flash-Next day-to-day file is `flashnext-mtp2` (TP=4). |
| Qwen3.8 Flash-Next on **4×** V620 | **vLLM** `RECIPE=flashnext-mtp2` | [recipe](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/tools/rdna/recipes/flashnext-mtp2.env). |
| Flash-Next on **3×** | **vLLM** `flashnext-pp3` / `flashnext-pp3-mtp2` | TP=1, PP=3 in those env files. llama.cpp on 3 cards: [TP3 notes](./llama-cpp/rdna2-serving.md#notable-limits). |
| Flash-Next on **2×** when experts do not fit | **vLLM** `tools/rdna/mono/serve_offload.sh` or `flashnext-tp2-w8a8-offload-rust`, or llama.cpp RAM offload | Offload script is in the tree. llama.cpp remains the GGUF offload path. |
| Inkling-2-Mini | **vLLM** `inkling2-mini-tp1` (32 GB) or `-tp1-offload` (16 GB) | Recipes in `tools/rdna/recipes/`. |
| Hy4-flash HI2 on **4×** | **vLLM** `hy4-flash-hi2-tp4-rust` | [Hy4-flash](./vllm/hy4-flash.md). |
| Qwen4-35B-A3B | **vLLM** after the 4 Dec pin | `qwen4-35b-mtp2` on **4×** (BF16 served as FP16). HI2 v5/v6: `qwen4-35b-hi2-tp1` / `-tp2`. **Not** Hub. [Qwen4](./vllm/qwen4.md). |
| Strata, Cilla, hix2, Radiance | **Experimental** | Not `rdna_extras` recipes. `#welp` (23–24 Dec): **hi2** is the quant format; **hix2** is the engine. Community: Strata on V620 is mainly Qwen; Mistral 5 Nano on Strata was a miss. [Radiance](./radiance.md). [hix2](./meta/resources.md). Strata and Cilla notes: [verification](./reference/verification.md). |

New to the cards? [RDNA2 serving](./llama-cpp/rdna2-serving.md), then [vLLM onboard](./vllm/onboarding.md) when you need the recipe launcher. Multi-GPU tensor parallel wants [PCIe P2P](./tuning/p2p.md).

## What fits well on V620 {#what-fits-well-on-v620}

| Workload | What the tree supports |
|---|---|
| **MoE** (Qwen3.6 35B-A3B class, Flash-Next, Inkling) | The recipes above. Dense prefill stays on vector ALUs (`v_dot2_f32_f16` / `v_dot4` sdot4), not matrix cores. |
| **Qwen4-35B-A3B** | Official [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B). vLLM recipes are after the 4 Dec pin — [Qwen4](./vllm/qwen4.md). Stock llama.cpp tok/s are **Community / Needs verify**. Radiance **1×** IQ4R-V4 community path: [Radiance](./radiance.md#qwen4-iq4r-v4). |
| **Inkling-2-Mini** | `inkling2-mini-tp1` and the HI2 siblings `inkling2-hi2-tp1` / `-tp2`. Not a Hub `v0.31.0-extras` image. |
| Dense **27B** | `27b-awq` (TP=4) and the TP=1 / TP=2 siblings. Prefill is the slow side of the step. |
| **Flash-Next** | TP=4 recipe. Not a 1-card file. |
| **GLM-5.3-Flash** / DeepSeek-class | No 1-card recipe in `tools/rdna/recipes/`. In-tree `dsv4-flash` is TP=4 and still needs a check on your host. Newer V4.1-Flash-1214 weights and the `7mxy/vllm-rdna` fork are **Needs verify** — [DeepSeek](./vllm/flash-next-serve.md#deepseek-v4-flash). Radiance `#26`/`#28`/`#34` are fork-source, not wiki-tested — [Radiance](./radiance.md#deepseek). |
| ComfyUI / bf16 image models | Poor fit on **vLLM**: the fork launcher always passes `--dtype float16` because gfx1030 has no BF16 dot. See [hardware](./setup/hardware.md). Experimental Radiance image/TTS path (DiT `#32`): [Radiance](./radiance.md#image-video-audio). |

## Next

- [Getting started](./setup/getting-started.md)
- [vLLM recipes](./vllm/recipes.md)
- [llama.cpp overview](./llama-cpp/overview.md)
- [Radiance](./radiance.md) — experimental gfx1030 HIP fork
