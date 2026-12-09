# vLLM fork progress (RDNA2 / gfx1030)

> **WIP snapshot:** Readable status of
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`.
> Dated **9 Dec 2026** from public merges + `#vllm-rdna` / `#hi2` / `#hix2` / `#forum` /
> `#llamacpp` / `#motherboard` / `#announcements` / `#benchmarks` / `#general`.
> Kernel file lists and older chronicle rows stay on [Fork landscape](fork.md).
> See [Verification status](../reference/verification.md#vllm-fork-progressmd).

## How to read this

| Layer | What you get |
|---|---|
| **Hub `v0.31.0-extras`** (11 Oct 2026) | Day-to-day Docker — [Running](running.md), [Onboard](onboarding.md) |
| **`rdna_extras` HEAD** | **v0.34.0** as of 7 Dec — clone + [host venv](host-venv.md) + [`serve_rdna.sh`](serve-scripts.md) |
| **Org GHCR `nightly`** | Source CI snapshot of HEAD — [Running](running.md#ghcr-nightly). Not a Hub bake. |
| **Open drafts** | Backlog / WIP — not a recipe until merged |

Published Hub tags **lag HEAD**. If a row says “Not Hub”, do not expect it on
`blivioniag/vllm-rdna:v0.31.0-extras` until a newer extras bake. Org GHCR
`nightly` tracks `rdna_extras` tip (anonymous pull **Needs verify**; this run still 401).

## Shipped in Hub `v0.31.0-extras` (11 Oct)

`#announcements` (11 Oct 2026): `rdna_extras` = upstream **vLLM 0.31.0** + RDNA port.
Bake: ROCm **7.14**, torch **2.12**, Triton **3.7.1**.

| Area | In the bake |
|---|---|
| Quants / MoE | W4A16 AWQ/GPTQ dense+MoE HIP; opt-in W4A8 prefill; MXFP4 MoE; EXL3 (27B recipe) |
| Attention / GDN | FA-RDNA2 (split decode), GDN HIP decode, fused hyper-connection |
| Spec / graphs | MTP=2; FULL_AND_PIECEWISE; decode-stall cap; shipped TunableOp table |
| Flash-Next PLE | `PLE=bf16\|int4\|int4-disk` — all three tested on 4× V620 |
| Launcher | `serve_rdna.sh RECIPE=flashnext-mtp2\|flashnext-mtp0\|flashnext\|27b-awq\|27b-exl3\|dsv4-flash\|full` |

Author-host 4× V620 TP=4 (probes / PPL / prefix cache / concurrency, 0 GPU faults):
Flash-Next AWQ ~**2000** PP, **45** (MTP-0) / **69** (MTP-2) TG, ~**205** agg @ 8 users —
**Fork-source**. Details: [fork.md v0.31 row](fork.md#consolidation-status).

## On HEAD since the bake (13–28 Oct)

Prefer these over Hub when you need the feature. Serve lines:
[Flash-Next serve](flash-next-serve.md), [Serve scripts](serve-scripts.md).

### Flash-Next / serving

| Merged | What landed | Serve |
|---|---|---|
| [`#96`](https://github.com/opengfx1030/vllm-rdna/pull/96) / [`#95`](https://github.com/opengfx1030/vllm-rdna/pull/95) (13 Oct) | **PP3** recipes `flashnext-pp3` / `flashnext-pp3-mtp2`; row-chunk INT8 shadows | [PP3](flash-next-serve.md#flash-next-3x-pp3) |
| [`#117`](https://github.com/opengfx1030/vllm-rdna/pull/117) (17 Oct) | **EXL3 Flash-Next** — `RECIPE=flashnext-exl3`, `PLE=exl3`, turboderp pack | [Serve scripts](serve-scripts.md) |
| [`#94`](https://github.com/opengfx1030/vllm-rdna/pull/94) (16 Oct) | **MonoKernel** decode — `--monokernel` / `VLLM_ROCM_MONO_DECODE=1` (off by default) | [MonoKernel](flash-next-serve.md#flash-next-monokernel) |
| [`#126`](https://github.com/opengfx1030/vllm-rdna/pull/126) (18 Oct) | MonoKernel **QSA indexer in HIP** | same |
| [`#130`](https://github.com/opengfx1030/vllm-rdna/pull/130) (19 Oct) | **HIP set default-on** for Flash-Next recipes (closes `#99`) | [HIP defaults](flash-next-serve.md#flash-next-hip-defaults) |
| [`#132`](https://github.com/opengfx1030/vllm-rdna/pull/132) (21 Oct) | **DFlash2** recipe `flashnext-dflash2` + FA-RDNA2 `BLHNC` draft | [DFlash2](flash-next-serve.md#flash-next-dflash2) |
| [`#137`](https://github.com/opengfx1030/vllm-rdna/pull/137) (24 Oct) | MTP-2 **MonoKernel** fault containment / status reduce | opt-in `--monokernel` |

### Correctness / graphs / AR

| Merged | What landed |
|---|---|
| [`#127`](https://github.com/opengfx1030/vllm-rdna/pull/127) (18 Oct) | Dynamic MTP graph shapes — **opt-in**; leave schedule unset for day-to-day ([note](../troubleshooting/vllm-flash-next.md#flash-next-dynamic-mtp)) |
| [`#128`](https://github.com/opengfx1030/vllm-rdna/pull/128) (19 Oct) | `rdna_ar` sticky abort → WEDGED ([hang](../troubleshooting/vllm.md#rdna-ar-silent-hang)) |
| [`#131`](https://github.com/opengfx1030/vllm-rdna/pull/131) (19 Oct) | Non-mono CUDA-graph hang: no SharedExperts aux-stream fork on gfx10x ([hang](../troubleshooting/vllm.md#non-mono-graph-hang)) |
| [`#107`](https://github.com/opengfx1030/vllm-rdna/pull/107) / [`#108`](https://github.com/opengfx1030/vllm-rdna/pull/108) (16 Oct) | Flash-Next TP4 `GPU_MAX_HW_QUEUES=4`; `ROCPROFILER_REGISTER_ENABLED=0` |

### Memory / dense / KV

| Merged | What landed | Notes |
|---|---|---|
| [`#138`](https://github.com/opengfx1030/vllm-rdna/pull/138) (25 Oct) | **INT4 KV** dtype `int4_fp16_block` (FP16 per-32-channel block scales); native **QSA** read | Opt-in `--kv-cache-dtype int4_fp16_block`. Other backends refuse it. **Not** Hub. MonoKernel path still **Needs verify** for this dtype. |
| [`#140`](https://github.com/opengfx1030/vllm-rdna/pull/140) (26 Oct) | **fp16 SSM** state (smaller mamba pages); derived prefill budget; **`W4A8=1` default** on `27b-awq` | Author-host 27B: 16k c=1 PP **860 → 1075** tok/s; c=8 agg out **42.5 → 52.3** — **Fork-source**. Quality paired PPL ~unchanged. |
| [`#146`](https://github.com/opengfx1030/vllm-rdna/pull/146) (28 Oct) | **TP2 AWQ MoE expert offload** — pinned-RAM expert banks + bounded GPU slots (`serve_offload.sh`) | Author-host **2× V620** Flash-Next AWQ MTP-2 — [2× serve](flash-next-serve.md#flash-next-2x-moe-offload). **Not** Hub. Supersedes draft `#37`. |
| [`#98`](https://github.com/opengfx1030/vllm-rdna/pull/98) (14 Oct) | Asymmetric W4A16 MoE for compressed-tensors AWQ | [Quantization](quantization.md) |

### Tooling / cleanup (HEAD hygiene)

[`#97`](https://github.com/opengfx1030/vllm-rdna/pull/97) prefix-cache off flag;
[`#100`](https://github.com/opengfx1030/vllm-rdna/pull/100)–[`#106`](https://github.com/opengfx1030/vllm-rdna/pull/106) / [`#88`](https://github.com/opengfx1030/vllm-rdna/pull/88) dead-path cleanup;
[`#92`](https://github.com/opengfx1030/vllm-rdna/pull/92) TunableOp grid expand;
[`#141`](https://github.com/opengfx1030/vllm-rdna/pull/141) stale-doc / lint fixes.

## On HEAD since 1–2 Nov (0.33 rebase)

`#vllm-rdna` (1 Nov): `rdna_extras` rebased **0.32.0** then **0.33.0** (Qwen4
readiness). No new Hub extras tag. Author: prefill looked better on 0.32 than
0.33 — **Community**.

| Landed | What | Notes |
|---|---|---|
| CI [`#151`](https://github.com/opengfx1030/vllm-rdna/pull/151) / [`#154`](https://github.com/opengfx1030/vllm-rdna/pull/154) | Source GHCR `ghcr.io/opengfx1030/vllm-rdna:nightly` (+ `:nightly-rocm7.14.0`, `:sha-<commit>`) | `--platform linux/amd64`. Day-to-day stays Hub **0.31**. |
| 2 Nov PLE graph fix | Breakable `FULL_AND_PIECEWISE` froze PLE layout → NaN / `!!!!` / `_ple_conv_kernel` | Fixed on HEAD: PLE breaks **PIECEWISE** only. Nightly from **before** that commit is unsafe. [Troubleshooting](../troubleshooting/vllm.md#033-nightly-ple-cuda-graphs) |
| `#vllm-rdna` 4–5 Nov (Community) | 4× Flash-Next HEAD A/B: one host 1k/512 c=1 decode **122 → ~150** t/s (`MAXBAT=2048`, INT4 PLE in RAM, MTP-2, W4A8 prefill). Author expected **~90–100**. Mixed **RDNA2+RDNA3** is **not** a wiki path. | **Needs verify**. Not a recipe. |
| [`#168`](https://github.com/opengfx1030/vllm-rdna/pull/168) (14 Nov) | **LeapQuant** INT8 GDN state — `RECIPE=flashnext-leapquant-mtp2` | Opt-in, lossy, gfx10x HIP. Not a day-to-day replacement for `flashnext-mtp2`. **Not** Hub. [LeapQuant](flash-next-serve.md#flash-next-leapquant) |
| [`#170`](https://github.com/opengfx1030/vllm-rdna/pull/170) (15 Nov) | LeapQuant **config flag** `--replayssm-state-dtype leapquant` (replaces `VLLM_RDNA_GDN_LEAPQUANT`; no alias) | Packing `VLLM_RDNA_GDN_LEAPQUANT_PACK=1` is a **no-op** at block 512. Same KV as `#168`. **Not** Hub. |
| [`#171`](https://github.com/opengfx1030/vllm-rdna/pull/171) (15 Nov) | **HI2** 27B TP=2 recipes `27b-hi2-tp2` / `27b-hi2-tp2-mtp2` | 2× V620 only. Switches off in code. **Not** Hub. [Quantization](quantization.md) |
| [`#172`](https://github.com/opengfx1030/vllm-rdna/pull/172) (16 Nov) | `gdn_attn` import after `#170`+`#171` | Without this, **no GDN model boots**. Pull HEAD / GHCR nightly **after** this merge. |
| [`#173`](https://github.com/opengfx1030/vllm-rdna/pull/173) (16 Nov) | TunableOp **rank files agree per key** | Data-only. Pre-fix, 531 keys disagreed across ranks (1023-row router GEMM). `rocm10-rocblas5.6` already agreed. [Rank agreement](../troubleshooting/vllm.md#tunableop-rank-agreement). |
| [`#175`](https://github.com/opengfx1030/vllm-rdna/pull/175) / [`#176`](https://github.com/opengfx1030/vllm-rdna/pull/176) (16 Nov) | Lean **EPLB** study + opt-in load counters | Decode EPLB / placement **no-go** at TP4/EP4 (ITL gain **0.02–0.19%**). Counters: `VLLM_RDNA_EPLB_STATS_DIR` (unset = off). Still skip upstream `--enable-eplb`. |
| [`#169`](https://github.com/opengfx1030/vllm-rdna/pull/169) / [`#174`](https://github.com/opengfx1030/vllm-rdna/pull/174) / [`#177`](https://github.com/opengfx1030/vllm-rdna/pull/177) / [`#189`](https://github.com/opengfx1030/vllm-rdna/pull/189) (16 Nov) | Flash-Next **GGUF** `RECIPE=flashnext-gguf-mtp0` | `--load-format qwen4exp_gguf`, UD-Q4_K_XL, MTP=0. Needs [`opengfx1030/vllm-gguf-plugin`](https://github.com/opengfx1030/vllm-gguf-plugin) (image after `#189`). **Not** Hub. [GGUF](flash-next-serve.md#flash-next-gguf). |
| [`#195`](https://github.com/opengfx1030/vllm-rdna/pull/195) (22 Nov) | **Inkling-2-Mini** native HIP — `RECIPE=inkling2-mini-tp{1,2,4}` | NVFP4/MXFP8 in-GEMM dequant, vision, prefix cache, 1M ctx at TP=2/4. **Not** Hub. [Inkling](inkling.md). |
| [`#196`](https://github.com/opengfx1030/vllm-rdna/pull/196) (23 Nov) | Inkling pipelined prefill attention tile + DSpark recipes | First DSpark files. Folded by `#208`. **Not** Hub. |

## On HEAD since 24–25 Nov (0.34 README + Inkling follow-ups)

Public `rdna_extras` README (25 Nov) names upstream **vLLM v0.34.0**. Hub bake
is still **0.31**. `#vllm-rdna` / `#general` (21 Nov) “0.34” talk is now
**Fork-source**, not unconfirmed.

| Landed | What | Notes |
|---|---|---|
| [`#198`](https://github.com/opengfx1030/vllm-rdna/pull/198) (24 Nov) | GHCR tag scheme | Prefer `:nightly` / `:nightly-0.34.0-rocm7.14.0`. Per-commit `:sha-*` is disposable. Git tag **`:v0.34.0`** is 19 Nov — **pre-Inkling**. [Running](running.md#ghcr-nightly) |
| [`#205`](https://github.com/opengfx1030/vllm-rdna/pull/205) (24 Nov) | TP=2/4 NVFP4 prefill K-tails | Author-host 1k TP2 **~1698 → ~2334** tok/s; TP4 **~3112 → ~3884**. Same-morning `#general`. **Not** Hub. |
| [`#207`](https://github.com/opengfx1030/vllm-rdna/pull/207) (24 Nov) | DSpark TP=1/2/4 | TP1 1k c=1 **~2085** PP / **~94** TG; TP2 **~3044** / **~136**; TP4 **~3867** / **~164**. **Not** Hub. |
| [`#208`](https://github.com/opengfx1030/vllm-rdna/pull/208) (24 Nov) | Recipe fold | Five files: `inkling2-mini-tp1`, `tp1-dspark`, `tp1-offload` (`#211`), `tp2`, `tp4`. Removed `*-dspark-adaptive` / `tp2-dspark` / `tp4-dspark`. DSpark **on by default** at TP=2/4 (`DSPARK=0` for plain). |
| [`#209`](https://github.com/opengfx1030/vllm-rdna/pull/209) (24 Nov) | TP=1 decode / KV | `MAXLEN=194000` (was 180k). DSpark K=2 **~104** tok/s; adaptive + 32k vocab **~172** tok/s. **Not** Hub. Do not copy PCI BDFs from the PR body. |
| [`#210`](https://github.com/opengfx1030/vllm-rdna/pull/210) (25 Nov) | Opt-in LoopCD (`arXiv:2610.02185`) | Default `LOOPCD_ALPHA=0` (off). Hidden `alpha=0.35` near-free; logits `0.25` adaptive **75% → 90%** on a 20-problem Math+Code set (~10% decode). **Fork-source**, not wiki-tested. |
| [`#211`](https://github.com/opengfx1030/vllm-rdna/pull/211) (25 Nov) | `inkling2-mini-tp1-offload` | TP=1 expert spill (`EXPERT_SLOTS=48`), `MAXLEN=65536`. Simulated 16 GiB peak **12.94 GiB**. **TP>1 refused.** Native copy slower than resident TP=1. |
| [`#213`](https://github.com/opengfx1030/vllm-rdna/pull/213) (25 Nov) | Inkling fused glue + DSpark K≤3 bucket + TP=2 KV | TP=2 DSpark `MAXLEN=760000` (was 720k); `ADAPTIVE=1` → `720000`. **Not** Hub. |
| [`#214`](https://github.com/opengfx1030/vllm-rdna/pull/214) (25 Nov) | Offload prefetch | `EXPERT_CACHE_COPY=native` and `EXPERT_CACHE_PREFETCH=1` are recipe **defaults**. **Not** Hub. |
| [`#215`](https://github.com/opengfx1030/vllm-rdna/pull/215) (25 Nov) | RDNA KV-margin floor | Engine default **1 GiB** on gfx10x (CDNA stays 3 GiB). Author-host TP=1 Inkling KV **7.08 → 9.08** GiB; decode **~55.3** unchanged. **Not** Hub. |
| [`#216`](https://github.com/opengfx1030/vllm-rdna/pull/216) (25 Nov) | LoopCD idle skip | `VLLM_INKLING2_LOOPCD_ENABLE` default **1**; set **0** to strip graph-baked LoopCD launches. **Not** Hub. |
| [`#217`](https://github.com/opengfx1030/vllm-rdna/pull/217) (25 Nov) | `27b-awq` RDNA2 switches + HI2 MoE | Recipe now sets unfused FA prefill, fused add-norm, in-place GDN, LM-head GEMV. Author-host **2×** 27B AWQ c=8 **147 → 190** tok/s. **Not** Hub. `RDNA_AR=1` with `VLLM_RDNA_AR_MAX_KB=256` and `VLLM_RDNA_AR_ONESHOT_KB=256`. |

## On HEAD since 26–28 Nov (kernels + PP3 + INT4 KV + decode)

`#vllm-rdna` (26 Nov, ~22:00 UTC) asked for lossy kernels to still report how much
token loss there is, including W8A8 prefill where token-exact is the wrong gate.
Merged [`#224`](https://github.com/opengfx1030/vllm-rdna/pull/224) (26 Nov 22:16 UTC)
puts that in the contributing contract. Git tip after
[`#227`](https://github.com/opengfx1030/vllm-rdna/pull/227) (27 Nov 15:59 UTC) is
`53f15741`. ROCm **7.14.0**, torch **2.12.0+rocm7.14.0**, Triton **3.7.1** remain
the wiki serve pin. gfx1030 stays off torch **2.15+** and Triton **3.9+**.
The `#227` author-host receipt used **ROCm 10.0** / torch **2.13** — do not treat
that as a new pin. `RECIPE=27b-awq` still sets `RDNA_AR=1` with both AR caps at
**256** KiB.

| Landed | What | Notes |
|---|---|---|
| [`#222`](https://github.com/opengfx1030/vllm-rdna/pull/222) (27 Nov 00:15 UTC) | Wave-7 BAR1 P2P `rdna_ar`, `moe_mxfp8` `BK=192`, opt-in Inkling MoE offload | Default numerics unchanged. Offload flags default **0**. Draft [`#223`](https://github.com/opengfx1030/vllm-rdna/pull/223) holds the monokernel split. **Not** Hub. |
| [`#221`](https://github.com/opengfx1030/vllm-rdna/pull/221) (27 Nov 05:41 UTC) | HIP W8A8 dense/HC prefill + QSA pipe KV fix + grouped MTP MoE prefill | Flags default **0**. QSA `>4.29 GiB` path is exact. Author-host 4× 16k PP **2552 → 3627** tok/s — **Fork-source**, taken before `#222` was in the same tree. **Not** Hub. |
| [`#228`](https://github.com/opengfx1030/vllm-rdna/pull/228) (27 Nov 06:53 UTC) | `RECIPE=flashnext-w8a8-mtp2` + long-context / passkey receipt cells | Sources `flashnext-mtp2` and turns the three W8A8 flags **on**. Default `flashnext-mtp2` stays off. Tools/recipes only. **Not** Hub. |
| [`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225) (27 Nov 06:59 UTC) | Restore PP=3 Qwen4Exp MTP after v0.34 `#60234` | `flashnext-pp3-mtp2` on `#217` (`93c59de2`) does **not** boot. Pull HEAD **after this**. [PP3 0.34](../troubleshooting/vllm-flash-next.md#flash-next-pp3-mtp-034). |
| [`#229`](https://github.com/opengfx1030/vllm-rdna/pull/229) (27 Nov 07:45 UTC) | Enforce ≥64k cells + passkey needle on Ready runtime PRs | CI/docs only (`check_pr_contract.py`). |
| [`#226`](https://github.com/opengfx1030/vllm-rdna/pull/226) (27 Nov 09:48 UTC) | Accept QSA `BLNHC` / `slot_outer` layout for `int4_fp16_block` | Unlocks INT4 KV on Flash-Next QSA. Author-host 4× `flashnext-mtp0`: **297,756 → 864,517** tokens (**2.90×**), PPL **+0.396%**, passkey **3/3** at 32k/64k/128k. Concurrent `MAXBAT=2048` serializes (INT4 `block_size=2048`); use **`MAXBAT≥2560`**. Default FP16 unchanged. **Not** Hub. [INT4 KV](quantization.md#int4-kv-cache-int4_fp16_block-head). |
| [`#227`](https://github.com/opengfx1030/vllm-rdna/pull/227) (27 Nov 15:59 UTC) | HIP decode kernels: INT8 GEMV/SE/HC `M=9..32`, Wave32 QSA sort, fp32-scale MoE, GDN vec | Default **on** (`VLLM_RDNA_DECODE_I8_MAX=32`, `VLLM_RDNA_HC_I8_MAX=16`; set both to **8** to roll back). Author-host 4× Flash-Next MTP-2: c=4 decode **38.1 → 62.2** tok/s/req (**+63%**); c=8 **+31%**. Receipt is **Flash-Next W4A16 TP4**, not Inkling (`#vllm-rdna` 27 Nov). **Not** Hub. |

## On HEAD since 28–29 Nov (27B W8A8, asymmetric W8A8, INT4 KV v2, INT8 KV)

`#vllm-rdna` (28–29 Nov) discussed 27B W8A8 prefill, the upstream **Rust** HTTP
frontend (`vllm-rs`), `#230` quality work, and an INT8 KV follow-up. Those
landed as public merges. Git tip after
[`#238`](https://github.com/opengfx1030/vllm-rdna/pull/238) (29 Nov 08:25 UTC) is
`d295dd7e14` (merge `32358dda`). Serve pin is still ROCm **7.14.0**, torch
**2.12.0+rocm7.14.0**, Triton **3.7.1**. Native W8A8 *checkpoints* are **not** a
path — `#vllm-rdna` (28 Nov): no useful public pack; keep converting AWQ W4A16.

| Landed | What | Notes |
|---|---|---|
| [`#231`](https://github.com/opengfx1030/vllm-rdna/pull/231) (28 Nov 22:29 UTC) | Hoisted FP32 W4A16/W4A8 group-scale; opt-in AWQ→W8A8 prefill; HI2 TP=1 GEMM slots; Rust recipes | `VLLM_RDNA2_AWQ_W8A8` default **0** (`prefill` / `1` to enable). Recipes: `27b-awq-tp2-w4a16` / `-w4a8` / `-w8a8`, `27b-awq-tp2-rust`, `27b-awq-tp1-rust`, `27b-hi2-tp1-rust`. Launcher `RUST_FRONTEND=1` → `VLLM_USE_RUST_FRONTEND`. Author-host **2×** `27b-awq` 1k c=1 PP **748.7 → 1444.6** tok/s with `prefill`. **Not** Hub. [Serve scripts](serve-scripts.md). |
| [`#237`](https://github.com/opengfx1030/vllm-rdna/pull/237) (29 Nov 02:29 UTC) | Asymmetric per-token INT8 activation scale for W8A8 prefill (rebased `#230`) | `VLLM_RDNA_W8A8_ASYM=1` is now on `flashnext-w8a8-mtp2`. vs exact FP16: KL **0.089 → 0.061**, top-1 **0.902 → 0.922**. `#230` closed into this merge. **Not** Hub. |
| [`#238`](https://github.com/opengfx1030/vllm-rdna/pull/238) (29 Nov 08:25 UTC) | `int4_fp16_block` **v2** (RHT + `half2` scales) + new `int8_fp16_block` KV | RHT default `VLLM_RDNA_INT4_KV_RHT=1`. INT8 KV is W8A8 `sdot4`, **1.60×** tokens vs FP16 on the author 4× receipt (**426,661** vs **266,945**). Concurrent INT4 overlap wants **`MAXBAT=4096`**. Default `auto` / FP16 unchanged. **Not** Hub. [INT4 / INT8 KV](quantization.md#int4-kv-cache-int4_fp16_block-head). |

## On HEAD since 29–30 Nov (HI2 Inkling, Rust recipes, INT8 dequant, MoE EP)

`#vllm-rdna` / `#hi2` (29 Nov) posted Inkling-2-Mini **HI2 3.5 bpw** recipes the
same afternoon they merged. Git tip after
[`#232`](https://github.com/opengfx1030/vllm-rdna/pull/232) (30 Nov 06:50 UTC) is
`b473bbad84b8`. Serve pin is still ROCm **7.14.0**, torch **2.12.0+rocm7.14.0**,
Triton **3.7.1**. Native NVFP4 `inkling2-mini-*` recipes are unchanged.

| Landed | What | Notes |
|---|---|---|
| [`#239`](https://github.com/opengfx1030/vllm-rdna/pull/239) (29 Nov 10:06 UTC) | Rust ByteLevel tokenizer arena + `RECIPE=flashnext-tp4-w8a8-rust` | Sources `flashnext-w8a8-mtp2`. `RUST_FRONTEND=1`, `language-model-only`, `--kv-cache-dtype int8_fp16_block`, `MAXBAT=4096`. **Not** Hub. |
| [`#240`](https://github.com/opengfx1030/vllm-rdna/pull/240) (29 Nov 17:38 UTC) | HI2 v4.1 MoE kernels (A8 `sdot4` + A16 `v_dot2`) + Inkling HI2 recipes | Pack [`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw). Recipes `inkling2-hi2-tp1` / `-tp1-dspark` / `-tp2`. Default `VLLM_RDNA2_HI2_ACT_MODE=a8` (`a16` = FP16 `v_dot2`). **Not** Hub. [Inkling HI2](inkling.md#hi2-35bpw). |
| [`#242`](https://github.com/opengfx1030/vllm-rdna/pull/242) (29 Nov 18:01 UTC) | `inkling2-hi2-tp1-rust` / `inkling2-hi2-tp2-rust` | `RUST_FRONTEND=1`. **`language-model-only`** — vision stays on the Python CLI recipes. Author-host TP=1 c=1 ~**89** vs Python ~**88** tok/s agg. **Not** Hub. |
| [`#244`](https://github.com/opengfx1030/vllm-rdna/pull/244) (29 Nov 19:01 UTC) | `flashnext-tp2-w8a8-offload-rust` + MTP-2 / monokernel offload fixes | **2×** Flash-Next AWQ, `--monokernel` expert cache (`EXPERT_SLOTS=80`), W8A8 prefill, Rust frontend, `MAXBAT=4096`. **Not** Hub. |
| [`#245`](https://github.com/opengfx1030/vllm-rdna/pull/245) (29 Nov 19:42 UTC) | Dockerfile.rdna builds release `vllm-rs` + wheel SDK `LD_LIBRARY_PATH` | Org GHCR `nightly` after this merge is the Docker path for `RUST_FRONTEND=1`. [Running](running.md#ghcr-nightly). |
| [`#236`](https://github.com/opengfx1030/vllm-rdna/pull/236) (29 Nov 23:20 UTC) | HIP dequant for `VLLM_RDNA_DENSE_INT8_ONLY` prefill | `VLLM_RDNA_DENSE_INT8_DEQUANT_HIP` default **1** (set **0** for `torch.mul`). Author-host PP3 A/B **+1.3–2.9%** prefill, bit-identical. **Not** a new recipe — it speeds the existing `ONLY` path. |
| [`#234`](https://github.com/opengfx1030/vllm-rdna/pull/234) (30 Nov 02:55 UTC) | `sqrtsoftplus` routers with expert counts missing from the HIP switch list | Torch fallback for pruned counts (e.g. 160 / 96). Helps DeepSeek-V4-class packs. **Not** a new `dsv4-flash` recipe. |
| [`#233`](https://github.com/opengfx1030/vllm-rdna/pull/233) (30 Nov 05:20 UTC) | Opt-in fp32-acc skinny GEMV (`VLLM_RDNA2_GEMV_BF16`, `VLLM_RDNA2_ROUTER_GEMV`) | Both **off** by default. Not a serve recipe. |
| [`#232`](https://github.com/opengfx1030/vllm-rdna/pull/232) (30 Nov 06:50 UTC) | MoE `moe_align_block_size` uses **global** expert count under EP | Fixes silent route loss on ranks `1..EP-1` for MXFP4 and W4A16. EP=1 unchanged. In-tree `dsv4-flash` still **Needs verify**. |

`#forum` (29 Nov): the same dual-PLX **8× V620** host that posted the 13/22 Nov
production snapshot re-ran Flash-Next AWQ **TP=4 × PP=2 (26,22)** after this
window (tree `a63a6b0010` → `8d596b073f`, `#239`). Community retune used
asymmetric W8A8 + dense INT8-only + `CAUSAL_CONV1D_RDNA2_*=0` + AR caps **256**
KiB. **Community / Needs verify** — [8× table](recipes.md#community-8x-flashnext).

## On HEAD since 30 Nov–1 Dec (W8A8 MTP4, TP=8 HI2, hier AR auto, TP DBO)

`#vllm-rdna` (30 Nov–1 Dec) discussed W8A8 quality, TP=8 Inkling, RCCL-bound
prefill, and a still-open prefill-kernel PR. Those that **merged** are below.
Git tip after [`#251`](https://github.com/opengfx1030/vllm-rdna/pull/251)
(30 Nov 21:37 UTC) is `1f74ef02f3`. Serve pin is still ROCm **7.14.0**, torch
**2.12.0+rocm7.14.0**, Triton **3.7.1**. Open
[`#250`](https://github.com/opengfx1030/vllm-rdna/pull/250) (Flash-Next prefill
kernels, **not** merged) is **not** a recipe.

| Landed | What | Notes |
|---|---|---|
| [`#243`](https://github.com/opengfx1030/vllm-rdna/pull/243) (30 Nov 11:45 UTC) | HC-up W8A8 rotation + `lm_head` exempt + `RECIPE=flashnext-w8a8-mtp4` | Prefill-only. `VLLM_RDNA_W8A8_ROT=full` and `VLLM_RDNA_W8A8_EXCLUDE=lm_head` default **on** the W8A8 path; optional `VLLM_RDNA_W8A8_SHIFT` after `VLLM_RDNA_W8A8_CALIB=capture:<dir>`. Decode stays bit-identical. vs exact FP16 (16×2048 docs): KL **0.05686 → 0.03730** (zero-calib) / **0.03486** (shift). Recipe sources `flashnext-w8a8-mtp2`, **MTP=4**, KV **4 GiB** so `MAXLEN=262144` boots. **Not** Hub. |
| [`#247`](https://github.com/opengfx1030/vllm-rdna/pull/247) (30 Nov 12:08 UTC) | TP=2 offload W4A8 `sdot4` + H2D ping-pong | Speeds `flashnext-tp2-w8a8-offload-rust`. Keep **`MAXBAT=4096`** (`8192` nearly doubled concurrent ITL p99). Author-host 2× prefill **+13.6–27.8%**. **Not** Hub. |
| [`#248`](https://github.com/opengfx1030/vllm-rdna/pull/248) (30 Nov 13:21 UTC) | `RECIPE=inkling2-hi2-tp8-rust` | Unlocks HI2 **TP=8** on 8× V620. DSpark `ADAPTIVE=1`, Rust frontend, **`language-model-only`**, `MAXLEN=1048576`, `MAXBAT=4096`. Author-host Launch80 vs TP=2: combined decode **110.4 → 167.3** tok/s; c=8 agg **287.6 → 412.6**; 8k PP **3161 → 4437**. **Fork-source**. Do not copy `PCI_BUSES`. **Not** Hub. [Inkling HI2](inkling.md#hi2-35bpw). |
| [`#249`](https://github.com/opengfx1030/vllm-rdna/pull/249) (30 Nov 17:30 UTC) | `VLLM_RDNA_AR_HIER=auto` cascaded dual-switch islands | Single-root dual-switch 8× boxes now split **4+4** instead of falling back to flat. `inkling2-hi2-tp8-rust` defaults **`auto`** (no hardcoded island list). **Not** Hub. |
| [`#251`](https://github.com/opengfx1030/vllm-rdna/pull/251) (30 Nov 21:37 UTC) | Opt-in prefill TP all-reduce dual-batch overlap | `VLLM_RDNA_TP_DBO=1`, `VLLM_RDNA_TP_DBO_MIN_TOKENS=2048`. Default **off**. DP=1, TP>1, large prefills only (decode graphs untouched). Author-host TP=4 long-ctx **+12–13%** PP; TP=8 screening **+33–46%** at 16–64k. Short 1k c=4/c=8 can **lose** a few percent. `#vllm-rdna` (30 Nov): RCCL-bound TP8 ~**1500** tok/s PP on one host — **Community**. **Not** Hub. |

`#motherboard` (30 Nov–2 Dec): an **ASRock ROMED8-2T** 4× V620 host had topology
tests pass on Ubuntu **6.8** + ROCm **10.1.0**, then
`hipIpcOpenMemHandle: invalid device pointer` after loading DeepSeek V4.1.
Kernel **7.0.0-42** hung with PCIe **BadTLP** — stay off the 7.0-class gap.
Same host (1 Dec): Rome **1P** can place the four cards on **different PCIe
root complexes**; cross-root **reads** were the slow path —
[P2P](../tuning/p2p.md#romed8-ubuntu) / [troubleshooting](../troubleshooting/vllm.md#hipipcopenmemhandle).

No new `rdna_extras` **merges** 1 Dec (tip still `1f74ef02f3` through that day).
`#vllm-rdna` (1 Dec) still called open [`#250`](https://github.com/opengfx1030/vllm-rdna/pull/250)
ready — GitHub remains **open**. Hy4-flash / QSA streaming landed 2 Dec — next
section.

## On HEAD since 2–3 Dec (Hy4-flash, QSA KV resident, W8A8 scratch fix)

`#vllm-rdna` (2–3 Dec) posted a working `RECIPE=hy4-flash-hi2-tp4-rust` line
after those PRs merged, plus a BIOS-reset ACS/SR-IOV P2P miss that looked like
“slow RCCL.” Those that **merged** are below. Git tip after
[`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258) (3 Dec 06:50 UTC) is
`01ff11c860`. Serve pin is still ROCm **7.14.0**, torch
**2.12.0+rocm7.14.0**, Triton **3.7.1**. Open
[`#250`](https://github.com/opengfx1030/vllm-rdna/pull/250) and stacked
[`#262`](https://github.com/opengfx1030/vllm-rdna/pull/262) were **not** recipes
that window (merged 6–7 Dec as `#267` / `#269`).

| Landed | What | Notes |
|---|---|---|
| [`#252`](https://github.com/opengfx1030/vllm-rdna/pull/252) (2 Dec 12:56 UTC) | Clamped SwiGLU HI2 `act_mode=2` + MLA `kv_b_proj` dense-INT8 exclude + `hy4-flash-hi2-tp4-rust.env` | Inkling default path stayed bit-identical. Recipe file only became a serve path after `#253`. **Not** Hub. |
| [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) (2 Dec 12:57 UTC) | HYV4-Flash (Hy4-flash) Wave32 HIP + DFly + INT8 UVA Engram | Pack [`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw). `RECIPE=hy4-flash-hi2-tp4-rust`, `MAXLEN=262144`, Rust frontend, **`language-model-only`**. Author-host 4× 1k PP ~**1373–1562** tok/s, decode **101.9–107.7** tok/s. `#vllm-rdna` (3 Dec): community TP=4 serve **runs**. **Fork-source**. **Not** Hub. [Hy4-flash](hy4-flash.md). |
| [`#254`](https://github.com/opengfx1030/vllm-rdna/pull/254) (2 Dec 20:23 UTC) | Opt-in host-authoritative QSA KV streaming | `--additional-config '{"qsa_kv_resident_tokens": 32768}'` (or `VLLM_RDNA_QSA_KV_RESIDENT_TOKENS`). Default **0** = off. Author-host 4× `flashnext-mtp2` INT4 KV **~3.93×** at 262k. **Not** a recipe default. [QSA KV](quantization.md#qsa-kv-resident). |
| [`#260`](https://github.com/opengfx1030/vllm-rdna/pull/260) (2 Dec 23:42 UTC) | Faster `serve_validate.sh` / `pr_receipt.sh` quiet windows | Tools/tests only. No runtime/kernel change. |
| [`#259`](https://github.com/opengfx1030/vllm-rdna/pull/259) (2 Dec 23:46 UTC) | Dense INT8 dequant scratch aliasing / capture / aux-stream fix | `#252` collapsed `_SCRATCH` to one buffer per device and garbage-PPL’d `flashnext-w8a8-*` (`ONLY=1`) until this. Pull HEAD **after this** for W8A8. **Not** Hub. |
| [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258) (3 Dec 06:50 UTC) | Hy4-flash prefill kernels + 2-shot `rdna_ar` | Author-host `hy4-flash-hi2-tp4-rust` 1k–128k PP **+34.9% to +59.5%**, ITL p50 **−1.1% to −4.6%**. Tip `01ff11c860`. **Not** Hub. |

`#vllm-rdna` (2 Dec): after a **CPU upgrade**, BIOS reset left **SR-IOV** and
**ACS** on so P2P hairpinned through the CPU — Flash-Next TP=4 prefill ~**2000**
tok/s @ 16k until those knobs were restored —
[ACS after BIOS reset](../tuning/p2p.md#acs-bits). **Community / Needs verify.**

## On HEAD since 3–4 Dec (FITQ v1 + FA prefill)

[`#261`](https://github.com/opengfx1030/vllm-rdna/pull/261) merged 3 Dec 11:09 UTC
(`b71ef50a`). `#general` / `#vllm-rdna` (3 Dec) pointed at the PR. Follow-ups
[`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263) (FITQ DFlash2) and
[`#256`](https://github.com/opengfx1030/vllm-rdna/pull/256) (`fa_rdna2` prefill)
landed the same window. Tip after `#256` was **`32d4cd85`**; `#257` then
`315fcb70`. **Not** Hub. Day-to-day Flash-Next stays `RECIPE=flashnext-mtp2`.
Open `#250` / `#262` were still **not** recipes that window (merged 6–7 Dec as `#267` / `#269`).

| Landed | What | Notes |
|---|---|---|
| [`#261`](https://github.com/opengfx1030/vllm-rdna/pull/261) (3 Dec 11:09 UTC) | Native FITQ v1 kernels + `.fitq` loader + `RECIPE=flashnext-fitq-mtp0` | Pack [`Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake). Spec [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq). TP=4, expert-parallel, **MTP=0** (checkpoint has 0 MTP tensors), `language-model-only`, `--load-format fitq`. Author-host 4× WikiText-2 PPL **4.71**, 1k/512 c=1 **49.31** tok/s, c=8 agg **214.16**. **Fork-source**. **Not** Hub. [FITQ](flash-next-serve.md#flash-next-fitq). |
| [`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263) (3 Dec 16:11 UTC) | FITQ dense-packed DFlash2 drafters + `RECIPE=flashnext-fitq-dflash2` | Default drafter [`Morrowmake/Qwen3.8-Flash-Next-DFlash2-FITQ-6.00bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-DFlash2-FITQ-6.00bpw-Morrowmake); `DFLASH_MODEL=incoai/Qwen3.8-Flash-Next-DFlash2` for BF16. `--load-format auto`. Author-host 4× 1k/512 c=1 decode **71.56** tok/s, c=8 agg **216.34**. **Fork-source**. **Not** Hub. |
| [`#256`](https://github.com/opengfx1030/vllm-rdna/pull/256) (4 Dec 06:21 UTC) | `fa_rdna2` prefill 2D tiling / ping-pong / sdot4 PV / L3 swizzle | No new env-var defaults. Author-host standalone FP16 D=128 **3.48 → 12.21** TF/s; `27b-hi2-tp2` 2× 128k/512 c=1 PP **+63.6%**. Tip `32d4cd85`. **Not** Hub. |
| [`#257`](https://github.com/opengfx1030/vllm-rdna/pull/257) (4 Dec 11:39 UTC) | `fa_rdna2` TU split + `KVStorageTraits` (zero D=256 spills) | Stacked on `#256`. Author-host `27b-hi2-tp2` extra **+3.2% to +10.5%** PP (16k–128k). Merge `315fcb70`. **Not** Hub. |

## On HEAD since 5 Dec (Qwen4-35B-A3B)

[`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) merged 5 Dec 07:31 UTC
(`b13917f1`). `#general` / `#vllm-rdna` (4–6 Dec) discussed first-day Qwen4
llama.cpp numbers; the vLLM stock recipes landed the next morning, then HI2 v5
and 1×/2× vision recipes the same afternoon. **Not** Hub. Day-to-day Flash-Next
stays `RECIPE=flashnext-mtp2`. `#267` / `#268` / `#269` landed 6–7 Dec — next
section.

| Landed | What | Notes |
|---|---|---|
| [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec 07:31 UTC) | `RECIPE=qwen4-35b-mtp2` / `qwen4-35b-mtp0` + gfx1030 GEMV stagger / MoE `-1` skip / QSA stride / conv1d null-block | Stock [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) BF16 as FP16, TP=4, `PLE=bf16`, `--tokenizer …/tokenizer-compat`. Author-host 4× MTP=2 1k c=1 **127.0** tok/s / c=8 **380.0**; MTP=0 **78.0** / **299.9**. `VLLM_RDNA_HIP_PREFILL_GEMM` on in these recipes only. Tip `b13917f1`. **Fork-source**. **Not** Hub. [Qwen4](qwen4.md). |
| [`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) (5 Dec 16:35 UTC) | HI2 v5.0 runtime (`format_version="5.0"`, `gauss_lm_i8`) for Qwen4-35B-A3B | `--quantization hi2`. Author-host 4× HI2 pack MTP=2 1k c=1 **167.5** tok/s / c=8 agg **495.9**. Disk PLE `engram-disk` / `hi2-disk` ~**0.41 GiB** `VmLck`. Merge `ba7b6d1a`. **Fork-source**. **Not** Hub. |
| [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) (5 Dec 20:55 UTC) | `RECIPE=qwen4-35b-hi2-tp1` / `qwen4-35b-hi2-tp2` + native HIP ViT | Pack [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw). Vision-on. Author-host 1× 1k c=1 **116.4** tok/s / 2× **154.4**. Tip was `6f64da6d` until `#268`. `#general` / `#vllm-rdna` (6 Dec) 1×/2×/4× BetterBench **Community / Needs verify**. **Not** Hub. [Qwen4 HI2](qwen4.md#hi2-v5). |

`#vllm-rdna` (4 Dec): community KV **VRAM→RAM→disk** used native
`--kv-offloading-size` plus `--kv-transfer-config` `OffloadingConnector` /
`TieringOffloadingSpec` with an `fs` secondary tier. **Needs verify.** Disk KV
wear and restore-loop caveats still apply —
[KV offload](../troubleshooting/vllm.md#upstream-kv-offload-tanks-decode).

`#vllm-rdna` (4 Dec): on the then-open `#250` / `#262` tree (not `rdna_extras`
tip that day), community Flash-Next reported ~**4000** tok/s prefill and
**>140** tok/s decode, with a second agent staying **40–80** tok/s while
another prefills (was **<15**). Those trees **merged** as `#267` / `#269`
on 6–7 Dec — next section.

## On HEAD since 6–7 Dec (HI2 codebook, Flash-Next prefill + mixed-step)

`#vllm-rdna` / `#general` (6 Dec) posted a public Qwen4 HI2 BetterBench report
and a codebook quality merge; Flash-Next then landed the long-open prefill
and mixed-step stacks. Git tip after
[`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (7 Dec 01:07 UTC)
is **`e7dce791`**. Serve pin is still ROCm **7.14.0**, torch
**2.12.0+rocm7.14.0**, Triton **3.7.1**. **Not** Hub. Day-to-day Flash-Next
stays `RECIPE=flashnext-mtp2`; W8A8 MTP4 is the recipe that picks up `#267` /
`#269` defaults.

| Landed | What | Notes |
|---|---|---|
| [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec 14:35 UTC) | HI2 v5 default `gauss_lm_i8` codebook matches the normative spec | Python table only (no HIP rebuild). Author-host 2× `qwen4-35b-hi2-tp2` WikiText-2 PPL **6.70 → 6.53** (−2.51%); ITL/TTFT flat. `#vllm-rdna` / `#general` (6 Dec): same speed, better results. Merge `b31f9a6e`. **Fork-source**. Pull this for Qwen4 HI2. [Qwen4 HI2](qwen4.md#hi2-v5). |
| [`#267`](https://github.com/opengfx1030/vllm-rdna/pull/267) (6 Dec 20:31 UTC) | Flash-Next prefill kernels + zero-copy pipeline (rebased `#250`) | Closes `#250`. HIP QSA dense causal, GDN occupancy, fused HC/MoE quant, split-K. Author-host 4× `flashnext-w8a8-mtp4` cold c=1 16k PP **~3878 → ~4236** tok/s class. `#vllm-rdna` (6 Dec): community “PP change is nuts.” **Fork-source** / Discord **Needs verify**. Merge `12e29405`. **Not** a new recipe file. |
| [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (7 Dec 01:07 UTC) | MixedStepController, W8A16 small-M, adaptive MTP (rebased `#262`) | Closes `#262`. **Removes** `#36` `VLLM_RDNA_DYNAMIC_PREFILL` on HEAD. `flashnext-w8a8-mtp4` now defaults `MTP_DYNAMIC_MODE=adaptive`, `DECODE_STALL_MS=285`, `DECODE_SHARE=0.20`, `CG_PREFILL_SIZES` includes **1056**. Author-host 4× stock recipe 1k c=1 **121.2** tok/s / 16k c=1 **129.1** / 1k c=8 agg **278.0**. Tip `e7dce791`. **Fork-source**. Hub **`v0.31.0-extras` still has `#36`**. |

`#general` / `#vllm-rdna` (6 Dec): public BetterBench 0.6.1 of Qwen4 HI2 on
1×/2×/4× V620 (tree `6f64da6d`, **before** `#268`) —
[report](https://blivioniag.github.io/benchmarks/qwen4-35b-a3b-hi2-v620/REPORT.html).
TP=4 is `-tp2` + `TP=4`, **not** a shipped recipe. Combined decode **100.9 /
131.1 / 155.5** tok/s. **Community / Needs verify.**

## On HEAD since 8 Dec (HI2 v6)

[`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) merged 8 Dec 12:49 UTC
(`c534871d`). Same `qwen4-35b-hi2-tp*` recipes auto-dispatch on
`format_version="6.0"`. **Not** Hub. Day-to-day Flash-Next stays
`RECIPE=flashnext-mtp2`.

| Landed | What | Notes |
|---|---|---|
| [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec 12:49 UTC) | HI2 v6.0 `u24_trellis` runtime + gfx1030 HIP kernels | Pack [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw). Author-host 2× `qwen4-35b-hi2-tp2` 1k c=1 **154.26** tok/s / **3959** PP; 16k c=1 **149.49** / **3999** PP; served PPL **6.85** vs **7.20** v5. Merge `c534871d`. `#vllm-rdna` (9 Dec): roughly on par with Unsloth UD-Q4_K_XL; not a Flash-Next/AWQ quality claim. hix2 still **v5 only**. **Fork-source**. **Not** Hub. [Qwen4 HI2 v6](qwen4.md#hi2-v6). |

## Open backlog (selected)

Do **not** treat drafts as recipes. Full list:
[open PRs on `rdna_extras`](https://github.com/opengfx1030/vllm-rdna/pulls?q=is%3Aopen+base%3Ardna_extras).

| Track | PR | Why it matters |
|---|---|---|
| INT8 KV + scales | Draft [`#71`](https://github.com/opengfx1030/vllm-rdna/pull/71) | `#vllm-rdna` (21 Oct) restore track. Merged `#238` is a **different** shipped dtype (`int8_fp16_block`). Do not treat `#71` as that recipe. |
| Dynamic speculative drafting | Draft [`#125`](https://github.com/opengfx1030/vllm-rdna/pull/125) | Proper per-step K; builds on `#119`/`#127` |
| Vectorized `rdna_ar` | Open [`#129`](https://github.com/opengfx1030/vllm-rdna/pull/129) | Left out of `#130` |
| MonoKernel MTP drafter | Draft [`#109`](https://github.com/opengfx1030/vllm-rdna/pull/109) | Drafter still off-mono today |
| MonoKernel PP3 | Draft [`#116`](https://github.com/opengfx1030/vllm-rdna/pull/116) | Do not combine `--monokernel` with `flashnext-pp3*` yet |
| EXL3 Flash-Next MTP / vision / MoE cut | Drafts [`#122`](https://github.com/opengfx1030/vllm-rdna/pull/122) / [`#123`](https://github.com/opengfx1030/vllm-rdna/pull/123) / [`#124`](https://github.com/opengfx1030/vllm-rdna/pull/124) | `flashnext-exl3` is MTP=0 for now |
| DFlash2 BF16 GEMV opts | Draft [`#135`](https://github.com/opengfx1030/vllm-rdna/pull/135) | Follow-up to `#132` |
| W8A8 sdot4 dense/MoE | Draft [`#93`](https://github.com/opengfx1030/vllm-rdna/pull/93) | Explore — not day-to-day. Merged `#221` is the HIP W8A8 **prefill** path (opt-in recipe `flashnext-w8a8-mtp2`) |
| Inkling decode MoE monokernel | Draft [`#223`](https://github.com/opengfx1030/vllm-rdna/pull/223) | Split out of `#222`. **Not** a recipe. |
| Disagg prefill/decode | Open [`#23`](https://github.com/opengfx1030/vllm-rdna/pull/23) | Cross-PLX KV bridge — Needs verify |
| GLM-5.3 / Glm5Next | Drafts [`#51`](https://github.com/opengfx1030/vllm-rdna/pull/51) / [`#133`](https://github.com/opengfx1030/vllm-rdna/pull/133) | Correctness WIP |
| Tiered expert budgets + hybrid KV paging | Draft [`#148`](https://github.com/opengfx1030/vllm-rdna/pull/148) | `#vllm-rdna` (30 Oct): follow-up to merged `#146`. Live paging **stalls**; PR stays **draft** until mixed-workload gaps look acceptable. **Not** a recipe. |
| RidgeFill late-layer cache fill | Open [`#155`](https://github.com/opengfx1030/vllm-rdna/pull/155) | `#vllm-rdna` (4–6 Nov) + PR verdict **6 Nov**: opt-in `VLLM_RDNA_RIDGEFILL` **defaults off**. Fill path is exact; **no map set met the quality gate**. **Not** a recipe. |
| Native oQ6e kernels | Draft [`#178`](https://github.com/opengfx1030/vllm-rdna/pull/178) | `#vllm-rdna` (16 Nov): still **not** a serve path. Public HF packs exist; HIP recipe does not. [Quantization](quantization.md). |
| QSA KV ping-pong | Open [`#255`](https://github.com/opengfx1030/vllm-rdna/pull/255) | Follow-up to merged `#254`. **Not** a recipe. |

`#vllm-rdna` (21 Oct): community DeepSeek-V4-Flash correctness write-up on a fork of
`rdna_extras` (bf16→fp16 cast, logits all-gather, EP routing). HEAD
[`#232`](https://github.com/opengfx1030/vllm-rdna/pull/232) / [`#234`](https://github.com/opengfx1030/vllm-rdna/pull/234)
(30 Nov) fix EP route alignment and missing `sqrtsoftplus` expert counts.
In-tree `RECIPE=dsv4-flash` still **Needs verify** — [serve](flash-next-serve.md#deepseek-v4-flash).
`#vllm-rdna` (30 Nov) also posted a **custom** IQ2 / hybrid 4× V620 DeepSeek V4.1
Flash stack (decode **31–43** tok/s, 30k PP **~466**; DSpark on the IQ2 pack) —
**Needs verify**, not those in-tree recipes. Same thread: an **8×** full-weight
try was ~**470** PP / ~**30** decode — still **Needs verify**.

## Practical defaults (9 Dec)

| Goal | Prefer |
|---|---|
| Docker / least friction | Hub **`v0.31.0-extras`** (still the published bake) |
| HEAD / 0.34 kernels in Docker | Org GHCR **`nightly`** / `:nightly-0.34.0-rocm7.14.0` — pull a digest **after `#270`** (8 Dec; includes Qwen4 `#264`/`#265`/`#266`/`#268`/`#270`, Flash-Next prefill `#267`, mixed-step `#269`), or clone merge `c534871d`. Do **not** use `:v0.34.0` for Inkling (19 Nov). Anonymous GHCR pull **Needs verify**. |
| 4× Flash-Next day-to-day on HEAD | `RECIPE=flashnext-mtp2` (+ HIP defaults from `#130`; `#227` decode kernels are **on**). W8A8 prefill stays **off** unless you pick `flashnext-w8a8-mtp2`. HEAD after `#269`: `#36` `VLLM_RDNA_DYNAMIC_PREFILL` is **gone**; mixed-load on `flashnext-w8a8-mtp4` uses `DECODE_STALL_MS=285`. `#vllm-rdna` (27 Nov): one 4× host **>3k** tok/s PP and **100–170** tok/s TG with MTP. **Community**. Leapdragon-era images still sit around **~1900** PP / **~68** TG. |
| Faster Flash-Next decode experiment | HEAD `#227` is already the default HIP decode path. `EXTRA_ARGS="--monokernel"` remains an ITL A/B. Set `VLLM_RDNA_DECODE_I8_MAX=8` and `VLLM_RDNA_HC_I8_MAX=8` to roll `#227` back. |
| 3× Flash-Next | `RECIPE=flashnext-pp3` or `flashnext-pp3-mtp2` — HEAD **after `#225`**. `#217` / `93c59de2` MTP2 does **not** boot. Prefer `nightly-rocm7.14.0` after that merge. |
| Opt-in W8A8 Flash-Next prefill | `RECIPE=flashnext-w8a8-mtp2` (`#228` + `#237` + `#243` rotation / `lm_head` exempt). MTP=4 sibling `flashnext-w8a8-mtp4`. Lossy. Pull **after `#269`** (prefill `#267` + mixed-step / adaptive MTP). `#vllm-rdna` (6 Dec): community PP jump on that tree. **Needs verify**. **Not** Hub. |
| Flash-Next GGUF (HEAD) | `RECIPE=flashnext-gguf-mtp0` + `GGUF_DIR=` (plugin fork, not PyPI). **Not** Hub. |
| Flash-Next FITQ (HEAD) | `RECIPE=flashnext-fitq-mtp0` (`#261`). DFlash2 sibling `flashnext-fitq-dflash2` (`#263`). Pack [`Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake). **Not** Hub. [FITQ](flash-next-serve.md#flash-next-fitq). |
| Longer KV on QSA path | HEAD **after `#238`**: `--kv-cache-dtype int4_fp16_block` (v2 RHT) or `int8_fp16_block`. Concurrent INT4: **`MAXBAT=4096`**. Default FP16 is still the day-to-day dtype. Opt-in host streaming: `#254` `qsa_kv_resident_tokens` (default **off**). |
| Long-context TP prefill (RCCL-bound) | Opt-in `VLLM_RDNA_TP_DBO=1` (`#251`). Default **off**. Leave off for short concurrent 1k batches. |
| 2× Flash-Next (weights do not fit) | HEAD `tools/rdna/mono/serve_offload.sh` (`#146`) or opt-in `RECIPE=flashnext-tp2-w8a8-offload-rust` (`#244` + `#247` W4A8 ping-pong, keep `MAXBAT=4096`). **Needs verify** on a second host. llama.cpp RAM/MoE offload remains the non-HEAD path. |
| 27B AWQ prefill | Day-to-day `RECIPE=27b-awq` (`W4A8=1` + `#217` switches). HEAD **after `#231`**: opt-in `27b-awq-tp2-w8a8` / `27b-awq-tp2-rust` (2×) or `27b-awq-tp1-rust` (1×). **Not** Hub. |
| Spec draft A/B | Native **MTP-2** first; `flashnext-dflash2` for short/single-user experiments |
| LeapQuant GDN experiment (HEAD) | `RECIPE=flashnext-leapquant-mtp2` (`#168`/`#170`, after `#172`) — opt-in, lossy; 1k c=1 is slower. Stay on `flashnext-mtp2` unless you are A/B'ing. Do not set `VLLM_RDNA_GDN_LEAPQUANT`. |
| 2× 27B HI2 (HEAD) | `RECIPE=27b-hi2-tp2` (or `-mtp2` for c=1). **Not** Hub. |
| Inkling-2-Mini (HEAD, 0.34) | Native NVFP4: `RECIPE=inkling2-mini-tp1` (1× 32 GB) / `-tp1-dspark` / `-tp1-offload` (16 GB) / `-tp2` / `-tp4`. HI2 3.5 bpw: `inkling2-hi2-tp1` / `-tp1-dspark` / `-tp2` (`#240`; Rust siblings `#242` are text-only). **8×:** `inkling2-hi2-tp8-rust` (`#248`/`#249`). TP=2/4 DSpark **on by default**. **Not** Hub. |
| Hy4-flash HI2 (HEAD, 4×) | `RECIPE=hy4-flash-hi2-tp4-rust` (`#253` + `#258`). Pack [`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw). Rust / **`language-model-only`**. **Not** Hub. [Hy4-flash](hy4-flash.md). |
| Qwen4-35B-A3B (HEAD, 4× stock / 1–2× HI2) | Stock BF16: `RECIPE=qwen4-35b-mtp2` (or `qwen4-35b-mtp0`) (`#264`). HI2 v5: `qwen4-35b-hi2-tp1` / `-tp2` (`#266` + codebook `#268`) + [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw). HI2 v6: same recipes + [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw) (`#270`). **Not** Hub. [Qwen4](qwen4.md). |

## Related

- [Fork landscape + chronicle](fork.md) — repos, kernels, full consolidation table
- [Flash-Next](flash-next.md) / [Serve lines](flash-next-serve.md)
- [Serve scripts](serve-scripts.md)
- [Verification](../reference/verification.md)
