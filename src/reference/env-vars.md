# Environment Variables & Quick Reference

**What this page answers:** which environment variables this wiki actually uses on gfx1030, and
which values to leave alone.

> **WIP:** vLLM and llama.cpp tables include Discord-sourced defaults — see
> [Verification status](./verification.md#reference--troubleshooting). The ROCm, Triton, and
> allocator rows below were checked against upstream docs as of 2026-12-04.

A cheat-sheet of the settings that matter most when running ML workloads on gfx1030 / RDNA2.

## Key environment variables

| Variable | Example | What it does |
| --- | --- | --- |
| `HSA_OVERRIDE_GFX_VERSION` | `10.3.0` | Makes non-Navi-21 RDNA2 cards run gfx1030 kernels. See [override guide](../setup/hsa-override.md). |
| `HSA_ENABLE_SDMA` | `0` | Opt-in workaround when gfx1030 **compute queues stall** (MEC idle, HQDs pending, no fault). `#strata` (31 Dec) + [TheRock#9306](https://github.com/ROCm/TheRock/issues/9306). Not a default. [General](../troubleshooting/general.md#hsa-enable-sdma). |
| `HIP_VISIBLE_DEVICES` | `0` | Restrict which GPUs a HIP program sees (hide an iGPU or pick one card). |
| `ROCR_VISIBLE_DEVICES` | `0` | Same idea, at the ROCr runtime level. |
| `PYTORCH_ROCM_ARCH` | `gfx1030;gfx1100;…` | Target arch(es) when **building** PyTorch/vLLM/extensions from source. The RDNA images bake `gfx1030;gfx1100;gfx1101;gfx1150;gfx1151;gfx1200;gfx1201`. |
| `AMDGPU_TARGETS` | `gfx1030` | Target arch(es) for CMake/HIP builds. |
| `TORCH_BLAS_PREFER_HIPBLASLT` | `0` | Force PyTorch to use rocBLAS instead of hipBLASLt (works around Navi 21 hipBLASLt gaps). |
| `ROCM_PATH` | `/opt/rocm` | Where ROCm is installed; used by many build systems. |

### vLLM on gfx1030 (`#vllm-rdna`)

| Variable | Example | What it does |
| --- | --- | --- |
| `VLLM_TARGET_DEVICE` | `rocm` | Pin the ROCm platform (Compose / CI; avoids CUDA autodetection). |
| `VLLM_ROCM_USE_AITER` | `0` | Disable aiter fused kernels (CDNA-oriented; community default on RDNA2). |
| `VLLM_ROCM_USE_AITER_MOE` | `0` | Disable AITER MoE (same reason). |
| `VLLM_RDNA_FORCE_FP16` | `1` | Force FP16 compute paths — avoids slow BF16 emulation on RDNA2. |
| `VLLM_USE_RDNA2_FA` | `1` / `0` | Enable native RDNA2 FlashAttention on Hub `-extras`. Flash-Next / `rdna_extras` HEAD: community treated FA as **WIP** and A/B'd `0` (`#vllm-rdna` Sep 15). Flash-Next **QSA** layers ignore this — [partial FA](../troubleshooting/vllm-flash-next.md#flash-next-fa-rdna2-partial). |
| `VLLM_FA_RDNA2_GQA_MODE` | `subgroup` | FA-RDNA2 prefill GQA path on `rdna_extras` (`rdna_attn.py`). Default `subgroup` uses `fa_rdna2_prefill_paged_varlen_gqa`; other values fall back. A/B only. |
| `VLLM_FA_RDNA2_GQA_DECODE` | `1` | FA-RDNA2 GQA **decode** path. `serve_rdna.sh` sets this when `ATTN=fa`. Not a Flash-Next QSA lever. |
| `VLLM_FA_RDNA2_SPLIT_DECODE` | `1` | FA-RDNA2 split-K decode (default on in `rdna_attn.py`). A/B only — not a Flash-Next QSA lever. |
| `VLLM_GDN_HIP_PREFILL` | `1` | HIP GDN prefill. Merged [`#130`](https://github.com/opengfx1030/vllm-rdna/pull/130) (19 Oct): Flash-Next recipes default **1**. Set **0** to fall back to Triton/FLA. Older “disable to chase PP3 corruption” notes still apply as an A/B — it did **not** fix PP3. Hub **`v0.31.0-extras` lags**. |
| `VLLM_RDNA_ALL_HIP` | `1` | Master HIP-kernel gate. `#130` turns it **on** for Flash-Next HEAD recipes (with `VLLM_RDNA_QSA_HIP` and `VLLM_RDNA_HC_PREFILL_HIP`). Set **0** to restore Triton. EXL3 recipes unchanged. Not Hub. |
| `VLLM_RDNA_QSA_HIP` | `1` | HIP QSA path. `#126` (18 Oct) also routes the MonoKernel indexer here. Default **on** for Flash-Next HEAD after `#130`. |
| `VLLM_RDNA_HC_PREFILL_HIP` | `1` | HIP hyper-connection prefill. Same `#130` default-on set. |
| `VLLM_RDNA_DENSE_W8A8_PREFILL` | `1` | Merged [`#221`](https://github.com/opengfx1030/vllm-rdna/pull/221) (27 Nov). Opt-in HIP W8A8 dense prefill (`v_dot4`). Default **0**. Recipe `flashnext-w8a8-mtp2` (`#228`) sets it. Lossy. **Not** Hub. |
| `VLLM_RDNA_HC_W8A8_DOWN` | `1` | Same `#221` set. Opt-in W8A8 HC down. Default **0**. |
| `VLLM_RDNA_HC_W8A8_UP` | `1` | Same `#221` set. Opt-in W8A8 HC up+mix. Default **0**. |
| `VLLM_RDNA_W8A8_ASYM` | `1` | Merged [`#237`](https://github.com/opengfx1030/vllm-rdna/pull/237) (29 Nov). Asymmetric per-token INT8 activation scale on the opt-in W8A8 prefill kernels. Recipe `flashnext-w8a8-mtp2` sets it. Default **0**. **Not** Hub. |
| `VLLM_RDNA_W8A8_ROT` | `full` / `64` / `0` | Merged [`#243`](https://github.com/opengfx1030/vllm-rdna/pull/243) (30 Nov). HC-up orthogonal rotation on W8A8 prefill. Default **`full`**. `64` is plain H64; `0` disables. Decode keeps the unrotated weight. **Not** Hub. |
| `VLLM_RDNA_W8A8_EXCLUDE` | `lm_head` | Same `#243`. Module-prefix substrings kept on exact fp16 prefill. Default **`lm_head`**. `0` / `none` disables. **Not** Hub. |
| `VLLM_RDNA_W8A8_SHIFT` / `VLLM_RDNA_W8A8_CALIB` | path / `capture:<dir>` | Same `#243`. Optional per-channel activation shift. Unset = off. Capture once, then point `SHIFT` at the calib dir. **Not** Hub. |
| `VLLM_RDNA_TP_DBO` | `1` | Merged [`#251`](https://github.com/opengfx1030/vllm-rdna/pull/251) (30 Nov). Opt-in prefill TP all-reduce dual-batch overlap. Default **off**. DP=1, TP>1, `num_tokens ≥ VLLM_RDNA_TP_DBO_MIN_TOKENS` (default **2048**). Decode graphs untouched. Can **lose** short 1k concurrent batches. **Not** Hub. |
| `VLLM_RDNA_HIP_PREFILL_GEMM` | `1` | Merged [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec), after the 4 Dec pin. fp16 unquantized GEMMs above 32 rows use the dense HIP kernel. Code default **0**. On in `qwen4-35b-mtp*` (HI2 siblings source that file). **Not** Hub. [Qwen4](../vllm/qwen4.md). |
| `VLLM_RDNA_VIT_HIP` | `1` | Merged [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) (5 Dec). Native gfx1030 HIP ViT for Qwen4 HI2 `vision-cap` recipes. **Not** Hub. [Qwen4 HI2](../vllm/qwen4.md#hi2-v5). |
| `DECODE_STALL_MS` | `285` / `0` | Set in `flashnext-w8a8-mtp4.env` after [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (7 Dec). **`0`** opts out. **Not** Hub. |
| `DECODE_SHARE` | `0.20` | Same file. Decode time share under mixed prefill. |
| `MTP_DYNAMIC_MODE` | `adaptive` | Same file. `static` falls back. **Not** Hub. |
| `VLLM_RDNA_AR_HIER` | `auto` / `1` / `0` | Merged [`#249`](https://github.com/opengfx1030/vllm-rdna/pull/249) (30 Nov). Hierarchical `rdna_ar` island detection. **`auto`** now splits cascaded dual-switch 8× boxes into 4+4. `inkling2-hi2-tp8-rust` defaults **auto**. Optional `VLLM_RDNA_AR_HIER_ISLANDS`. Do not paste PCI BDFs. **Not** Hub. |
| `VLLM_RDNA_DENSE_INT8_DEQUANT_HIP` | `1` | Merged [`#236`](https://github.com/opengfx1030/vllm-rdna/pull/236) (29 Nov). HIP `int8→fp16` dequant for `VLLM_RDNA_DENSE_INT8_ONLY` prefill. Default **1**; set **0** to restore `torch.mul`. **Not** Hub. |
| `VLLM_RDNA2_HI2_ACT_MODE` | `a8` / `a16` | Merged [`#240`](https://github.com/opengfx1030/vllm-rdna/pull/240) (29 Nov). Inkling-2-Mini HI2 recipes. Default **`a8`** (INT8 `sdot4`); `a16` is FP16 `v_dot2`. **Not** Hub. [Inkling HI2](../vllm/inkling.md#hi2-35bpw). |
| `VLLM_RDNA2_GEMV_BF16` | `1` | Merged [`#233`](https://github.com/opengfx1030/vllm-rdna/pull/233) (30 Nov). Opt-in fp32-acc skinny GEMV for bf16 dense decode (`M<=8`). Default **0**. Not a recipe. |
| `VLLM_RDNA2_ROUTER_GEMV` | `1` | Same `#233`. Opt-in fp32-acc GEMV for `GateLinear` fp32 logits. Default **0**. |
| `VLLM_RDNA2_AWQ_W8A8` | `0` / `prefill` / `1` | Merged [`#231`](https://github.com/opengfx1030/vllm-rdna/pull/231) (28 Nov). Convert compressed-tensors AWQ W4A16 to W8A8 for prefill (`prefill` keeps W4A16 decode). Default **0**. Recipe `27b-awq-tp2-w8a8`. **Not** Hub. |
| `VLLM_RDNA2_W4A8_MIN_ROWS` | `0` | Same `#231`. Floor for W4A8 min rows (`0` → 33). `27b-awq-tp1-rust` sets **96**. |
| `RUST_FRONTEND` / `VLLM_USE_RUST_FRONTEND` | `1` | Same `#231`. Launcher maps `RUST_FRONTEND=1` onto the upstream `vllm-rs` HTTP frontend. Default **0**. |
| `VLLM_PP_LAYER_PARTITION` | `17,18,13` | Uneven pipeline-parallel layer split. Community 3× Flash-Next + MTP (48 layers) left the last stage light for the drafter. **Unset** this in the PLE worker or it refuses (`pp_size=1`). |
| `VLLM_ROCM_MOE_PADDING` | `0` | Do not pad routed-expert weights (3× MTP VRAM squeeze). |
| `VLLM_RDNA_AR` | `1` | RDNA all-reduce. Library default **off**. Merged [`#22`](https://github.com/opengfx1030/vllm-rdna/pull/22) (27 Sep) adds two-shot so serve scripts can leave `VLLM_FORCE_CUSTOM_ALL_REDUCE=0`. Failed self-test falls back to RCCL. A/B on your topology. Optional knobs: `VLLM_RDNA_AR_MAX_KB`, `VLLM_RDNA_AR_ONESHOT_KB`, `VLLM_RDNA_AR_ALGO`, `VLLM_RDNA_AR_BLOCKS`, `VLLM_RDNA_AR_PACE`. `#vllm-rdna` (Oct 11): on a host **without** PCIe P2P, set `0` or pass launcher `P2P=0` (also sets `NCCL_P2P_DISABLE=1`). `#vllm-rdna` (8 Nov): community native AR stays efficient to **~128 KiB**, then RCCL. Merged [`#128`](https://github.com/opengfx1030/vllm-rdna/pull/128) (19 Oct): one-shot honors a sticky abort and reports WEDGED instead of a silent RPC timeout — [hang](../troubleshooting/vllm.md#rdna-ar-silent-hang). `#217` (25 Nov): `27b-awq` sets `RDNA_AR=1` with `VLLM_RDNA_AR_MAX_KB=256` and `VLLM_RDNA_AR_ONESHOT_KB=256`. Merged [`#222`](https://github.com/opengfx1030/vllm-rdna/pull/222) (27 Nov) is Wave-7 BAR1 P2P `rdna_ar`; those 256 KiB caps stay on `27b-awq`. |
| `VLLM_RDNA_AR_WAIT_MS` | `120000` | One-shot wait bound (default **120 s**). `#128` reads the sticky abort on entry so a lost peer does not re-wait this bound on every later collective in the captured step. |
| `VLLM_ROCM_MOE_SKINNY_MAX_M` | `16` | Opt-in HIP MoE row cap for concurrent MTP (9–16 token rows). Default **8**. Merged [`#26`](https://github.com/opengfx1030/vllm-rdna/pull/26). No single-chat gain. |
| `VLLM_RDNA_DENSE_GEMV` | `1` | Skip skinny `wvSplitK` GEMM. `#vllm-rdna` Sep 17: **mandatory** on hosts that fault `wvSplitK_hf_sml_*` right after the profile run (`HSA_STATUS_ERROR_EXCEPTION`). GPU core dumps can be **several GB** in the process CWD — [troubleshooting](../troubleshooting/vllm-flash-next.md#wvsplitk-gpu-fault). Oct 6: on a no-fault **4× W6800X** 27B fp16 host, **leaving wvSplitK on** beat stacked LLMM1 for decode concurrency — [vLLM](../troubleshooting/vllm.md#wvsplitk-concurrency). |
| `VLLM_USE_BREAKABLE_CUDAGRAPH` | `1` | Sets compilation `mode=NONE` (no torch.compile); GDN/FA/all-reduce run eagerly between graph segments. `#vllm-rdna` Sep 17: community **~39 t/s** vs **~55 t/s** with `0` + compile. The [4× PIECEWISE recipe](../vllm/flash-next-serve.md#flash-next-4x-piecewise) still sets `1` for the stable path — A/B `0` only after graphs are clean. |
| `VLLM_PLE_QUANT_DIR` | path/`ples_int4` | Flash-Next INT4 PLE (`primitive-ai/Qwen3.8-Flash-Next-PLE-quant`). Launcher `PLE=int4` loads the table in pinned RAM; `PLE=int4-disk` **mmap**s shards (`MADV_RANDOM`) so only the gather/dequant working set hits RAM. Directory must contain `META.json`. `#announcements` (11 Oct 2026): all three PLE modes tested. `#vllm-rdna` (5 Nov): **8×** / ~**128 GB** hosts needed **`int4-disk`** for TP8 / TP=4,PP=2. |
| `VLLM_PLE_CPU_OFFLOAD` | `1` | PLE **CPU sidecar** (launcher `PLE=int4-disk`). Pair with `VLLM_PLE_OFFLOAD_READY_TIMEOUT` (launcher default **3600**). Not the same as KV RAM offload (`#24`). |
| `PLE_OFFLOAD_PREFAULT` | `0` / `1` | After GPU workers load, **fault PLE table pages into RAM** (default **on**). `#vllm-rdna` Oct 8: set **`0`** on low-RAM hosts so the sidecar does not compete with swap (community: **~22–28%** slower tok/s vs prefault=1 on prose). Overlay / leapdragon trees use this unprefixed name; some other trees expose `VLLM_PLE_OFFLOAD_PREFAULT`. Not on org extras HEAD. Community: **~1:2 RAM:VRAM** is enough for typical Flash-Next PLE; **32 GiB** host RAM with 2× V620 is tight. |
| `VLLM_USE_V2_MODEL_RUNNER` | `1` / `0` | V2 runner; `#vllm-rdna` reported **+17%** vs V1 on gfx1030 `-extras`. On **Flash-Next**, try `0` if long prompts stall — [troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-long-prompt-stalls). |
| `VLLM_DISABLED_KERNELS` | `ExllamaLinearKernel,TritonW4A16LinearKernel` | Force GPTQ onto `RDNA2W4A16LinearKernel`. |
| `VLLM_DISABLE_CUSTOM_ALL_REDUCE` | `1` | Disable custom all-reduce (safer when P2P is broken / Ice Lake). |
| `VLLM_FORCE_CUSTOM_ALL_REDUCE` | `1` | Force custom all-reduce when P2P works (`#vllm-rdna` PIX stack). `#vllm-rdna` Sep 24: **crashed one whole server** — avoid as default. Merged [`#22`](https://github.com/opengfx1030/vllm-rdna/pull/22) is the two-shot `rdna_ar` replacement. Mutually exclusive intent with disable. |
| `NCCL_P2P_LEVEL` | `pix` / `PXB` / `PHB` | RCCL P2P topology level — `pix` used with the force-custom stack. `pix` is **intra-switch**; dual-PLX TP8 / cross-switch PP still host-stages — [PLX](../tuning/p2p.md#plx--pcie-switches). |
| `VLLM_RDNA_RIDGEFILL` | unset / `0` | Open [`#155`](https://github.com/opengfx1030/vllm-rdna/pull/155). Opt-in Flash-Next late-layer cache fill. **Defaults off**; quality gate **not met** (6 Nov). Do not set on day-to-day recipes. |
| `REPLAYSSM_STATE_DTYPE` / `--replayssm-state-dtype` | `leapquant` | Merged [`#170`](https://github.com/opengfx1030/vllm-rdna/pull/170) (15 Nov). Replaces `#168` env `VLLM_RDNA_GDN_LEAPQUANT` (launcher **exits** if the old name is set). Recipe `flashnext-leapquant-mtp2` sets this and **512**-token blocks. Default **`auto`** (FP32, block 1024). **Not** Hub. Pull HEAD after [`#172`](https://github.com/opengfx1030/vllm-rdna/pull/172). [LeapQuant](../vllm/flash-next-serve.md#flash-next-leapquant). |
| `GGUF_DIR` | path to GGUF shards | Required by `RECIPE=flashnext-gguf-mtp0` (`#169`/`#189`). Shard folder; `MODEL` stays the HF config/tokenizer dir. Launcher writes `--load-format qwen4exp_gguf`. **Not** Hub. [GGUF](../vllm/flash-next-serve.md#flash-next-gguf). |
| `VLLM_QWEN4EXP_GGUF_MMQ_MAX_EXPERTS` | `512` | Optional. Plugin-fork marker already lifts the 256-expert MMQ cap. Env wins if set. PyPI plugin without the marker stays at 256 and slices large batches. |
| `VLLM_RDNA_EPLB_STATS_DIR` | path | Merged [`#176`](https://github.com/opengfx1030/vllm-rdna/pull/176) (16 Nov). Opt-in lean-EPLB load counters for W4A16 fused MoE. **Unset = off** (byte-identical). Study [`#175`](https://github.com/opengfx1030/vllm-rdna/pull/175): decode EPLB is a **no-go** at TP4/EP4. Not `--enable-eplb`. |
| `VLLM_RDNA_GDN_LEAPQUANT_PACK` | `1` | Opt-in LeapQuant page packing (`#170`). **No-op** at the shipped block **512**. Default **off**. |
| `RCCL_P2P_NET_DISABLE` | `1` | Pair with PIX custom all-reduce benches. |
| `RCCL_P2P_BATCH_ENABLE` | `1` | Pair with PIX custom all-reduce benches. |
| `NCCL_PROTO` | `Simple` | Protocol pin used in PIX custom all-reduce benches. |
| `VLLM_WORKER_MULTIPROC_METHOD` | `spawn` | Worker spawn method — avoids fork issues with ROCm. |
| `VLLM_BATCH_INVARIANT` | `0` | Batch-invariant mode forces hipBLASLt; keep off on gfx1030. |
| `GPU_MAX_HW_QUEUES` | `2` | Launcher default **2**. Merged [`#107`](https://github.com/opengfx1030/vllm-rdna/pull/107) (16 Oct): Flash-Next **TP4** recipes set **4** (neutral with fork kernels off; removes per-rank skew with `rdna_mono_*` / MonoKernel `#94` in the graph). Other recipes keep 2 until measured. |
| `VLLM_ROCM_MONO_DECODE` | `1` | Alias of `--monokernel`. Merged [`#94`](https://github.com/opengfx1030/vllm-rdna/pull/94) (16 Oct). Opt-in Flash-Next persistent decode on gfx1030. Off by default. Needs V2 runner, PP=1, symmetric W4A16. Not Hub. [MonoKernel](../vllm/flash-next-serve.md#flash-next-monokernel). Follow-up [`#137`](https://github.com/opengfx1030/vllm-rdna/pull/137) (24 Oct) improves MTP-2 MonoKernel fault containment. |
| `--kv-cache-dtype` | `int4_fp16_block` / `int8_fp16_block` | Merged [`#138`](https://github.com/opengfx1030/vllm-rdna/pull/138) (25 Oct) INT4 + [`#226`](https://github.com/opengfx1030/vllm-rdna/pull/226) (27 Nov) QSA `slot_outer`. **Merged** [`#238`](https://github.com/opengfx1030/vllm-rdna/pull/238) (29 Nov): INT4 **v2** + new INT8 `int8_fp16_block`. Concurrent INT4: `MAXBAT=4096`. Default FP16 unchanged. Not Hub. [INT4 KV](../vllm/flash-next-serve.md#flash-next-int4-kv). |
| `VLLM_RDNA_QSA_KV_RESIDENT_TOKENS` / `--additional-config qsa_kv_resident_tokens` | `32768` | Merged [`#254`](https://github.com/opengfx1030/vllm-rdna/pull/254) (2 Dec). Opt-in host-authoritative QSA KV streaming. **Default `0` = off.** Prefer the additional-config key. **Not** Hub. [QSA KV resident](../vllm/quantization.md#qsa-kv-resident). |
| `VLLM_RDNA_INT4_KV_RHT` | `1` | Same `#238`. Wave32 Hadamard on INT4 Keys. HEAD default **1**. |
| `VLLM_RDNA_DECODE_I8_MAX` | `32` | Merged [`#227`](https://github.com/opengfx1030/vllm-rdna/pull/227) (27 Nov). Dense/SE INT8 decode GEMV cap. HEAD default **32**. Set **8** (with `VLLM_RDNA_HC_I8_MAX=8`) to restore the pre-`#227` FP16-fallback path. **Not** Hub. |
| `VLLM_RDNA_HC_I8_MAX` | `16` | Same `#227` set. Hyper-connection INT8 decode cap. HEAD default **16**. |
| `VLLM_RDNA2_W4A8_SDOT4` / `W4A8` | `1` | Int8-activation W4A8 **prefill** GEMMs (M≥33); decode stays W4A16. [`#140`](https://github.com/opengfx1030/vllm-rdna/pull/140) (26 Oct): `27b-awq` recipe defaults **on** on HEAD. Hub may lag. |
| `HSA_KERNARG_POOL_SIZE` | `262144` | `#vllm-rdna` (17 Oct): community **TP=8** host reclaimed ~**14 GB** of host RAM vs the **4 MB** default (padded kernarg pool). c=8 @ 16k speed change was noise (under 1%). Maintainer: legacy; usual path is `HIP_FORCE_DEV_KERNARG=1` (already in the common stack). **Needs verify** on 4×. |
| `ROCPROFILER_REGISTER_ENABLED` | `0` | Merged [`#108`](https://github.com/opengfx1030/vllm-rdna/pull/108) (16 Oct): launchers default **0** so HIP/HSA do not register a rocprofiler client on every serve process. `#vllm-rdna` (16 Oct): that registration spun **≥1 idle core per GPU**. Profiling runs set **`1`**. Distinct from [ROCR busy-spin](../troubleshooting/vllm.md#rocr-idle-cpu-spin-therock-714). |
| `HIP_FORCE_DEV_KERNARG` | `1` | HIP kernel-arg in device memory (common `#vllm-rdna` stack). `#vllm-rdna` (17 Oct): prefer this over shrinking `HSA_KERNARG_POOL_SIZE` unless you are reclaiming host RAM on a large-TP box. |
| `RCCL_MSCCL_ENABLE` | `0` | Disable MSCCL (stream-hungry; conflicts with Triton on some TP hosts). |
| `FLASH_ATTENTION_TRITON_AMD_ENABLE` | `TRUE` | Enable AMD Triton FA fallback. Prefer `RDNA_ATTN` / `VLLM_USE_RDNA2_FA` on `-extras`. |
| `PYTORCH_TUNABLEOP_ENABLED` | `0` / `1` | `0` for reproducible benches; `1` to **load** a qualified table (`TUNING=0` in the `#17` launcher). |
| `PYTORCH_TUNABLEOP_TUNING` | `0` | Keep **off** in serve. Online tuning is a separate regenerate step. |
| `PYTORCH_TUNABLEOP_FILENAME` | set by `serve_rdna.sh` | **Hash-locked** named profile (`rocm7.14-rocblas5.5`, 783 rows, or thin `rocm10-rocblas5.6`). The launcher picks it from `librocblas.so.5`. Override with `TUNABLEOP_PROFILE`; mismatch aborts — [serve scripts](../vllm/serve-scripts.md#tunableop), [troubleshooting](../troubleshooting/vllm.md#tunableop-rocblas-mismatch). |
| `PYTORCH_TUNABLEOP_HIPBLASLT_ENABLED` | `0` | Disable hipBLASLt in tunableop (pair with `TORCH_BLAS_PREFER_HIPBLASLT=0`). |
| `VLLM_RDNA_MOE_RESIDENT` | `1` | `#17` resident W4A16 MoE path (pack once at load). `#vllm-rdna` Sep 29: leaving this **off** on latest `rdna_extras` dropped Flash-Next PP from ~**2k → ~1450**; restoring `1` recovered ~2k. |
| `VLLM_RDNA_DYNAMIC_PREFILL` | `1` | Opt-in adaptive mixed prefill+decode (`#36`, merged 5 Oct). Must be the string **`1`**. Default **off**. Hub **`v0.31.0-extras`** still has it. `rdna_extras` after [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (7 Dec) no longer has `dynamic_prefill.py`. Mixed-load on `flashnext-w8a8-mtp4` uses `DECODE_STALL_MS`. — [troubleshooting](../troubleshooting/vllm.md#prefill-blocks-decode). |
| `VLLM_RDNA_DYN_FLOOR_TPS` | `5.0` | Per-decoder tok/s floor for the Hub `#36` controller (default **5**). Not on `rdna_extras` after `#269`. |
| `PYTORCH_ALLOC_CONF` | leave `expandable_segments` unset | Default is off ([PyTorch CUDA semantics](https://docs.pytorch.org/docs/main/notes/cuda.html): `expandable_segments`, experimental, default `False`). `PYTORCH_CUDA_ALLOC_CONF` and `PYTORCH_HIP_ALLOC_CONF` are older names for the same knob ([pytorch#149601](https://github.com/pytorch/pytorch/pull/149601)). **Do not set `expandable_segments:True`.** [pytorch#207633](https://github.com/pytorch/pytorch/issues/207633) (2026-12-02, gfx1100) turned VRAM exhaustion into a fatal GPU write fault with that setting. Keep it off on gfx1030 as well. |
| `VLLM_USE_DEEP_GEMM` | `0` | Disable DeepGEMM (NVIDIA-oriented). |
| `VLLM_USE_FLASHINFER_SAMPLER` | `0` | Disable FlashInfer sampler (not useful on RDNA2). |
| `VLLM_USE_AOT_COMPILE` | `0` | Disable AOT compile on multi-GPU if cache replay causes device-bound errors. |
| `VLLM_DISABLE_COMPILE_CACHE` | `1` | Disable torch.compile cache (pair with `VLLM_USE_AOT_COMPILE=0` for TP stability). For **faster recipe startups**, invert: `0` + set `VLLM_CACHE_ROOT` to a persistent mount (`#vllm-rdna` Sep 2026). |
| `VLLM_CACHE_ROOT` | `/path/to/vllm-cache` | Persistent vLLM compile cache root (Docker volume). |
| `SAFETENSORS_FAST_GPU` | `1` | Faster safetensors → GPU weight load (common in `#vllm-rdna` / some Dockerfiles). |
| `TORCHINDUCTOR_COMPILE_THREADS` | `1` | Limit inductor threads (stability during first-boot compile). |
| `VLLM_INKLING2_PREFILL_BM` | `1` | Inkling-2-Mini HEAD (`#195`/`#196`). Default **on**. Leave on unless A/B’ing. **Not** Hub. [Inkling](../vllm/inkling.md). |
| `VLLM_INKLING2_FUSE_GLUE` | `1` | Same recipe family. Default **on**. |
| `VLLM_INKLING2_DECODE_FUSED` | `1` | Same. Default **on**. |
| `VLLM_INKLING2_FUSE_ATTN_CHAIN` | `1` | Same. Default **on**. |
| `VLLM_INKLING2_PREFILL_ATTN_TILE` | `0` | Pipelined prefill attention tile (`#196`). `0` is the shipped tile. |
| `VLLM_INKLING2_PREFILL_INT8` | `1` | Experimental Inkling prefill INT8. **Changes quality.** Off in recipes. |
| `VLLM_INKLING2_LOOPCD_ALPHA` | `0` | Opt-in LoopCD (`#210`, `arXiv:2610.02185`). Default **0** = off (bit-identical). Launcher `LOOPCD_ALPHA`. Modes `hidden` / `logits`. **Not** Hub. [Inkling](../vllm/inkling.md#loopcd). |
| `VLLM_INKLING2_LOOPCD_ENABLE` | `1` | [`#216`](https://github.com/opengfx1030/vllm-rdna/pull/216) (25 Nov). Default **1** keeps per-request LoopCD `vllm_xargs` working. Set **0** to strip the three graph-baked LoopCD launches. **Not** Hub. |
| `VLLM_INKLING2_MOE_OFFLOAD_SLOTS` | `48` | TP=1 expert spill (`#211`). Recipe `inkling2-mini-tp1-offload` (`EXPERT_SLOTS=48`). **TP>1 refused.** **Not** Hub. |
| `VLLM_INKLING2_MOE_OFFLOAD_COPY` | `native` | [`#214`](https://github.com/opengfx1030/vllm-rdna/pull/214). Recipe default **native** (`hipMemcpyBatchAsync`). `tensor` is the fallback. Launcher `EXPERT_CACHE_COPY`. **Not** Hub. |
| `VLLM_INKLING2_MOE_OFFLOAD_PREFETCH` | `1` | Same PR. Async layer-ahead expert prefetch. Launcher `EXPERT_CACHE_PREFETCH`. Default **on**. **Not** Hub. |
| `VLLM_KV_CACHE_MARGIN_FLOOR_MIB` | `1024` | [`#215`](https://github.com/opengfx1030/vllm-rdna/pull/215). Engine default **1 GiB** on RDNA (gfx10x/11/12); CDNA stays **3 GiB**. Inkling TP=2 recipe pins **2048**; offload pins **1536**. **Not** Hub. |
| `VLLM_FA_RDNA2_UNFUSED_PREFILL` | `1` | [`#217`](https://github.com/opengfx1030/vllm-rdna/pull/217). `27b-awq` / HI2 TP=2 recipes: rocBLAS GEMM + softmax prefill attention (`head_dim` 256). **Not** Hub. |
| `VLLM_RDNA_GDN_DECODE_INPLACE` | `1` | Same PR. In-place paged GDN state (fewer launches / extra KV). On `27b-awq` and HI2 TP=2 recipes. **Not** Hub. |

### Radiance (`#radiance`)

| Variable | Example | What it does |
| --- | --- | --- |
| `RADIANCE_PREFILL_RING_SCALE` | `1.5` | Merged [`radiance#34`](https://github.com/opengfx1030/radiance/pull/34) (16 Dec). Uneven prefill staging rings on TP4 DeepSeek-V4.1-Flash. Sample compose sets **1.5**. Copy from [`docs/DEEPSEEK41-GFX1030.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DEEPSEEK41-GFX1030.md), not a vLLM flag. [Radiance DeepSeek](../radiance.md#deepseek). |
| `RADIANCE_DS41_DSPARK_CAND` | `32` | DeepSeek-V4.1 DSpark candidate count. GUIDE **kept** this. |
| `RADIANCE_DS41_COUPLE_QTEMP` | `0.95` | Coupled DSpark temperature. GUIDE **kept** this. Needs `spechub` in `kernels`. |
| `RADIANCE_DS41_CHAIN` | — | `#28` write-up **reverted** this. `#radiance` (16 Dec) asked about `=1`; unanswered. Do not treat as a recipe. |
| `RADIANCE_AQL_CHAIN` | `0` | Engine-wide AQL chained launches. Merged [`radiance#81`](https://github.com/opengfx1030/radiance/pull/81) (25 Dec): DeepSeek-V4.1-Flash-1214 **8K+** prefill can hang on gfx1030 with the default on; set **`0`**. Distinct from `RADIANCE_DS41_CHAIN`. [Radiance DeepSeek](../radiance.md#deepseek). |

### llama.cpp RDNA2 fork (`#llamacpp`)

Prefer the **short stack** below. Long lists of `GGML_HIP_GFX1030_*` knobs are usually redundant with
`HSA_OVERRIDE_GFX_VERSION=10.3.0` and can clash with RCCL autotune — see
[Serving](../llama-cpp/rdna2-serving.md#recommended-env-stack).

| Variable | Example | What it does |
| --- | --- | --- |
| `HSA_OVERRIDE_GFX_VERSION` | `10.3.0` | **Required** to activate the V620/gfx1030 native RDNA2 profile. |
| `HSA_NO_SCRATCH_RECLAIM` | `1` | Avoid scratch reclaim issues on long-context runs. |
| `GGML_HIP_RDNA2_AUTO` | `1` | Enable automatic RDNA2 kernel selection. |
| `GGML_HIP_SAFE_STATE_IO` | `1` | Safer HIP state I/O; mitigates a known ROCm FA crash class (recommended default). |
| `GGML_TP_SHARDED_OUTPUT` | `1` | Sharded output head for tensor parallel (TP2+). |
| `GGML_CUDA_ALLREDUCE` | `nccl` | Use RCCL for tensor-parallel all-reduce (+10% tgen reported). |
| `GGML_HIP_GFX1030_P2P_ALLREDUCE` | `off` / `auto-expanded` | P2P all-reduce tuning; set `off` if RCCL misbehaves. Optional — not part of the short stack. |
| `GGML_CUDA_DISABLE_GRAPHS` | `1` | Disable HIP graphs (some benchmark profiles use this). |
| `SPEC_SIDECAR` | `1` | Opt-in MTP/DFlash sidecar outside the main process (`#llamacpp` Sep 2026; pull latest fork). |
| `NCCL_P2P_LEVEL` | `PXB` / `PHB` | RCCL P2P topology level for all-reduce. |
| `NCCL_P2P_DISABLE` | `0` / `1` | Disable P2P in RCCL (fallback when topology is broken). |

### vLLM compilation / CUDA graphs

| Flag | Example | What it does |
| --- | --- | --- |
| `--compilation-config` | `'{"cudagraph_mode":"FULL_AND_PIECEWISE","compile_ranges_endpoints":[]}'` | Enable CUDA graphs (preferred fast path on current **`-extras` 27B** images). |
| `--compilation-config` | `'{"cudagraph_mode":"PIECEWISE","compile_ranges_endpoints":[]}'` | Flash-Next on `rdna_extras` (`#vllm-rdna` Sep 16–17): **FULL** decode graphs corrupt; use **PIECEWISE**. |
| `--compilation-config` | `'{"mode":"NONE","cudagraph_mode":"FULL","compile_ranges_endpoints":[]}'` | Alternative graph mode without torch.compile. |
| `--compilation-config` | `'{"cudagraph_mode":"NONE"}'` | Disable graphs entirely. |
| `--enforce-eager` | — | Fallback: disable all graph capture. Use only when graphs crash. |

> `10.3.0` is the magic value for gfx1030 because the target decodes as
> `gfx` + `10` (major) `3` (minor) `0` (stepping) → `gfx1030`.

## V620 / gfx1030 PCI identity

Used by the [tuning](../tuning/power.md) scripts to match the right board:

| Board | PCI device | Subsystem | 4-tuple |
| --- | --- | --- | --- |
| Radeon PRO V620 | `1002:73a1` | `1002:0e34` on the reference board the toolbox matches | `1002:73a1:1002:0e34` |
| Radeon PRO W6800 | `1002:73a3` | varies | — |
| RX 6950 XT | `1002:73a5` | reference subsystem in pci.ids is `1002:0e3a` | — |
| RX 6800 / 6800 XT / 6900 XT | `1002:73bf` | varies (`1002:0e3a` is one RX 6900 XT) | — |
| RX 6900 XT (second ID) | `1002:73af` | varies | — |

Device IDs are [pci.ids](https://pci-ids.ucw.cz/) as of 2026-12-03. The V620 subsystem `0e34` is the
match in [`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox); pci.ids names `73a1` and does
not list that subsystem.

```sh
lspci -nn | grep '1002:73a1'   # find V620 reference boards
```

## Handy commands

```sh
rocminfo                              # full agent/GPU info; look for "Name: gfx1030"
rocminfo | grep -m1 -o 'gfx[0-9]*'    # just the target name
rocm-smi                              # live clocks, temps, VRAM, power, utilization
rocm-smi --showmeminfo vram           # VRAM usage
clinfo | grep -i board                # OpenCL board name
```

`rocminfo`'s `Wavefront Size` line was not captured on a V620. The
[ROCm 7.2.4 architecture table](https://rocm.docs.amd.com/en/docs-7.2.4/reference/gpu-arch-specs.html)
lists gfx1030 wavefront size as **32 or 64**, which matches the ISA (native wave32, wave64 as two
passes). Do not treat a grep of `rocminfo` as proof of the printed string until someone pastes it.

## VRAM

AMD's specs, not a model-size formula: Navi 21 gaming cards above are **16 GB** GDDR6; W6800 and
V620 are **32 GB** GDDR6 with ECC
([RX 6000 launch](https://ir.amd.com/news-events/press-releases/detail/978/amd-unveils-next-generation-pc-gaming-with-amd-radeon-rx-6000-series-bringing-leadership-4k-resolution-performance-to-aaa-gaming),
[W6800](https://www.amd.com/en/products/graphics/workstations/radeon-pro/w6800.html),
[V620](https://www.amd.com/en/products/accelerators/radeon-pro/amd-radeon-pro-v620.html)).
Community reports show about **30 GB** until ECC is disabled — see
[Disabling ECC](../tuning/ecc.md). A specific "this quant fits this card" table was removed; weight
size depends on the checkpoint, and KV depends on context.

## FP16 vs BF16

RDNA2 has **no BF16 hardware ops** and **no matrix cores**
([HIP hardware features](https://rocm.docs.amd.com/projects/HIP/en/latest/reference/hardware_features.html)).
Prefer **FP16** for hot paths:

- PyTorch: pass `dtype=torch.float16`.
- vLLM: `--dtype float16` (see [Running vLLM](../vllm/overview.md)).
- The [`rdna_extras`](../vllm/fork.md) fork adds quantized (W4A16 / FP8) RDNA2 kernels to cut VRAM and
  sidestep BF16 entirely.
