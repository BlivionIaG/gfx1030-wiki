# llama.cpp on gfx1030 — Overview

[llama.cpp](https://github.com/ggml-org/llama.cpp) is a fast, low-dependency way to run GGUF LLMs on
gfx1030. This section covers stock builds and the community RDNA2-optimized fork.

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
  **not enough** (`#general` / `#llamacpp`, Oct 2026). `#general` (4 Dec): official
  [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) (**Apache-2.0**) ran on
  **stock** llama.cpp on V620 — [choose a stack](../choose-a-stack.md#what-fits-well-on-v620).
  **4×** vLLM HEAD stock BF16 is [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264);
  **1× / 2×** HI2 is [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) —
  [Qwen4](../vllm/qwen4.md). **Needs verify.**
- **`edwinbrowwn/llama.cpp-rdna2`** — multi-GPU V620 rigs, tensor parallel, RCCL all-reduce, DFlash2.
  Most `#llamacpp` performance work happens here. A matched A/B on Qwen3.8-27B Q6_K + MTP reported
  **+57%** vs stock with identical outputs — see [Benchmarks](rdna2-benchmarks.md#stock-llamacpp-vs-this-fork-community-ab).
- **`stew675/llama-cpp-rdna-boosts`** — `#llamacpp` (29 Nov) also named this upstream patch
  series. README: **gfx1030 is best-effort**. Do not treat it as the V620 default —
  [RDNA2 overview](rdna2-overview.md#other-rdna-patch-series).

## llama.cpp vs vLLM

The comparison table and the "what fits on a V620" notes live on
[llama.cpp or vLLM](../choose-a-stack.md). Short version: GGUF and single-stream start here;
concurrency and 4× Flash-Next go to vLLM. Large DeepSeek-class MoE on 4× HIP
(not llama.cpp) is experimental [Cilla](../choose-a-stack.md) / [resources](../meta/resources.md).

Multi-GPU tensor parallel benefits greatly from [PCIe P2P](../tuning/p2p.md).
