# Fork serve scripts

> **WIP / fork-source.** See [Verification status](../reference/verification.md#serve-scriptsmd).
> Knobs below are the in-tree launcher on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna)
> (`tools/rdna/serve_rdna.sh`, `tools/rdna/recipes/*.env`, `tunableop/README.md`).
> Same path on `rdna_extras` (v0.31.0 as of 11 Oct 2026). The old 0.28 line is
> [`rdna_extra/v0.28.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.28.0).
> Build the venv first: [Host venv](host-venv.md). First-time V620 path:
> [Onboard](onboarding.md). Card-count picks stay on [Recipes](recipes.md). Flash-Next graph
> history stays on
> [Serve lines](flash-next-serve.md).

The fork ships **one** serve entry point under `tools/rdna/` (moved from the old
`scripts/` tree). A recipe file holds only that config’s deltas. The script owns
the venv, ROCm library path, TunableOp profile, GPU selection, cache roots,
stale-worker teardown, and the `vllm serve` argv.

Run it from a checkout of the branch you built (`rdna_extras` is the v0.31.0
line). Hub **`v0.31.0-extras`** is the matching Docker bake and already includes this
launcher’s PLE / P2P knobs:

```sh
MODEL=/path/to/checkpoint VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=<name> [KEY=value …]
```

`MODEL` and `VENV` (or an already-activated `$VIRTUAL_ENV`) are required. Nothing
in the script or the recipes bakes in a home directory, host, or IP.

`RECIPE` is a **script argument** (`RECIPE=name` on the command line). `MODEL`
and `VENV` are environment variables; a trailing `KEY=value` can set them too.
Precedence, lowest to highest: **recipe file → caller environment → trailing
`KEY=value`**.

The launcher defaults `HF_HUB_OFFLINE=1` and `TRANSFORMERS_OFFLINE=1`. Pass a
**local checkpoint** in `MODEL`. To pull a Hub id on this run, export
`HF_HUB_OFFLINE=0` and `TRANSFORMERS_OFFLINE=0` in the caller environment.

**2× Flash-Next expert offload** is a **sibling** wrapper, not a `RECIPE=` row:
`tools/rdna/mono/serve_offload.sh` after [`#146`](https://github.com/opengfx1030/vllm-rdna/pull/146)
(28 Oct). Same `MODEL` / `PLE_QUANT_DIR` hygiene — [2× serve](flash-next-serve.md#flash-next-2x-moe-offload).

## Recipes

Files live in [`tools/rdna/recipes/`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extras/tools/rdna/recipes).
Copy one and change only the deltas to add a config.

| Recipe | Model / config | Defaults worth knowing |
|---|---|---|
| `flashnext-mtp2` | Flash-Next AWQ-W4A16, **MTP=2**. Recipe note (27 Sep 2026): MTP=2 wins at **8×16k / 1k, c=8**. Daily 4× path. | TP=4, port **18096**, API server, `MAXLEN=262144`, block size **1024**, KV **4026531840**, `COMPILE_MODE=3`, `FULL_AND_PIECEWISE`, `ATTN=fa`, V2 runner. `#107` (16 Oct): `GPU_MAX_HW_QUEUES=4` on Flash-Next **TP4** recipes (launcher default stays **2**). `#130` (19 Oct): HIP set **on** by default (not Hub). Opt-in MonoKernel: `EXTRA_ARGS="--monokernel"` — [serve](flash-next-serve.md#flash-next-monokernel). Merged [`#221`](https://github.com/opengfx1030/vllm-rdna/pull/221) W8A8 prefill flags stay **off** here. |
| `flashnext-dflash2` | Flash-Next AWQ-W4A16 + **DFlash2** BF16 drafter. Merged [`#132`](https://github.com/opengfx1030/vllm-rdna/pull/132) (21 Oct). **Not** Hub. MTP-2 still faster in the PR A/B. | Same TP4 / graphs family as `flashnext-mtp2`. Default **3** draft tokens; `DFLASH_TOKENS=2` for the measured 16k c=8 ladder. Recipe sets `EXTRA_ARGS=--monokernel`. — [DFlash2](flash-next-serve.md#flash-next-dflash2). |
| `flashnext-leapquant-mtp2` | Flash-Next AWQ-W4A16 + **LeapQuant** INT8 GDN state. Merged [`#168`](https://github.com/opengfx1030/vllm-rdna/pull/168) (14 Nov) + [`#170`](https://github.com/opengfx1030/vllm-rdna/pull/170) (15 Nov). **Opt-in, lossy.** **Not** Hub. Daily path stays `flashnext-mtp2`. Pull HEAD after [`#172`](https://github.com/opengfx1030/vllm-rdna/pull/172). | Same TP4 / MTP=2 / `FULL_AND_PIECEWISE` family, but **block size 512** and `REPLAYSSM_STATE_DTYPE=leapquant`. Recipe sets `EXTRA_ARGS=--monokernel`. Do **not** export `VLLM_RDNA_GDN_LEAPQUANT`. — [LeapQuant](flash-next-serve.md#flash-next-leapquant). |
| `flashnext-gguf-mtp0` | Flash-Next **UD-Q4_K_XL GGUF** (`--load-format qwen4exp_gguf`). Merged [`#169`](https://github.com/opengfx1030/vllm-rdna/pull/169) / [`#189`](https://github.com/opengfx1030/vllm-rdna/pull/189) (16 Nov). **Not** Hub. MTP=0, text only. | Port **18096**, TP=4, `MAXLEN=32768`, KV **2 GiB**. **`GGUF_DIR` required** (shard folder). `MODEL` is the HF config/tokenizer dir, not the GGUF. Needs [`opengfx1030/vllm-gguf-plugin`](https://github.com/opengfx1030/vllm-gguf-plugin) (GHCR nightly after `#189` has it). — [GGUF](flash-next-serve.md#flash-next-gguf). |
| `flashnext-fitq-mtp0` | Flash-Next **FITQ v1** ([`Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake)). Merged [`#261`](https://github.com/opengfx1030/vllm-rdna/pull/261) (3 Dec). **Not** Hub. MTP=0, text only. | Port **18096**, TP=4, expert-parallel, `MAXLEN=262144`, KV **4026531840**, `PLE=bf16`, `--load-format fitq`. Spec [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq). Pull HEAD **after `#261`**. — [FITQ](flash-next-serve.md#flash-next-fitq). |
| `flashnext-fitq-dflash2` | Same FITQ target + **DFlash2** drafter. Merged [`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263) (3 Dec). **Not** Hub. | Sources the FITQ TP4 family. Default `DFLASH_MODEL=` [`Morrowmake/Qwen3.8-Flash-Next-DFlash2-FITQ-6.00bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-DFlash2-FITQ-6.00bpw-Morrowmake); override `DFLASH_MODEL=incoai/Qwen3.8-Flash-Next-DFlash2` for BF16. `DFLASH_TOKENS=3`, `RDNA_DFLASH2_DRAFT_BF16=1`, `--load-format auto`. Pull HEAD **after `#263`**. — [FITQ](flash-next-serve.md#flash-next-fitq). |
| `flashnext-mtp0` | Same family, **MTP=0**. Recipe note: MTP=0 wins at **8×1k / 512, c=8** (short prompts). | Same ports and graphs as `flashnext-mtp2`, with `MTP=0`. |
| `flashnext` | Flash-Next **production** stack: tools + reasoning, six in-flight sequences. Separate from `flashnext-mtp0`. | Port **18094**, `--host 0.0.0.0`, CLI entry, KV **7000000000**, `gpu-memory-utilization 0.90`, block size **1024**, `ATTN=fa`, V2 runner. |
| `flashnext-exl3` | Flash-Next **EXL3** ([`turboderp/Qwen3.8-Flash-Next-exl3`](https://huggingface.co/turboderp/Qwen3.8-Flash-Next-exl3)). Merged [`#117`](https://github.com/opengfx1030/vllm-rdna/pull/117) (17 Oct). **Not** Hub. | Port **18094**, TP=4, **MTP=0**, `PLE=exl3`, expert-parallel on, `FULL_AND_PIECEWISE`, AOT compile **off**. Drafts `#122`/`#123`/`#124` for MTP/vision/MoE. |
| `flashnext-pp3` | Flash-Next AWQ-W4A16, **PP=3 / TP=1**, MTP=0. Merged [`#96`](https://github.com/opengfx1030/vllm-rdna/pull/96) (13 Oct). **Not** in Hub `v0.31.0-extras`. | Port **18096**, partition **16,16,16**, `MAXLEN=262144`, `KV=auto`, `GMEM=0.95`, SEQS=8, MAXBAT=2048, dense INT8 **ONLY**, text-only. `#vllm-rdna` (16 Nov): PP3 **not recently re-tested**; dense INT8 may misbehave; prefer GHCR `nightly-rocm7.14.0`. [PP3](flash-next-serve.md#flash-next-3x-pp3). |
| `flashnext-pp3-mtp2` | Same layout, **MTP=2**. Needs a W4A16 quantized drafter (`tools/rdna/quant_mtp_experts.py`). | Port **18097**, partition **17,17,14**, SEQS=4, MAXBAT=**2112**, `GMEM=0.975`. Use up to ~4 streams. After the v0.34 rebase this recipe **does not boot** until HEAD [`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225) (27 Nov). [PP3 0.34](../troubleshooting/vllm-flash-next.md#flash-next-pp3-mtp-034). |
| `flashnext-w8a8-mtp2` | Flash-Next AWQ-W4A16, **MTP=2**, opt-in HIP **W8A8** dense/HC prefill. Merged [`#228`](https://github.com/opengfx1030/vllm-rdna/pull/228) (27 Nov) after [`#221`](https://github.com/opengfx1030/vllm-rdna/pull/221). [`#237`](https://github.com/opengfx1030/vllm-rdna/pull/237) (29 Nov) adds asymmetric activation scale. [`#243`](https://github.com/opengfx1030/vllm-rdna/pull/243) (30 Nov) adds HC-up rotation + `lm_head` exempt. **Lossy. Not** Hub. | Sources `flashnext-mtp2` and sets `VLLM_RDNA_DENSE_INT8=1`, `VLLM_RDNA_DENSE_INT8_ONLY=1`, `VLLM_RDNA_DENSE_W8A8_PREFILL=1`, `VLLM_RDNA_HC_W8A8_DOWN=1`, `VLLM_RDNA_HC_W8A8_UP=1`, `VLLM_RDNA_W8A8_ASYM=1`. HEAD after `#243` also defaults `VLLM_RDNA_W8A8_ROT=full` and `VLLM_RDNA_W8A8_EXCLUDE=lm_head`. [`#236`](https://github.com/opengfx1030/vllm-rdna/pull/236) (29 Nov) HIP-dequants the `ONLY` shadows (`VLLM_RDNA_DENSE_INT8_DEQUANT_HIP` default **1**). Pull HEAD **after [`#259`](https://github.com/opengfx1030/vllm-rdna/pull/259)** (2 Dec) — `#252` collapsed dense-INT8 scratch and garbage-PPL’d this path until the slot/stream fix. Day-to-day stays `flashnext-mtp2`. **Needs verify**. |
| `flashnext-w8a8-mtp4` | Same W8A8 path, **MTP=4**. Merged [`#243`](https://github.com/opengfx1030/vllm-rdna/pull/243) (30 Nov). HEAD after [`#267`](https://github.com/opengfx1030/vllm-rdna/pull/267) / [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (6–7 Dec) picks up the prefill kernels + MixedStepController. **Not** Hub. | Sources `flashnext-w8a8-mtp2`. KV **4 GiB** so `MAXLEN=262144` boots with the MTP=4 drafter. HEAD defaults `MTP_DYNAMIC_MODE=adaptive`, `DECODE_STALL_MS=285`, `DECODE_SHARE=0.20`, `CG_PREFILL_SIZES` includes **1056**. `DECODE_STALL_MS=0` opts out. Optional `VLLM_RDNA_W8A8_SHIFT=/path/to/calib`. Pull **after `#269`**. |
| `flashnext-tp4-w8a8-rust` | Same W8A8 TP=4 path + Rust HTTP frontend + INT8 KV. Merged [`#239`](https://github.com/opengfx1030/vllm-rdna/pull/239) (29 Nov). **Not** Hub. | Sources `flashnext-w8a8-mtp2`. Port **18097**, `RUST_FRONTEND=1`, `language-model-only`, `--kv-cache-dtype int8_fp16_block`, `MAXBAT=4096`. |
| `flashnext-tp2-w8a8-offload-rust` | **2×** Flash-Next AWQ + monokernel expert cache + W8A8 + Rust. Merged [`#244`](https://github.com/opengfx1030/vllm-rdna/pull/244) (29 Nov). [`#247`](https://github.com/opengfx1030/vllm-rdna/pull/247) (30 Nov) W4A8 `sdot4` + H2D ping-pong. **Not** Hub. | Port **18766**, `TP=2`, `EXPERT_SLOTS=80`, `MAXBAT=4096`, `RUST_FRONTEND=1`. Keep **4096** (`8192` nearly doubled concurrent ITL p99). Sibling of `serve_offload.sh`, not a replacement for Hub. |
| `flashnext-tp4pp2-mtp2` | Flash-Next AWQ-W4A16, **TP=4 / PP=2**, MTP=2. HEAD recipe (not Hub). Dual-switch 8× layout: TP/EP stay inside one switch. | Port **18099**, `PP_PARTITION=24,24`, KV **13 GiB**, MAXBAT=2048. The file ships a **host-specific** `PCI_BUSES` list — **replace it**; do not copy another host’s BDFs. Community 15 Nov 8× snapshot used partition **26,22** at **150 W / 1900 MHz** — **Community**, not this file. |
| `flashnext-tp8-mtp2` | Flash-Next AWQ-W4A16, **TP=8**, MTP=2. HEAD recipe (not Hub). | Same family as `flashnext-mtp2` scaled to 8 ranks. Same `PCI_BUSES` hygiene as TP4×PP2. 8× still **Needs verify** as a day-to-day path — [recipes](recipes.md). |
| `inkling2-mini-tp1` | [`thinkingmachines/Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini). Merged [`#195`](https://github.com/opengfx1030/vllm-rdna/pull/195) (22 Nov). **1× 32 GB.** Native NVFP4/MXFP8 HIP. **Not** Hub. | Port **18221**, CLI, `MAXLEN=194000` after [`#209`](https://github.com/opengfx1030/vllm-rdna/pull/209), SEQS=16, `FULL_AND_PIECEWISE`, TunableOp **off**. One image/prompt. [Inkling](inkling.md). |
| `inkling2-mini-tp1-dspark` | DSpark draft. [`#196`](https://github.com/opengfx1030/vllm-rdna/pull/196) / [`#208`](https://github.com/opengfx1030/vllm-rdna/pull/208) (23–24 Nov). | `MAXLEN=135000` (`ADAPTIVE=1` → `125000`). Pass `DRAFT_VOCAB=` for the 32k-id file from `tools/rdna/inkling2/draft_vocab.py`. |
| `inkling2-mini-tp1-offload` | TP=1 expert spill. [`#211`](https://github.com/opengfx1030/vllm-rdna/pull/211) (25 Nov). **1× 16 or 32 GB.** | `MAXLEN=65536`, `EXPERT_SLOTS=48`. Simulated 16 GiB peak **12.94 GiB**. [`#214`](https://github.com/opengfx1030/vllm-rdna/pull/214): `EXPERT_CACHE_COPY=native` and `EXPERT_CACHE_PREFETCH=1` are **defaults**. **TP>1 refused.** |
| `inkling2-mini-tp2` / `inkling2-mini-tp4` | Same model, **2× / 4×**. [`#208`](https://github.com/opengfx1030/vllm-rdna/pull/208) folded the old `tp2-dspark` / `tp4-dspark` files here. | DSpark **on by default**. [`#213`](https://github.com/opengfx1030/vllm-rdna/pull/213): TP=2 `MAXLEN=760000` (K=2); `ADAPTIVE=1` → `720000`; 1M at TP=4. `DSPARK=0` for plain decode (TP=2 `MAXBAT=320`). |
| `inkling2-hi2-tp1` | [`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw). Merged [`#240`](https://github.com/opengfx1030/vllm-rdna/pull/240) (29 Nov). **1× 32 GB.** HI2 v4.1 MoE. **Not** Hub. | Port **18226**, `MAXLEN=262144`, SEQS=16. Default `VLLM_RDNA2_HI2_ACT_MODE=a8` (`a16` = FP16 `v_dot2`). [Inkling HI2](inkling.md#hi2-35bpw). |
| `inkling2-hi2-tp1-dspark` | DSpark on the HI2 pack. `#240`. | `MAXLEN=194000` (`ADAPTIVE=1` → `180000`). |
| `inkling2-hi2-tp1-rust` / `inkling2-hi2-tp2-rust` | Rust HTTP frontend. [`#242`](https://github.com/opengfx1030/vllm-rdna/pull/242) (29 Nov). **Not** Hub. | `RUST_FRONTEND=1`. **`language-model-only`** (no vision). |
| `inkling2-hi2-tp2` | Same HI2 pack, **2×**. `#240`. | Port **18227**, DSpark on, `MAXLEN=760000` (`ADAPTIVE=1` → `720000`; `DSPARK=0` → 1M). |
| `inkling2-hi2-tp8-rust` | Same HI2 pack, **8×**. [`#248`](https://github.com/opengfx1030/vllm-rdna/pull/248) / [`#249`](https://github.com/opengfx1030/vllm-rdna/pull/249) (30 Nov). **Not** Hub. | `RUST_FRONTEND=1`, **`language-model-only`**, `MAXLEN=1048576`, `MAXBAT=4096`, `VLLM_RDNA_AR_HIER=auto`. Replace host-specific `PCI_BUSES`. [Inkling HI2](inkling.md#hi2-35bpw). |
| `hy4-flash-hi2-tp4-rust` | [`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw). Merged [`#252`](https://github.com/opengfx1030/vllm-rdna/pull/252) / [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) (2 Dec); prefill [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258) (3 Dec). **4× V620 / TP=4.** **Not** Hub. | Port **18297**, `MAXLEN=262144`, `MAXBAT=4096`, DFly `N=5`, `RUST_FRONTEND=1`, **`language-model-only`**. Recipe `HOST=127.0.0.1`. Pull HEAD **after `#258`**. [Hy4-flash](hy4-flash.md). |
| `qwen4-35b-mtp2` / `qwen4-35b-mtp0` | [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) stock BF16 as FP16. Merged [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec). **4× V620 / TP=4.** **Not** Hub. | Port **18120**, `MAXLEN=65536`, `PLE=bf16`, `FULL_AND_PIECEWISE`, **`vision-cap`** after `#266` (BF16 vision **not** GPU-qualified). `VLLM_RDNA_HIP_PREFILL_GEMM=1`. Pass `EXTRA_ARGS='--tokenizer /path/to/Qwen4-35B-A3B/tokenizer-compat'`. Recipe `HOST=127.0.0.1`. Pull HEAD **after `#268`**. [Qwen4](qwen4.md). |
| `qwen4-35b-hi2-tp1` / `qwen4-35b-hi2-tp2` | HI2 v5 [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw) or HI2 v6 [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw). Merged [`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) / [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) (5 Dec); codebook [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec); v6 [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec). **1× / 2×.** Auto-dispatch on `format_version`. **Not** Hub. | Sources `qwen4-35b-mtp2`. Port **18120**, MTP=2, **`vision-cap`**, `BLOCK_SIZE=2048`, `MAXBAT=4096`. `-tp1`: `RDNA_AR=0`. `-tp2`: `EP=2`, `RDNA_AR=1`. Auto `--tokenizer $MODEL/tokenizer-compat` unless you set `EXTRA_ARGS`. Optional `PLE=engram-disk` / `PLE=hi2-disk`. Pull HEAD **after `#270`** for v6 (after `#268` for v5 only). [Qwen4 HI2](qwen4.md#hi2-v5) / [v6](qwen4.md#hi2-v6). |
| `27b-awq` | Qwen3.8-27B AWQ INT4, compressed-tensors **W4A16**. HEAD after [`#140`](https://github.com/opengfx1030/vllm-rdna/pull/140) (26 Oct): recipe defaults **`W4A8=1`** (`VLLM_RDNA2_W4A8_SDOT4` — int8-activation prefill for M≥33; decode stays W4A16). [`#217`](https://github.com/opengfx1030/vllm-rdna/pull/217) (25 Nov): also sets unfused FA prefill, fused add-norm, in-place GDN, LM-head GEMV, and `RDNA_AR=1` with `VLLM_RDNA_AR_MAX_KB=256` and `VLLM_RDNA_AR_ONESHOT_KB=256`. Merged [`#222`](https://github.com/opengfx1030/vllm-rdna/pull/222) (27 Nov) does **not** change those 256 KiB caps. Hub bake may still default the older switch set off — check `PRINT=1`. | Port **18210**, MTP=0, KV **8000000000**, no `MAXLEN` (the checkpoint’s own context). `language-model-only`. Prefill `MAXBAT` derived from KV/SSM dtype on HEAD. Set `W4A8=0` to force W4A16 prefill. |
| `27b-awq-tp2-w4a16` / `-w4a8` / `-w8a8` | Qwen3.8-27B AWQ **TP=2**. Merged [`#231`](https://github.com/opengfx1030/vllm-rdna/pull/231) (28 Nov). **Not** Hub. | Port **18210**, `MAXLEN=262144` (`-w8a8` uses **131072** with FP16 KV). `-w8a8` sets `VLLM_RDNA2_AWQ_W8A8=prefill`. |
| `27b-awq-tp2-rust` | Same W8A8 TP=2 path + MTP=2 + INT4 KV + Rust HTTP frontend. `#231`. **Not** Hub. | Sources `-w8a8`. `RUST_FRONTEND=1`, `--kv-cache-dtype int4_fp16_block`, `BLOCK_SIZE=2048`, `MAXLEN=262144`. |
| `27b-awq-tp1-rust` | **1×** 32 GB AWQ + Rust frontend. `#231`. **Not** Hub. | Sources `-w4a8`. `TP=1`, `RDNA_AR=0`, MTP=2, INT4 KV. Prefill stays selective W4A8 (`VLLM_RDNA2_AWQ_W8A8=0`). |
| `27b-hi2-tp2` | Qwen3.8-27B **HI2** 3.0 bpw (`rdna_hint_flex`). Merged [`#171`](https://github.com/opengfx1030/vllm-rdna/pull/171) (15 Nov). **2× V620 / TP=2.** **Not** Hub. `#benchmarks` (20 Nov): second 2× host booted it (ROCm **7.2.4**, **MAXBAT=256**) — decode ~matched `#171`, prefill slower. Prefer 7.2.0 / 7.14.0. | Port **18211**, MTP=0, `MAXLEN=262144`, KV **16 GiB**, `language-model-only`. Switches **off in code**, **on in this recipe**. Pull HEAD after `#172`. Guide: [`hi2-27b-tp2-serving.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/rdna2/hi2-27b-tp2-serving.md). [Community table](recipes.md#community-2x-hi2-tp2). |
| `27b-hi2-tp1-rust` | **1×** HI2 + Rust frontend. `#231`. **Not** Hub. | Sources `27b-hi2-tp2`. `TP=1`, `RDNA_AR=0`, MTP=2, INT4 KV, dense INT8 `lm_head`. |
| `27b-hi2-tp2-mtp2` | Same HI2 pack, **MTP=2**. Same PR. | Same as `27b-hi2-tp2` except `MTP=2`. PR: MTP helps **c=1**; **no throughput gain at c=8** and a long ITL tail. |
| `27b-exl3` | Qwen3.8-27B EXL3 **3.00bpw mul1**. **Eager** bring-up (`EAGER=1`): no torch.compile / CUDA graphs until you turn that off. | Port **18105**, `MAXLEN=20480`, KV **6000000000**. `HIP_VISIBLE_DEVICES=4,5,6,7` (second PLX on an 8-GPU chassis). On a 4-card host set `HIP_VISIBLE_DEVICES=0,1,2,3`. |
| `dsv4-flash` | DeepSeek-V4-Flash (K128): fp8 dense + MXFP4 experts. **Needs verify.** HEAD [`#232`](https://github.com/opengfx1030/vllm-rdna/pull/232) / [`#234`](https://github.com/opengfx1030/vllm-rdna/pull/234) (30 Nov) fix EP routing and missing `sqrtsoftplus` expert counts — still not a day-to-day recipe. | Port **18300**, TP=4, `MAXLEN=32768`, KV **6000000000**, `ATTN=none`, `--kv-cache-dtype fp8`. This recipe **does** set `VLLM_USE_BREAKABLE_CUDAGRAPH=1` (piecewise needs it on that model). |
| `full` | The old `serve_gfx1030_full.sh` config (FA-RDNA2 + W4A16 + HIP KV + HIP GDN, breakable `FULL_AND_PIECEWISE`). | TP=**2**, devices `0,1`, `MAXLEN=200000` (floor **32768**), KV **7000000000**. `HOST` is empty so vLLM binds its default address. |

### PLE / n-gram on current recipes

`#announcements` (11 Oct 2026): three PLE modes are **tested** on 4× V620 (speed at
parity under coding-agent load at 1k / 16k / 32k). The launcher knob is `PLE=`:

| `PLE=` | What it does | Host RAM (launcher comments) |
|---|---|---|
| `bf16` (default if no quant dir) | Upstream pinned BF16 n-gram table | ~**95 GB** class |
| `int4` | INT4 table from `PLE_QUANT_DIR` in pinned RAM | ~**30 GB** table; `#vllm-rdna` (Oct 11) corrected an inflated **~90 GB** host-RAM figure — INT4 sidecar working set is closer to **~35 GB** |
| `int4-disk` | Same INT4 table **mmap**’d from disk via the CPU sidecar (`VLLM_PLE_CPU_OFFLOAD=1`) | page cache only |
| `exl3` | EXL3 n-gram trellis (`ngram_embedding.safetensors` outside the model index). `flashnext-exl3` only (`#117`) | ~**32.6 GB** at ng5, page cache (CPU sidecar mmap) |

`PLE_QUANT_DIR` (or `VLLM_PLE_QUANT_DIR`) must point at a `ples_int4` directory
that contains `META.json`, from
[`primitive-ai/Qwen3.8-Flash-Next-PLE-quant`](https://huggingface.co/primitive-ai/Qwen3.8-Flash-Next-PLE-quant).
Docker: `-v /path/to/ples_int4:/ples_int4 -e VLLM_PLE_QUANT_DIR=/ples_int4` and,
for disk mode, `-e VLLM_PLE_CPU_OFFLOAD=1`. First-time path: [Onboard](onboarding.md).
See [Flash-Next serve lines](flash-next-serve.md).

`#vllm-rdna` / `#general` (5 Nov): on an **8× V620** host with **~128 GB** DRAM
(community: Tyan **S8030**), `PLE=int4` **in RAM** blocked **TP=8** and
**TP=4,PP=2** Flash-Next. `PLE=int4-disk` was the workaround. INT4-in-RAM is
still fine on 4× hosts with tens of GB free; 8-card world size plus the n-gram
table is what ran out. **Needs verify** on a second 8-card host.

### Do not paste these onto Flash-Next

`#vllm-rdna` (Oct 10): agent / Unsloth / old overlay pastes still break serves.

| Knob | Flash-Next (`flashnext*`) | Why |
|---|---|---|
| `VLLM_USE_BREAKABLE_CUDAGRAPH=1` | **Remove** | Turns compile off / wrong path on current recipes. Only `dsv4-flash` sets it on purpose. |
| `VLLM_RDNA_FUSED_HC=0` | **Do not set** | Fused hyper-connection is a small win now; leave the default on. |
| Gemini / old Hub Docker as Flash-Next | **No** | Use **`v0.31.0-extras`** (11 Oct bake) or [host venv](host-venv.md) + this launcher. Do not treat `v0.27.1-extras*` / leapdragon GHCR as current Flash-Next. |

Recipes that omit `HIP_VISIBLE_DEVICES` use the harness default **`0,1,2,3`**
(override with `GPUIDS` or `HIP_VISIBLE_DEVICES`).

## Dry-run

`PRINT=1` (aliases: `DRY_RUN=1`, `--dry-run`, `-n`) prints the recipe path, the
TunableOp profile it would select, the `export` block, and the exact command,
then exits. It does not launch vLLM. Print mode still requires `MODEL` and
`VENV`, and it skips the check that `$VENV/bin/python` exists.

```sh
MODEL=/path/to/checkpoint VENV=/path/to/venv \
  PRINT=1 bash tools/rdna/serve_rdna.sh RECIPE=27b-exl3
```

## Examples

Flash-Next speculative decode (MTP=2). Long context is where this recipe’s own
note says MTP=2 wins:

```sh
MODEL=/path/to/flash-next VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=flashnext-mtp2 \
  PLE=int4 PLE_QUANT_DIR=/path/to/ples_int4
```

No PCIe P2P on the host (`#vllm-rdna` Oct 11): add `P2P=0` (sets `VLLM_RDNA_AR=0`
and `NCCL_P2P_DISABLE=1`; RCCL uses host shared memory). Also try
`VLLM_RDNA_AR=0` by itself when output is garbage on a no-P2P box.

```sh
MODEL=/path/to/flash-next VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=flashnext-mtp2 \
  PLE=int4 PLE_QUANT_DIR=/path/to/ples_int4 P2P=0
```

27B AWQ at MTP=2, with port and KV overrides:

```sh
MODEL=/path/to/qwen3.8-27b-awq VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=27b-awq MTP=2 KV=8000000000 PORT=18210
```

EXL3 stays eager unless you clear that flag. `CG_MODE=FULL_AND_PIECEWISE` is
already the recipe default; it applies once `EAGER=0`:

```sh
MODEL=/path/to/qwen3.8-27b-exl3 VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=27b-exl3 EAGER=0 CG_MODE=FULL_AND_PIECEWISE \
  HIP_VISIBLE_DEVICES=0,1,2,3
```

Disable TunableOp lookups for an A/B:

```sh
MODEL=/path/to/flash-next VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=flashnext-mtp2 TUNABLEOP=0
```

## Option map

| Knob | Role |
|---|---|
| `TP` | `--tensor-parallel-size` (harness default 4). |
| `PORT` / `HOST` | Bind address. Harness defaults **18094** and **127.0.0.1**. An empty `HOST` (the `full` recipe) omits `--host`. |
| `MTP` | `0` skips spec decode. `1+` adds MTP with `num_speculative_tokens` and local-argmax reduction. Capture sizes become `(MTP+1) × {1,2,4,8}` unless `CG_SIZES` is set. |
| `ATTN` | `fa` → `--attention-backend RDNA_ATTN`. `triton` → `TRITON_ATTN`. `none` omits the flag (the recipe may still set `VLLM_USE_RDNA2_FA`). |
| `MAXLEN` | `--max-model-len`. `full` also enforces `MIN_MAXLEN` (default floor 32768). |
| `BLOCK_SIZE` | `--block-size`. |
| `SEQS` | `--max-num-seqs` (default 8). |
| `MAXBAT` | `--max-num-batched-tokens` (default 2048). |
| `LPTH` | `--long-prefill-token-threshold` (static). Hub **`v0.31.0-extras`**: [`#36`](https://github.com/opengfx1030/vllm-rdna/pull/36) can self-tune this when `VLLM_RDNA_DYNAMIC_PREFILL=1`. **HEAD after `#269`:** that env is **removed**. |
| `PREFILL_INTERVAL` | `--prefill-schedule-interval` (static). Hub still has the `#36` controller. HEAD mixed-load: `DECODE_STALL_MS` on `flashnext-w8a8-mtp4`. |
| `DECODE_STALL_MS` / `DECODE_SHARE` | Merged [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (7 Dec). MixedStepController stall budget (ms) and decode time share. `flashnext-w8a8-mtp4` defaults **285** / **0.20**. Set `DECODE_STALL_MS=0` to opt out. **Not** Hub. |
| `MTP_DYNAMIC_MODE` | Same `#269`. `adaptive` (default on `flashnext-w8a8-mtp4`) or `static` (fixed `MTP_DYNAMIC_SCHEDULE`). **Not** Hub. |
| `KV` | `--kv-cache-memory-bytes`. **Required** (a recipe with no KV budget aborts). |
| `GMEM` | `--gpu-memory-utilization`. |
| `COMPILE_MODE` | Compilation `mode` inside `--compilation-config`. |
| `CG_MODE` | `cudagraph_mode` (default `FULL_AND_PIECEWISE`). |
| `CG_CAPTURE_SIZES` | `1` (default) writes `cudagraph_capture_sizes` into the compile JSON. `0` leaves capture sizes to vLLM. |
| `CG_SIZES` | Replaces the capture-size list itself (for example `[1,2,4,8]`). |
| `EAGER` | `1` passes `--enforce-eager` and skips `--compilation-config`. |
| `TUNED_CONFIG` | `1` points `VLLM_TUNED_CONFIG_FOLDER` at `<tree>/tuned-moe`. |
| `W4A8` | Maps to `VLLM_RDNA2_W4A8_SDOT4` (`27b-awq` default `0`). |
| `RUST_FRONTEND` | `1` sets `VLLM_USE_RUST_FRONTEND=1` (upstream `vllm-rs` HTTP frontend). Default **0**. Recipes `27b-*-rust` (`#231`), `flashnext-*-rust` (`#239`/`#244`), `inkling2-hi2-*-rust` (`#242`/`#248`). Org GHCR nightly after [`#245`](https://github.com/opengfx1030/vllm-rdna/pull/245) ships a release `vllm-rs`. |
| `RDNA_AR` | Maps to `VLLM_RDNA_AR`. |
| `PLE` | `bf16` / `int4` / `int4-disk`. `int4*` needs `PLE_QUANT_DIR` (a `ples_int4` dir with `META.json`). |
| `PLE_QUANT_DIR` | Path to INT4 PLE shards. Alias: `VLLM_PLE_QUANT_DIR`. |
| `P2P` | `1` (default) leaves topology alone. `0` forces `VLLM_RDNA_AR=0` and `NCCL_P2P_DISABLE=1`. |
| `HIP_VISIBLE_DEVICES` | GPU set. Alias: `GPUIDS`. |
| `TUNABLEOP` | `1` (default) loads a profile. `0` sets `PYTORCH_TUNABLEOP_ENABLED=0`. |
| `FEATURES` | Space-separated tokens (table below). |
| `EXTRA_ARGS` | Extra words appended to the vLLM command. `#vllm-rdna` (16 Oct): `EXTRA_ARGS="--monokernel"` turns on Flash-Next MonoKernel (`#94`) — same as `VLLM_ROCM_MONO_DECODE=1`. Off by default. [MonoKernel](flash-next-serve.md#flash-next-monokernel). |

Legacy names the entry point still accepts: `MODEL`←`MODEL_PATH`,
`KV`←`KVCAP`←`KV_CACHE_MEMORY`, `SEQS`←`MAX_NUM_SEQS`,
`MAXBAT`←`MAX_BATCHED_TOKENS`, `MAXLEN`←`MAX_MODEL_LEN`, `GMEM`←`GPU_MEM`.

`FEATURES` tokens the script knows:

| Token | Flag |
|---|---|
| `prefix-caching` | `--enable-prefix-caching`. Merged [`#97`](https://github.com/opengfx1030/vllm-rdna/pull/97) (14 Oct): `ENABLE_PREFIX_CACHING=0` now passes **`--no-enable-prefix-caching`**. Omitting the flag used to leave prefix cache **on** (vLLM default) — a “cache off” run still showed hits. |
| `language-model-only` | `--language-model-only` |
| `skip-mm-profiling` | `--skip-mm-profiling` |
| `mamba-align` | `--mamba-cache-mode align` |
| `reasoning` | `--reasoning-parser qwen3` |
| `auto-tool` | `--enable-auto-tool-choice --tool-call-parser qwen3_coder` |
| `expert-parallel` | `--enable-expert-parallel` |
| `trust-remote-code` | `--trust-remote-code` |
| `prompt-tokens-details` | `--enable-prompt-tokens-details` — `#vllm-rdna` (Oct 7): DeepSeek / Pi harnesses that always show **0%** cache hits usually lack this metadata flag, not a dead prefix cache. |
| `vision-cap` | `--limit-mm-per-prompt '{"image":1}'` and `--mm-processor-kwargs '{"max_pixels":1605632}'` |

An unknown token aborts. `vision-cap` is how Flash-Next recipes keep the pixel
cap that prevents the vision-encoder startup OOM — see
[Flash-Next serve lines](flash-next-serve.md).

## TunableOp

Rows are **named profiles**, one folder per rocBLAS build, registered in
[`tunableop/profiles.json`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tunableop/profiles.json).
Solver IDs are build-specific. The helper
(`tools/rdna2_028/tunableop_env.sh`) selects the folder whose
`lib_sha256[:12]` matches the loaded `librocblas.so.5`.

| Profile | rocBLAS / torch | `librocblas.so.5` sha256[:12] | Rows / rank |
|---|---|---|---|
| `rocm7.14-rocblas5.5/` | 5.5.0 / `2.12.0+rocm7.14.0` | `f30bb442e9b5` | **783** (canonical). Covers Flash-Next MTP=0/2, 27B AWQ, and EXL3 27B. |
| `rocm10-rocblas5.6/` | 5.6.0 / `2.13.0+rocm10.0.0` | `c27e2252cc7a` | **70**, thin. Those shapes are tuned; every other GEMM uses the rocBLAS heuristic. |

- Auto-select is the default. No recipe or launcher change is required when the venv’s `librocblas.so.5` hash changes. A ROCm 7.14 start logs `TunableOp profile rocm7.14-rocblas5.5 auto-selected for rocBLAS build f30bb442e9b5`.
- `TUNABLEOP_PROFILE=<name>` forces a registered profile. A hash mismatch **fails the launch**. `TUNABLEOP_ALLOW_MISMATCH=1` is the experiment-only override (hard warning, then it uses the rows anyway). Solver IDs are build-specific, so a mismatched profile is never applied silently.
- Lookup is read-only (`PYTORCH_TUNABLEOP_TUNING=0`). The helper does not write rows to `/tmp` or the process CWD. If no profile matches, it uses a legacy `rocblas-<hash>/` folder when that folder exists, then `$HOME/.cache/tunableop/tunableop_results.csv`.
- `TUNABLEOP=0` turns lookups off (`PYTORCH_TUNABLEOP_ENABLED=0`) for an A/B against the heuristic.
- `PRINT=1` reports which profile it would pick, including “NOT registered” if `TUNABLEOP_PROFILE` is unknown.
- Merged [`#173`](https://github.com/opengfx1030/vllm-rdna/pull/173) (16 Nov): per-rank CSVs of
  `rocm7.14-rocblas5.5` (and the HI2 TP2 profile) now **agree per key**. Pre-fix, 531 of 3,330
  keys named different rocBLAS solutions on different ranks, so a 1023-row router GEMM could
  pick different top-k experts. Data-only; `rocm10-rocblas5.6` already agreed. —
  [rank agreement](../troubleshooting/vllm.md#tunableop-rank-agreement).

### ROCm 10 and rocBLAS 5.6

A venv whose torch loads rocBLAS **5.6** (`librocblas.so.5` sha256[:12] `c27e2252cc7a`) selects `rocm10-rocblas5.6` by that hash. Same recipe, same script:

```sh
MODEL=/path/to/checkpoint VENV=/path/to/rocm10-venv \
  bash tools/rdna/serve_rdna.sh RECIPE=27b-awq

MODEL=/path/to/checkpoint VENV=/path/to/rocm10-venv \
  PRINT=1 bash tools/rdna/serve_rdna.sh RECIPE=27b-awq
```

Print mode (library present in that venv) reports:

```text
# tunableop: rocm10-rocblas5.6 (auto-selected for librocblas.so.5 c27e2252cc7a)
```

A real launch logs `TunableOp profile rocm10-rocblas5.6 auto-selected for rocBLAS build c27e2252cc7a.`

**Thin** means the shipped CSV covers **70 shapes per rank**. Those GEMMs use the recorded solver. Every other shape falls back to the rocBLAS heuristic: safe, and untuned. The validated serving numbers on this wiki were captured on **gfx1030 + ROCm 7.14** (`rocm7.14-rocblas5.5`, 783 rows). Recipe knobs (`TP`, `KV`, `MTP`, graphs) do not depend on the ROCm version. Treat the first ROCm 10 boot as bring-up: run `PRINT=1` and confirm the profile line before leaving it up.

`#vllm-rdna` (Oct 1): hosts **not** on rocBLAS **5.5 + ROCm 7.14** do not get the canonical
783-row benefit from the serve script — they need a matching profile (the thin ROCm 10 set,
a local `$HOME/.cache/tunableop/` table, or a contributed CSV). The shipped 7.14 rows are the
**4-card** serving set; **8×** shapes were **not** in that table yet — generate local rows on
that host rather than expecting a silent speedup.

To fill the gap on that machine, tune there and register the result. The in-tree pipeline keeps scratch under `<tree>/cache/tunableop-rows` (never `/tmp`) and does not overwrite the repo profile:

```sh
VENV=/path/to/rocm10-venv \
  bash tools/rdna2_028/tunableop_rows_pipeline.sh tune
```

Curate with `tools/rdna2_028/curate_tunableop_rows.py`, freeze the CSVs into `tunableop/<profile-name>/`, and add that name to `profiles.json` with this library’s sha256. Then prove the lookup actually hits:

```sh
python tools/rdna2_028/verify_tunableop_lookup.py \
  --rows tunableop/<profile-name>/tunableop_results0.csv \
  --out hits.json
```

A hit means the solver TunableOp recorded equals the shipped row. Contributing that profile back is how the 70-row set grows. The older qualify flow is still documented under [Regenerate for another rocBLAS build](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extras/tunableop#regenerate-for-another-rocblas-build).

Guardrails for a ROCm 10 (or any other) library:

| Situation | What happens |
|---|---|
| Loaded sha is `c27e2252cc7a` | Auto-selects `rocm10-rocblas5.6`. |
| Loaded sha matches neither profile | Legacy `tunableop/rocblas-<sha12>/` if that folder exists, otherwise `$HOME/.cache/tunableop/tunableop_results.csv`. The 7.14 rows are not loaded. |
| `TUNABLEOP_PROFILE=rocm10-rocblas5.6` but the loaded library is a different sha | Launch **refuses to start**. |
| `TUNABLEOP_ALLOW_MISMATCH=1` | Proceeds with a hard warning. Experiments only. |
| `TUNABLEOP=0` | Lookups off. |

Mismatch symptoms and the historical ~25% prefill gap:
[TunableOp troubleshooting](../troubleshooting/vllm.md#tunableop-rocblas-mismatch).

## Foreground, aliases, stale workers

`serve_rdna.sh` **execs in the foreground**. Background it yourself and poll
readiness:

```sh
MODEL=/path/to/checkpoint VENV=/path/to/venv \
  nohup bash tools/rdna/serve_rdna.sh RECIPE=27b-awq >serve.log 2>&1 &
# port follows the recipe (27b-awq is 18210)
curl -sf http://127.0.0.1:18210/v1/models
```

Before `exec`, the harness signals processes whose environment has the same
`VLLM_CACHE_ROOT` (API server, `VLLM::Worker`, `VLLM::EngineCore`,
`PleOffloadWorker`). The default cache root is `<tree>/cache/vllm`. A second
serve that shares that root will tear the first one down.

The old filenames are thin aliases. They forward the environment and any
trailing `KEY=value`:

| Old script | Calls |
|---|---|
| `tools/rdna/serve_gfx1030_flashnext.sh` | `RECIPE=flashnext` |
| `tools/rdna/serve_gfx1030_flashnext_mtp.sh` | `RECIPE=flashnext-mtp2` |
| `tools/rdna/serve_gfx1030_27b_dense.sh` | `RECIPE=27b-awq` |
| `tools/rdna/serve_gfx1030_exl3_27b.sh` | `RECIPE=27b-exl3` |
| `tools/rdna/serve_gfx1030_full.sh` | `RECIPE=full` |

## Related

- [Host venv](host-venv.md) — build the tree this script expects
- [Recipes](recipes.md) — Hub image vs recipe container vs this checkout
- [Flash-Next serve lines](flash-next-serve.md) — graph modes and PLE
- [Environment variables](../reference/env-vars.md)
- [TunableOp mismatch](../troubleshooting/vllm.md#tunableop-rocblas-mismatch)
- [TunableOp rank agreement](../troubleshooting/vllm.md#tunableop-rank-agreement) (`#173`)
