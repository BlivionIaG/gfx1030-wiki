# Troubleshooting

**What this page answers:** which troubleshooting page matches the stack you are actually running.

```mermaid
flowchart TD
  start["Something failed"]
  start --> post{"Machine never POSTs, or lspci never runs?"}
  post -->|yes| fw["Host firmware"]
  post -->|no| gpu{"rocminfo shows gfx1030?"}
  gpu -->|other gfx103x| hsa["HSA_OVERRIDE 10.3.0"]
  gpu -->|yes| torch{"torch.cuda.is_available is True?"}
  torch -->|no| groups["ROCm build of PyTorch, and user in render and video"]
  torch -->|yes| which{"Which stack?"}
  which --> general["General: hipBLASLt, BF16, cooling, card drop"]
  which --> vllm["vLLM"]
  which --> fn["vLLM Flash-Next"]
  which --> llama["llama.cpp"]
```

Common errors on gfx1030 / RDNA2 and where the write-up lives:

| Stack | Page |
|---|---|
| ROCm install, hipBLASLt, BF16, iGPU, Secure Boot, CPU governor, V620 cooling, gfx1030 compute-queue stall (`HSA_ENABLE_SDMA=0`), single-card PCI drop, Navi 21 GPU reset (warm reboot vs cold power cycle), multi-PSU / IOMMU card drop (vLLM TP8 vs llama.cpp TP8) | [General](./general.md) |
| Host never POSTs with 4× V620 / PLX (Dell Precision, H12D, Z4 vs Z6 G4, R730 vs R540 vs SYS-2028GR) | [Host firmware](../setup/host-firmware.md) |
| vLLM Docker, CUDA graphs (incl. 0.33 nightly PLE NaN / `!!!!` and one-host 0.33 long-run crash), TunableOp / rocBLAS mismatch / rank agreement, Inductor cache, GLM vision compile, AMDSMI, RCCL, Triton `unsupported target: 'gfx1030'` in `causal_conv1d`, `hipIpcOpenMemHandle`, ACS/SR-IOV after a BIOS reset, rocprofiler idle CPU, `rdna_ar` / non-mono hangs, KV-offload loops, HI2 v6.1 not supported | [vLLM](./vllm.md) |
| Flash-Next stalls, PP3 / FULL graphs, PP3 MTP 0.34 boot (`target input embedding`), INT4 KV overlap (fixed `#226`; `MAXBAT=4096` after `#238` when concurrent), hybrid KV, PLE (8× RAM vs `int4-disk`), QSA vs FA-RDNA2, AutoRound `INCConfig`, vision OOM / 8× TP8 crash, 8× TP8 vs TP=4,PP=2, GGUF plugin PPL, wvSplitK, dynamic MTP / KV-restore loops | [vLLM Flash-Next](./vllm-flash-next.md) |
| llama.cpp RCCL, KV checkpoints, FA occupancy abort, DAX mmap, tensor split, PSU, Vulkan ICD, Windows Unsloth / WSL | [llama.cpp](./llama-cpp.md) |

> **WIP:** Fixes involving latest `-extras` images assume a current image pull — see
> [Verification status](../reference/verification.md).

## Still stuck?

- [ROCm troubleshooting docs](https://rocm.docs.amd.com/)
- [Community resources](../meta/resources.md)
- [Contributing](../meta/contributing.md) — add your fix so others don't rediscover it
