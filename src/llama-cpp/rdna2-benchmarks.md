# RDNA2 fork — Benchmarks

This page answers where fork speed numbers live, and why this wiki does not copy them.

Author and Discord tok/s on this page had no named receipt (no log file, no bench artifact path). They were removed in the fact audit. Re-run on your cards. The fork README does not publish a tok/s table: [edwinbrowwn/llama.cpp-rdna2](https://github.com/edwinbrowwn/llama.cpp-rdna2).

Point-in-time runs that people posted used ROCm/RCCL, Flash Attention on, F16 KV, and the short env stack on [Serving](rdna2-serving.md#recommended-env-stack). Treat any number you still find in git history as a single host.

## 4× V620 and TP2 tables

Removed. No receipt was named next to the pp512 / tg128 cells.

## Stock llama.cpp vs this fork (community A/B) {#stock-llamacpp-vs-this-fork-community-ab}

A `#llamacpp` note described a matched Qwen3.8-27B Q6_K + MTP run (temp 0, seed 42) with byte-identical outputs and a large speed gap versus stock. No log was named, so the tok/s and the “+57%” figure are not repeated. If you A/B, keep the prompt, seed, and both commits.

## Long-context community sweeps (Aug 29–30 2026) {#long-context-community-sweeps-aug-2930-2026}

The quant-by-context table and the ROCm 7.1 vs 10.0 cells were single-host chat figures with no receipt. Removed.

Prefer [ROCm 7.2.0 or 7.14.0](../setup/installing-rocm.md) for multi-GPU RCCL. The fork’s `scripts/build-rdna2-rocm.sh` defaults to `/opt/rocm/core-7.14` and `gfx1030`.

Reproduce long context with fixed prompts and a full command plus commit. One public helper: [`GeorgeMA-Strong/llm-context-bench`](https://github.com/GeorgeMA-Strong/llm-context-bench).

## MMVQ / GDN optimizations (PR #10)

[`#10`](https://github.com/edwinbrowwn/llama.cpp-rdna2/pull/10) merged 13 Aug 2026 (`gfx1030: add Qwen35 native optimization stack`). [`#12`](https://github.com/edwinbrowwn/llama.cpp-rdna2/pull/12) merged 17 Aug 2026 (`qwen35: add 27B sharding and checkpoint fix`). Reported latency percents and the 140 W peak table had no receipt file. Not copied.

The env block previously printed here mixed many `GGML_HIP_GFX1030_*` overrides. The current README says those are per-feature overrides and that `GGML_HIP_RDNA2_AUTO` is the broad profile (on unless set to `0`). Use the [short stack](rdna2-serving.md#recommended-env-stack) unless you are A/B-ing one override.

Long-context PP HIP crashes are tracked in [ROCm/rocm-systems#4817](https://github.com/ROCm/rocm-systems/issues/4817). That issue is a bug report, not a speed number.

## Inkling-2-Mini GGUF

Chat decode/prefill figures for a 1× V620 GGUF had no receipt. NVFP4 on gfx1030 is software-decoded. There is no FP4 instruction. [Inkling](../vllm/inkling.md#llamacpp-gguf).
