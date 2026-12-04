# llama.cpp troubleshooting

**What this page answers:** llama.cpp failures reported on gfx1030 — KV checkpoints, FlashAttention
occupancy, DAX mmap, RCCL, power trips, Vulkan, and MTP slot wedges — and the workaround each
report used.

## KV checkpoint crash on tensor split

Symptom: fatal error in `ggml-backend-meta.cpp` during warmup with tensor split.

Fix: `--ctx-checkpoints 0`. Known on stock llama.cpp and the RDNA2 fork. See
[RDNA2 serving limits](../llama-cpp/rdna2-serving.md#notable-limits).

## FlashAttention abort: `max_blocks_per_sm > 0`

Symptom: server aborts with something like:

```text
fattn-common.cuh:…: GGML_ASSERT(max_blocks_per_sm > 0) failed
  launch_fattn<256, …>
```

`#llamacpp` reports this on **gfx1030** for the **head-size 256** FA tile (common on Qwen3.8 dense
and some MoE paths). That report says the HIP occupancy query returns **0**. There is no compile
log in the wiki, so the zero-occupancy cause is still a **single community report**.

What the ISA does settle: one workgroup cannot take more than **64 KiB** of LDS
([RDNA2 ISA §2.3](https://docs.amd.com/api/khub/documents/Et~wpu9g~Ffl7d9q0QZ~Og/content)).
If `.group_segment_fixed_size` on that kernel is over 65536, or the VGPR count leaves zero waves,
the launch fails for that reason. The flow below is that occupancy math. It is not a dump of the
failing kernel.

```mermaid
flowchart TB
  IN["Kernel inputs: WG size, VGPR count V, LDS bytes L<br/>(wave32, WGP mode)"]
  IN --> VG["VGPR term<br/>waves/SIMD = min(16, floor(1024 / alignTo(V, 16)))"]
  IN --> LD["LDS term<br/>WGs/WGP = floor(128 KiB / alignTo(L, 1 KiB))<br/>L over 64 KiB will not launch"]
  IN --> SL["Slots and barriers term<br/>waves/WG = ceil(WG / 32)<br/>WGs/WGP = min(64 / waves per WG, 32 barriers)<br/>single-wave WG: 64"]
  LD --> WG["WGs/WGP = min(LDS term, slots term)"]
  SL --> WG
  WG --> CONV["waves/SIMD from WGs = WGs x waves per WG / 4 SIMD32"]
  CONV --> OCC["Occupancy = min(VGPR term, WG term)<br/>SGPR never limits on gfx1030"]
  VG --> OCC
  OCC --> EX["Worked example: WG 256, V 128, L 32 KiB<br/>VGPR: floor(1024/128) = 8<br/>LDS: floor(128/32) = 4 WGs x 8 waves / 4 = 8<br/>slots: min(64/8, 32) = 8 WGs, so 16<br/>result: 8 waves/SIMD, limited by LDS and VGPR"]
```

Sources. Max 16 waves per EU and the 1 KiB LDS allocation granule are
`FeatureMaxWavesPerEU16` and `FeatureLDSAllocGranularity1024` on `FeatureISAVersion10_3_0`
([`GCNFeatures.td` `bdd81f3`](https://github.com/llvm/llvm-project/blob/bdd81f3f92f4c3cdc67bd3d593c9f8c9815f2b08/llvm/lib/Target/AMDGPU/GCNFeatures.td)).
The 64 KiB workgroup cap and 128 KiB WGP pool are
[`AMDGPUSubtarget.h` `bdd81f3`](https://github.com/llvm/llvm-project/blob/bdd81f3f92f4c3cdc67bd3d593c9f8c9815f2b08/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.h).
The worked example is 1024/128 = 8 VGPR-limited waves, and 128 KiB / 32 KiB = 4 workgroups. It is
arithmetic from those limits, not a llama.cpp log.

Constraints that make this painful:

| Goal | Constraint |
|---|---|
| Quantized **V** cache (`q8` KV, etc.) | Requires `--flash-attn on` — no bypass |
| `--flash-attn off` | Forces **f16** KV |
| `--split-mode tensor` | Effectively needs FA on many workloads |

Mitigations to try (in order):

1. Prefer the RDNA2 fork build script (`./scripts/build-rdna2-portable.sh`) so FA paths match the
   fork's gfx1030 profile.
2. Keep the **simplified** env stack — especially `GGML_HIP_SAFE_STATE_IO=1` (known ROCm FA crash
   workaround). Do **not** pile on every `GGML_HIP_GFX1030_*` flag; that set can clash with the RCCL
   autotune path. See [Serving](../llama-cpp/rdna2-serving.md#recommended-env-stack).
3. If FA still aborts on head-256 models under TP: fall back to **f16 KV + FA on** only after a
   fork update / local occupancy patch, or temporarily use **layer split** for that model until FA
   occupancy is fixed upstream/fork-side.

## DAX-backed mmap oopses amdgpu SVM

Symptom: loading a GGUF from an Optane / pmem **`dax=always`** mount with default mmap → kernel fault
in `svm_range_dma_map_dev`, process becomes unkillable, VRAM leaked on all cards, reboot required.

**Fix:** `--no-mmap` and/or `--load-mode none` whenever the model file lives on a DAX mount. Storage
only affects **load time** (community: Optane DAX ~4 GB/s vs NVMe hundreds of MB/s for a ~30 GB
GGUF); once weights are in VRAM, inference is unchanged. Great for swap-testing models; useless for a
single long-lived production load.

## RCCL all-reduce fails (HIP "operation cannot be performed")

Symptom: `ggml_backend_cuda_comm_allreduce_nccl` crash, `NCCL WARN HIP failure`.

Try in order:

1. Confirm [PCIe P2P](../tuning/p2p.md) is working.
2. Set `NCCL_P2P_LEVEL=PHB` or `NCCL_P2P_DISABLE=1`.
3. On the RDNA2 fork: `GGML_HIP_GFX1030_P2P_ALLREDUCE=off` or `GGML_CUDA_ALLREDUCE=none`.
4. Check ACS — CPU root-port ACS can block GPU-direct P2P. “ACS off” is **several
   bits**, not one switch; clearing every bit has **broken** V620↔V620 on one host —
   [ACS bits](../tuning/p2p.md#acs-bits).

## P2P enabled but slower inference

Bandwidth tests can pass while inference regresses on gen3 x4 or ACS-blocked topologies. A/B with
`NCCL_P2P_DISABLE=1`. See [When P2P helps — and when it does not](../tuning/p2p.md#when-p2p-helps--and-when-it-does-not).

## PSU dies the moment tensor-split prefill starts

Symptom: layer split is stable; `--split-mode tensor` kills power (no HIP error in logs). `#llamacpp`
traced this to **PSU transients**, not the kernels — especially old miner PSUs and Lenovo P620
proprietary GPU cables (that chassis PSU often only feeds **two** cards).

1. Cap at **160 W** or **140 W** ([Power Tuning](../tuning/power.md)).
2. A/B card pairs — one slot pair can trip protection while others do not.
3. Prefer **2 or 4** GPUs; TP3 has caused driver crashes after a "successful" run.
4. Split GPU power off the motherboard PSU if the board only has two GPU power ports.

## Dual-socket / NUMA is slow

Pin llama.cpp to one socket (`numactl --cpunodebind=0 --membind=0`) and keep all TP GPUs on that
socket. Crossing NUMA for tensor split is a known prefill killer — see
[Host topology](../tuning/p2p.md#host-topology).

## Vulkan RADV hard-crashes; AMDVLK is slow

`#llamacpp`: Mesa **RADV** can hard-reboot or crash the host on V620 llama.cpp; switching the ICD to
**AMDVLK** (`VK_ICD_FILENAMES=/etc/vulkan/icd.d/amd_icd64.json`) can get inference running but is
**much slower**. For multi-GPU **`--split-mode tensor`**, the community path is **ROCm / HIP**, not
Vulkan — tensor parallel needs RCCL. See [Building llama.cpp](../llama-cpp/building.md#vulkan-alternative).

If a **new V620** hard-reboots a box that was stable with a 3080, read
[Slot power and PSU transients](../tuning/power.md#slot-power-and-psu-transients) before chasing
Vulkan ICDs.

## Windows Unsloth / Vulkan is far below Linux ROCm {#windows-unsloth-vulkan}

`#general` (Oct 10): a **Windows** host running **Unsloth** (bundled llama.cpp) over **Vulkan**
on **2× V620** (plus an RX 6800 for display) with **Qwen3.8-27B Q8** reported about **12–13 t/s**
decode (prefill not posted). Community: that is far below Linux **ROCm** two-card expectations
(~**600–800** PP / ~**60** decode without MTP, ~**70–80** with MTP — ballpark, not a recipe).

Check, in order:

1. Unsloth actually **sees both GPUs**.
2. **Model Settings → Advanced Options → GPU Offload / Layer Splitting** is using both cards
   (community: Q8 + cache will not fit one 32 GB V620).
3. A/B **Q4_0** on a **single** V620 — that quant should fit one card with context left over.

This wiki’s day-to-day path is **Linux ROCm**, not Windows Vulkan. Unofficial Windows vLLM:
[resources](../meta/resources.md). **Needs verify.**

`#general` (Oct 11): **V620s do not work in WSL**. On native Windows, llama.cpp was reported to
**silently fall back to CPU** for GPU↔GPU traffic (DMA mappings exist but AMD→other-vendor
direction failed). Community fix: install a Linux distro (Ubuntu / Fedora are the usual
documented hosts). **Needs verify.**

## DFlash2 / sidecar crashes {#dflash2--sidecar-crashes}

Symptoms (`#llamacpp` Sep 2026):

- `HSA_STATUS_ERROR_MEMORY_APERTURE_VIOLATION` in a DFlash `gemv_mmvq2_*` kernel, then
  `[dflash-sidecar] an illegal memory access was encountered` and ROCm abort.
- Sidecar probe: `qwen35-mtp target mismatch: target GGUF model identity differs` → falls back off
  sidecar.

See [Sidecar / DFlash gotchas](../llama-cpp/rdna2-speculative.md#sidecar-dflash-gotchas): match
publisher families for target/draft GGUFs, keep `--spec-draft-p-min 0`, pull latest fork, A/B MTP.

## MTP slot wedge: LCP / prompt-cache position desync {#mtp-lcp-position-desync}

Symptom (`#llamacpp`, Sep 2026): `llama-server` stays up and the HTTP API returns **200**, but **no
tokens** are generated (clients such as Hermes show 0 tok/s). Common on long agentic sessions
(**>~40k** tokens; community failures clustered around 32–89k). Restarting the process is not
required — a later **new-context** request often recovers the wedged slot.

Typical stderr fingerprint (M-RoPE / draft context):

```text
W find_slot: non-consecutive token position … after … for sequence …
E init: the tokens of sequence … have inconsistent sequence positions:
  - the last position stored in the memory module … is X = …
  - the tokens … have a starting position of Y = …
  for M-RoPE, it is required that the position satisfies: X < Y
E spec process: llama_decode(ctx_dft) head=0 failed rc=-1
E srv decode: failed to process speculative batch
```

`X = Y` and `X > Y` both show up. The **main** decode can accept the batch; the **MTP draft**
context (`ctx_dft`) is what rejects it.

This is **not** the same as the [KV checkpoint crash](#kv-checkpoint-crash-on-tensor-split).
Reporters already had `--ctx-checkpoints 0`. The trigger is the **LCP / prompt-cache slot-reuse**
path (`selected slot by LCP similarity`) plus **`--spec-type draft-mtp`**: a reused prefix is
re-spanned at a stale position while the draft context holds another. It also is **not** specific
to quantized KV — the same wedge was seen after switching KV from `q8_0` back to `f16`.

Community setup that reproduced it daily: RDNA2 fork, **3× V620** tensor-split,
[`quark75/Qwen3.8-27B-MXFP4-GGUF`](https://huggingface.co/quark75/Qwen3.8-27B-MXFP4-GGUF),
`--parallel 2`, Flash Attention on, `--spec-type draft-mtp --spec-draft-n-max 4`,
`--ctx-checkpoints 0`. The card is a `llama-quantize` MXFP4 GGUF (`--tensor-type =mxfp4` on the
dense linears of Qwen3.8-27B). **quark75** is the Hugging Face username. The file is not an AMD
Quark export and not AWQ.

Mitigations to try (in order):

1. Turn **MTP off** for that slot / session (or gate it when logs show `non-consecutive token
   position`).
2. Avoid prefix-cache reuse: new session / `--parallel 1`, or force a fresh slot after a 200-with-no-tokens
   event.
3. Prefer **Q6+ / Q8** long-session quants over that MXFP4 GGUF — see
   [Sidecar / DFlash gotchas](../llama-cpp/rdna2-speculative.md#sidecar-dflash-gotchas).
4. Pull latest `edwinbrowwn/llama.cpp-rdna2` and report the three-step fingerprint on `#llamacpp`
   if it still wedges.
5. Community (`#llamacpp`, Sep 13 2026): the same config **stopped** throwing the M-RoPE
   `X < Y` draft error on [`lemonade-sdk/llamacpp-rocm`](https://github.com/lemonade-sdk/llamacpp-rocm)
   (not the RDNA2 fork). Tok/s were **about the same** (~5% less PP in a casual log compare). Treat
   as an A/B, not a replacement for the gfx1030 fork.

If the hang is a **failed tool call** or a premature stop token (raw payload looks complete), that
is a different class — inspect the harness payload before blaming MTP.

## Concurrent decode collapses {#concurrent-decode-collapses}

Symptom: single-stream is ~35–50 t/s; with two overlapping generations (or a second prefill) decode
falls to single-digit t/s.

Expected on V620 for many llama.cpp configs — see
[Concurrent slots](../llama-cpp/rdna2-serving.md#concurrent-slots). Prefer separate instances /
GPUs over high `--parallel` for multi-agent.
