# vLLM fork progress (RDNA2 / gfx1030)

This page answers what is on `rdna_extras` today versus the October Hub bake, and which drafts are still not recipes.

Checked against [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras` tip [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123) (4 Dec 2026). Kernel paths and dispatch: [Fork](fork.md). Serve files: [Serve scripts](serve-scripts.md).

Tok/s that this wiki did not tie to a named receipt file are omitted. The old day-by-day Discord chronicle lived here and on [fork.md](fork.md); it is not repeated.

## How to read this

| Layer | What you get |
|---|---|
| **Hub `v0.31.0-extras`** (11 Oct 2026 announcement) | Last published Hub extras bake named in-channel. ROCm 7.14, torch 2.12, Triton 3.7.1. It is not this tip. |
| **`rdna_extras` HEAD** | Upstream **v0.34.0** plus the RDNA port, tip `32d4cd85`. Clone and [host venv](host-venv.md), or GHCR `nightly`. |
| **Org GHCR** | `ghcr.io/opengfx1030/vllm-rdna:nightly` and `:nightly-0.34.0-rocm7.14.0`, built from `docker/Dockerfile.rdna` in this repo ([README](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/README.md)). `:v0.34.0` is the 19 Nov tag, before Inkling. |
| **Open PRs** | Not recipes. |

Serve pin stays **ROCm 7.14.0**, **torch 2.12.0+rocm7.14.0**, **Triton 3.7.1**. Library `VLLM_RDNA_AR` stays **0** ([`envs.py`](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/vllm/envs.py)). EXL3 packs on the 27B recipe are **mul1**. W4A16 decode stays **`v_dot2_f32_f16`**.

## Tip since the 3 Dec wiki snapshot

The previous wiki text stopped at `01ff11c860` ([`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258)). Three later commits are on the branch:

| Commit | What landed |
|---|---|
| [`b71ef50`](https://github.com/opengfx1030/vllm-rdna/commit/b71ef50) [`#261`](https://github.com/opengfx1030/vllm-rdna/pull/261) | FITQ v1 loader, `csrc/rocm/fitq_rdna2.cu`, recipes `flashnext-fitq-mtp0` and (with the next PR) the DFlash2 sibling. |
| [`f860168`](https://github.com/opengfx1030/vllm-rdna/commit/f860168) [`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263) | FITQ dense-packed DFlash2 drafter. Recipe `flashnext-fitq-dflash2`. |
| [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123) [`#256`](https://github.com/opengfx1030/vllm-rdna/pull/256) | GQA prefill QK and PV stay on `v_dot2_f32_f16`. `#257` moved that kernel out of `fa_rdna2.cu`. See the next row. |
| [`315fcb70`](https://github.com/opengfx1030/vllm-rdna/commit/315fcb7045283f8be0ee1697e64d4ca18f971042) [`#257`](https://github.com/opengfx1030/vllm-rdna/pull/257) | Deletes `csrc/rocm/fa_rdna2.cu`. Five translation units: `fa_rdna2_cache.cu`, `fa_rdna2_decode.cu`, `fa_rdna2_int4.cu`, `fa_rdna2_legacy.cu`, `fa_rdna2_prefill.cu`. Three headers: `fa_rdna2_common.cuh`, `fa_rdna2_kv_traits.cuh`, `fa_rdna2_prefill_gqa.cuh`. Default GQA prefill is `fa_prefill_paged_varlen_gqa_kernel` in [`fa_rdna2_prefill_gqa.cuh`](https://github.com/opengfx1030/vllm-rdna/blob/315fcb7045283f8be0ee1697e64d4ca18f971042/csrc/rocm/fa_rdna2_prefill_gqa.cuh), instantiated from [`fa_rdna2_prefill.cu`](https://github.com/opengfx1030/vllm-rdna/blob/315fcb7045283f8be0ee1697e64d4ca18f971042/csrc/rocm/fa_rdna2_prefill.cu). QK (`fa_dot2` at lines 246–256) and PV (`fa_dot2` at lines 341–348 and 362–384) call `__builtin_amdgcn_fdot2` via [`fa_rdna2_common.cuh`](https://github.com/opengfx1030/vllm-rdna/blob/315fcb7045283f8be0ee1697e64d4ca18f971042/csrc/rocm/fa_rdna2_common.cuh) lines 36–39. The kernel is 2D register-tiled (file header and line 51) and L3-swizzled (lines 69–70). The “2-stage LDS double buffering + Wave32 ping-pong” comment is the `HEAD_DIM == 128` branch only (line 397). The D=256 branch does not carry that comment. No workgroup or VGPR count is quoted for D=256 here. INT8-KV prefill is still [`int8_fp16_kv_cache.cu`](https://github.com/opengfx1030/vllm-rdna/blob/315fcb7045283f8be0ee1697e64d4ca18f971042/csrc/rocm/int8_fp16_kv_cache.cu), not one of the five units. `int8_prefill_paged_varlen_gqa_kernel` starts at line 571. The “sdot4 for BOTH QK and PV” comment is lines 543–549 (the BOTH clause is line 546). The P.V `sdot4` loop comment is line 1024. |

`#256` is merged. It is not an open QSA-KV draft. FA-RDNA2 is what `ATTN=fa` selects (`--attention-backend RDNA_ATTN`). See [attention backends](fork.md#attention-backends).

## Practical defaults

| Goal | Use |
|---|---|
| Least friction, kernels from October | Hub **`v0.31.0-extras`**. It does not contain FITQ, Hy4, Inkling, or `#256`. |
| This tip | GHCR **`nightly`** / `:nightly-0.34.0-rocm7.14.0` built after `32d4cd85`, or a clone of that commit. |
| 4× Flash-Next | `RECIPE=flashnext-mtp2`. `ATTN=fa`, MTP=2, `CG_MODE=FULL_AND_PIECEWISE`. The file sets `VLLM_RDNA_AR=1` and `VLLM_RDNA2_W4A8_SDOT4=1`. Library default for AR remains 0. |
| FITQ Flash-Next | `flashnext-fitq-mtp0` or `flashnext-fitq-dflash2`. `--load-format fitq`. Text only on the MTP=0 file. |
| 3× Flash-Next | `flashnext-pp3` or `flashnext-pp3-mtp2` (needs the drafter checkpoint). |
| W8A8 prefill experiment | `flashnext-w8a8-mtp2` or `flashnext-w8a8-mtp4`. Lossy. Not the MTP=2 default file. |
| 2× Flash-Next when experts spill | `tools/rdna/mono/serve_offload.sh` or `flashnext-tp2-w8a8-offload-rust`. |
| 27B AWQ | `27b-awq` (TP=4, `W4A8=1`, `EAGER=0`). TP=1 Rust sibling sets `RDNA_AR=0`. |
| 27B EXL3 | `27b-exl3`. Codebook **mul1**. `EAGER=0`, `ATTN=fa`, `FULL_AND_PIECEWISE`. The file does not set `HIP_VISIBLE_DEVICES`. |
| Inkling | `inkling2-mini-tp1` / `-tp1-offload` / `-tp2` / `-tp4`, or HI2 `inkling2-hi2-*`. |
| Hy4-flash | `hy4-flash-hi2-tp4-rust`. |
| MonoKernel | Opt-in. `VLLM_ROCM_MONO_DECODE` defaults off. `flashnext-dflash2` and `flashnext-leapquant-mtp2` pass `--monokernel`. `flashnext-mtp2` does not. |
| APC | Off on a command you write (`--no-enable-prefix-caching`). Several recipe files pass the `prefix-caching` feature; leave those files as they are. |

## Open backlog (checked 4 Dec 2026)

Still open on `rdna_extras`, and not recipes:

| PR | Title |
|---|---|
| [`#250`](https://github.com/opengfx1030/vllm-rdna/pull/250) | Flash-Next prefill kernels |
| [`#262`](https://github.com/opengfx1030/vllm-rdna/pull/262) | Mixed-step / adaptive MTP, stacked on `#250` |
| [`#255`](https://github.com/opengfx1030/vllm-rdna/pull/255) | Layerwise KV streaming |
| [`#257`](https://github.com/opengfx1030/vllm-rdna/pull/257) | FA-RDNA2 split TUs / `RdnaAttnConfig` |
| [`#223`](https://github.com/opengfx1030/vllm-rdna/pull/223) | Inkling decode MoE monokernel |
| [`#125`](https://github.com/opengfx1030/vllm-rdna/pull/125) | Dynamic speculative drafting |
| [`#71`](https://github.com/opengfx1030/vllm-rdna/pull/71) | INT8 KV map. Different from shipped `int8_fp16_block` (`#238`). |
| [`#116`](https://github.com/opengfx1030/vllm-rdna/pull/116) / [`#109`](https://github.com/opengfx1030/vllm-rdna/pull/109) | MonoKernel PP3 / MTP drafter |
| [`#122`](https://github.com/opengfx1030/vllm-rdna/pull/122) / [`#123`](https://github.com/opengfx1030/vllm-rdna/pull/123) / [`#124`](https://github.com/opengfx1030/vllm-rdna/pull/124) | EXL3 Flash-Next MTP / vision / MoE cut |
| [`#93`](https://github.com/opengfx1030/vllm-rdna/pull/93) | W8A8 sdot4 explore. Day-to-day W8A8 prefill is the merged recipe path, not this draft. |
| [`#178`](https://github.com/opengfx1030/vllm-rdna/pull/178) | oQ6e |
| [`#148`](https://github.com/opengfx1030/vllm-rdna/pull/148) | Tiered expert budgets |
| [`#133`](https://github.com/opengfx1030/vllm-rdna/pull/133) | GLM-5.3 correctness |

Closed, so they are not backlog: [`#23`](https://github.com/opengfx1030/vllm-rdna/pull/23), [`#51`](https://github.com/opengfx1030/vllm-rdna/pull/51), [`#129`](https://github.com/opengfx1030/vllm-rdna/pull/129), [`#155`](https://github.com/opengfx1030/vllm-rdna/pull/155).

Full list: [open PRs](https://github.com/opengfx1030/vllm-rdna/pulls?q=is%3Aopen+base%3Ardna_extras).

## Related

- [Fork landscape and kernels](fork.md)
- [Flash-Next](flash-next.md) / [Serve lines](flash-next-serve.md)
- [Serve scripts](serve-scripts.md)
