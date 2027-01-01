# Choose a stack

This page answers which engine to start with on a V620 (Navi 21, gfx1030, 32 GB).

Owner decision **2026-12-24**, recorded on the silicon lock ([rdna-hip-wiki `radiance-libgfx1030.md` @ `b6b265df`](https://github.com/BlivionIaG/rdna-hip-wiki/blob/b6b265dfaec8e34a314e80da94efba4963d712a6/silicon/hip-craft/radiance-libgfx1030.md)):

| Role | Engine |
|---|---|
| Main gfx1030 inference engine | [`opengfx1030/radiance`](https://github.com/opengfx1030/radiance) branch `gfx1030`, `libgfx1030`. [Radiance](./radiance.md). |
| Custom engine | [`BlivionIaG/hix2`](https://github.com/BlivionIaG/hix2). Zero-ROCm Zig on `/dev/kfd` AQL. [hix2](./hix2.md). |
| Secondary vLLM path | [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras` tip [`4569f249`](https://github.com/opengfx1030/vllm-rdna/commit/4569f249bdfbecd2959912cdd384e5a457fbafca). [vLLM](./vllm/overview.md). |
| GGUF / llama.cpp | [`edwinbrowwn/llama.cpp-rdna2`](https://github.com/edwinbrowwn/llama.cpp-rdna2) for multi-GPU GGUF. [llama.cpp](./llama-cpp/overview.md). |

vLLM recipe rows below stay the vLLM path. They are not the default engine.

gfx1030 has no WMMA and no `v_dot2_f32_bf16`. The vLLM fork’s W4A16 decode kernel uses `v_dot2_f32_f16` ([`q_gemm_rdna2.cu` @ `32d4cd85`](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/csrc/rocm/q_gemm_rdna2.cu)). That kernel pin is the 4 Dec audit, not the 15 Dec tip.

vLLM serve pin stays **ROCm 7.14 / torch 2.12.0+rocm7.14.0 / Triton 3.7.1** ([README @ `4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/README.md)). Triton **3.9.0** dropped gfx10 ([release notes](https://github.com/triton-lang/triton/releases/tag/v3.9.0)). Stay at or below **3.8**.

```mermaid
flowchart TD
  start["Job on V620"] --> gguf{"GGUF, one stream, or weights must sit in host RAM?"}
  gguf -->|yes| llama["llama.cpp RDNA2 fork"]
  gguf -->|no| role{"Which engine?"}
  role -->|"default gfx1030 serve"| rad["Radiance gfx1030"]
  role -->|"custom Zig / no ROCm runtime"| hix["hix2"]
  role -->|"vLLM recipes"| vllm["vllm-rdna rdna_extras"]
  other["Strata or Cilla"] --> exp["Other HIP stacks. Not a default."]
```

## Which stack

| Workload | Prefer | Why |
|---|---|---|
| Default gfx1030 serve | **[Radiance](./radiance.md)** | Main engine since 2026-12-24. Tip [`581a9c1c`](https://github.com/opengfx1030/radiance/commit/581a9c1c0f8c48ea599f845569581f79a0c7dbf4). |
| Custom engine, no ROCm runtime | **[hix2](./hix2.md)** | README: `/dev/kfd`, Zig 0.17.1, V620 qualified. |
| GGUF, single stream, or CPU/RAM expert offload | **[llama.cpp](./llama-cpp/overview.md)** | Fork README launch path is `llama-server` plus `HSA_OVERRIDE_GFX_VERSION=10.3.0`. |
| vLLM recipes (`serve_rdna.sh`) | **[vLLM](./vllm/overview.md)** | Secondary path. Flash-Next file is `flashnext-mtp2` (TP=4). |
| Qwen3.8 Flash-Next on **4×** V620, vLLM | **vLLM** `RECIPE=flashnext-mtp2` | [recipe @ `32d4cd85`](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/tools/rdna/recipes/flashnext-mtp2.env). Radiance QFN path: [Radiance `#73`](./radiance.md#qfn-73). |
| Flash-Next on **3×**, vLLM | **vLLM** `flashnext-pp3` / `flashnext-pp3-mtp2` | TP=1, PP=3 in those env files. llama.cpp on 3 cards: [TP3 notes](./llama-cpp/rdna2-serving.md#notable-limits). Radiance TP3: [Radiance](./radiance.md). |
| Flash-Next on **2×** when experts do not fit, vLLM | **vLLM** `tools/rdna/mono/serve_offload.sh` or `flashnext-tp2-w8a8-offload-rust`, or llama.cpp RAM offload | Offload script is in the vLLM tree. |
| Inkling-2-Mini, vLLM | **vLLM** `inkling2-mini-tp1` (32 GB) or `-tp1-offload` (16 GB) | Recipes in `tools/rdna/recipes/`. |
| Hy4-flash HI2 on **4×**, vLLM | **vLLM** `hy4-flash-hi2-tp4-rust` | [Hy4-flash](./vllm/hy4-flash.md). |
| Qwen4-35B-A3B, vLLM | **vLLM** after the 4 Dec pin | `qwen4-35b-mtp2` on **4×**. HI2 v5/v6: `qwen4-35b-hi2-tp1` / `-tp2`. **Not** Hub. [Qwen4](./vllm/qwen4.md). |
| Strata, Cilla | **Other HIP** | Not Radiance, not hix2, not `rdna_extras` recipes. [verification](./reference/verification.md). |

New to the cards? [Getting started](./setup/getting-started.md), then [Radiance](./radiance.md). Multi-GPU tensor parallel wants [PCIe P2P](./tuning/p2p.md).

## What fits well on V620 {#what-fits-well-on-v620}

| Workload | What the trees support |
|---|---|
| **MoE** (Qwen3.6 35B-A3B class, Flash-Next, Inkling) | Radiance `.rad` packs, hix2 README models, or the vLLM recipes above. vLLM dense prefill stays on vector ALUs (`v_dot2_f32_f16` / `v_dot4` sdot4). |
| **Qwen4-35B-A3B** | Official [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B). vLLM recipes after the 4 Dec pin — [Qwen4](./vllm/qwen4.md). Radiance **1×** IQ4R-V4 community path: [Radiance](./radiance.md#qwen4-iq4r-v4). hix2 README lists Qwen4 HI2 v5/v6/v7. |
| **Inkling-2-Mini** | vLLM `inkling2-mini-tp1` and HI2 siblings. Not a Hub `v0.31.0-extras` image. hix2 README: `HI2 v4.1`. hix2 **HI2 v7** Inkling is **TP=1 only** (`UnsupportedHi2V7TpSharding`) — [hix2](./hix2.md#inkling-hi2-v7). |
| Dense **27B** | vLLM `27b-awq` (TP=4) and the TP=1 / TP=2 siblings. |
| **Flash-Next** | vLLM TP=4 recipe. Radiance `#73` / tip `581a9c1c`. Not a 1-card vLLM file. |
| **GLM-5.3-Flash** / DeepSeek-class | No 1-card vLLM recipe in `tools/rdna/recipes/`. In-tree `dsv4-flash` is TP=4 and still needs a check on your host. Radiance DeepSeek: [Radiance](./radiance.md#deepseek). hix2 README: DeepSeek-V4.1. |
| ComfyUI / bf16 image models | Poor fit on **vLLM**: the fork launcher always passes `--dtype float16`. Radiance image/TTS: [Radiance](./radiance.md#image-video-audio). |

## Next

- [Getting started](./setup/getting-started.md)
- [Radiance](./radiance.md)
- [hix2](./hix2.md)
- [vLLM recipes](./vllm/recipes.md)
- [llama.cpp overview](./llama-cpp/overview.md)
