# llama.cpp on gfx1030 — Overview

This page answers whether to build stock llama.cpp or the RDNA2 fork for GGUF on a V620.

[llama.cpp](https://github.com/ggml-org/llama.cpp) runs GGUF with little else installed. Multi-GPU V620 work in this wiki follows [`edwinbrowwn/llama.cpp-rdna2`](https://github.com/edwinbrowwn/llama.cpp-rdna2).

## Where to start

| Goal | Page |
|---|---|
| Build stock llama.cpp (ROCm or Vulkan) | [Building & running](building.md) |
| Multi-GPU tensor parallel, MMQ tuning, DFlash2 | [RDNA2 fork overview](rdna2-overview.md) |
| Fork benchmarks and PR status | [RDNA2 benchmarks](rdna2-benchmarks.md) |
| Inkling-2-Mini GGUF (community) | [Inkling llama.cpp](../vllm/inkling.md#llamacpp-gguf) |
| DFlash2, MTP, ngram speculative decoding | [RDNA2 speculative decoding](rdna2-speculative.md) |
| Launch commands, Docker, limits | [RDNA2 serving](rdna2-serving.md) |
| Something broke | [llama.cpp troubleshooting](../troubleshooting/llama-cpp.md) |

## Which path?

- **Stock llama.cpp** — good starting point, single-GPU. Vulkan without ROCm is possible but
  `#llamacpp` prefers HIP for `--split-mode tensor` (RADV has crashed V620 hosts). On Ubuntu +
  ROCm 7.14, use the extra HIP cmake flags in
  [Building](building.md#ubuntu-rocm-714-stock-hip) — default llama.cpp HIP flags were called
  **not enough** (`#general` / `#llamacpp`, Oct 2026). `#general` (4 Dec): stock llama.cpp
  also ran [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) on V620.
  Those tok/s are **Community / Needs verify** — [verification](../reference/verification.md#qwen4md).
  The vLLM recipes are [Qwen4](../vllm/qwen4.md).
- **`edwinbrowwn/llama.cpp-rdna2`** — multi-GPU V620, tensor parallel, RCCL, DFlash2 / MTP sidecars.
  The README launch block is the source for the env stack. A chat A/B that quoted **+57%** vs stock had no named log — [Benchmarks](rdna2-benchmarks.md#stock-llamacpp-vs-this-fork-community-ab).
- **`stew675/llama-cpp-rdna-boosts`** — `#llamacpp` (29 Nov) also named this upstream patch
  series. README: **gfx1030 is best-effort**. Do not treat it as the V620 default —
  [RDNA2 overview](rdna2-overview.md#other-rdna-patch-series).

## llama.cpp vs the other engines

The comparison table and the "what fits on a V620" notes live on
[Choose a stack](../choose-a-stack.md). Short version: GGUF and single-stream start here.
Default gfx1030 serve is [Radiance](../radiance.md). Custom engine: [hix2](../hix2.md).
vLLM recipes stay on the [secondary vLLM path](../vllm/overview.md). Large DeepSeek-class MoE
on 4× HIP (not llama.cpp) also has [Cilla](../choose-a-stack.md) / [resources](../meta/resources.md).

Multi-GPU tensor parallel benefits greatly from [PCIe P2P](../tuning/p2p.md).
