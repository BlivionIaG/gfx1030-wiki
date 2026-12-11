# Inkling-2-Mini (vLLM HEAD)

This page answers which `inkling2-*` recipe file matches 1, 2, 4, or 8 V620s. None of these are in Hub `v0.31.0-extras`.

Shape from [`config.json`](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json) and `hf_quant_config.json`. The checkpoint ships NVFP4 experts in layers 0–19 and MXFP8 experts in layers 20–23. Attention, embeddings, and the unembed stay BF16. gfx1030 decodes the expert packs in software.

```mermaid
flowchart LR
  p["layers 0 to 5, local window 1024, global at layer 5"] --> c
  subgraph c["loop core, layers 6 to 18, 3 passes"]
    l["local SWA plus global layers 11 and 17. 128 experts, top 8"]
  end
  c --> t["layers after the core, global at layer 23"]
  t --> o["unembed"]
```

> **HEAD-only.** Native gfx1030 serving landed on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`
> ([`#195`](https://github.com/opengfx1030/vllm-rdna/pull/195) 22 Nov 2026,
> [`#196`](https://github.com/opengfx1030/vllm-rdna/pull/196) 23 Nov).
> **Not** in Hub **`v0.31.0-extras`**. See
> [Verification status](../reference/verification.md#inklingmd).

[`thinkingmachines/Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
is a looping MoE (24 layers, 128 experts, NVFP4 + MXFP8 experts, vision tower).
gfx1030 has no FP4 or FP8 instructions. [`moe_lowp_dot2_rdna2.cu`](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/csrc/rocm/moe_lowp_dot2_rdna2.cu) dequantizes those packs to fp16 inside the GEMM and dots with `v_dot2_f32_f16` ([`mxfp4_dot2_common.cuh`](https://github.com/opengfx1030/vllm-rdna/blob/32d4cd8589dc655794d33ea8959e54f16069f123/csrc/rocm/mxfp4_dot2_common.cuh)). Dense attention / `lm_head` are converted **bf16 → fp16 at load**. Serving compute is HIP
(no rocBLAS, no Triton on the recipe path).

Public `rdna_extras` README (25 Nov) names upstream **vLLM v0.34.0**. That
retraces the 21–24 Nov Discord “0.34” talk that the wiki had parked as
unconfirmed while the README still said 0.33. **Hub bake is still 0.31.**
GHCR **`:v0.34.0`** is an older snapshot (19 Nov, **no Inkling**) — pull
`:nightly` / `:nightly-0.34.0-rocm7.14.0` or clone HEAD.
[Running](running.md#ghcr-nightly).

`#vllm-rdna` (24 Nov): the host that reported an **~18 h** crash was still on
**0.33**, serving a **Qwen3.8-27B** tune — **Needs verify**, not an Inkling
retraction. [Troubleshooting](../troubleshooting/vllm.md#033-long-run-crash).

Prefer the in-tree vLLM recipes on **HEAD** (clone + [host venv](host-venv.md),
or org GHCR [nightly](running.md#ghcr-nightly) after `#232`). `#general`
(21–22 Nov) also had a **llama.cpp GGUF** path — [community llama.cpp](#llamacpp-gguf).
`#vllm-rdna` / `#hi2` (29 Nov): a **HI2 3.5 bpw** pack is a second 1–2 card
HEAD path — [HI2](#hi2-35bpw).

## Recipes

Files: [`tools/rdna/recipes/inkling2-mini-*.env`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extras/tools/rdna/recipes).
Guides: [`inkling2-serving.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/rdna2/inkling2-serving.md),
[`inkling2-dspark.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/rdna2/inkling2-dspark.md).

[`#208`](https://github.com/opengfx1030/vllm-rdna/pull/208) (24 Nov) folded the
old `*-dspark-adaptive` / `tp2-dspark` / `tp4-dspark` files into four recipes.
[`#211`](https://github.com/opengfx1030/vllm-rdna/pull/211) (25 Nov) added a
fifth (`inkling2-mini-tp1-offload`) for 16 GiB cards.

```sh
MODEL=/path/to/inkling2-mini VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=inkling2-mini-tp1
```

| Recipe | Cards | Notes |
|---|---|---|
| `inkling2-mini-tp1` | **1× 32 GB** | Plain decode. `MAXLEN=194000` after [`#209`](https://github.com/opengfx1030/vllm-rdna/pull/209) (was 180k). `SEQS=16`, `FULL_AND_PIECEWISE`, prefix cache, one image/prompt. |
| `inkling2-mini-tp1-dspark` | **1× 32 GB** | DSpark on. `MAXLEN=135000` (`ADAPTIVE=1` → `125000`). Pass `DRAFT_VOCAB=` for the 32k-id file from `tools/rdna/inkling2/draft_vocab.py`. |
| `inkling2-mini-tp1-offload` | **1× 16 or 32 GB** | [`#211`](https://github.com/opengfx1030/vllm-rdna/pull/211). TP=1 expert spill (`EXPERT_SLOTS=48`). `MAXLEN=65536`. Simulated 16 GiB peak **12.94 GiB**. [`#214`](https://github.com/opengfx1030/vllm-rdna/pull/214) (25 Nov): `EXPERT_CACHE_COPY=native` and `EXPERT_CACHE_PREFETCH=1` are **defaults**. **TP>1 refused.** |
| `inkling2-mini-tp2` | **2×** | DSpark **on by default**. [`#213`](https://github.com/opengfx1030/vllm-rdna/pull/213) (25 Nov): `MAXLEN=760000` (K=2; was 720k). `ADAPTIVE=1` → `720000`. `DSPARK=0` for the 1M cap (`MAXBAT=320`). |
| `inkling2-mini-tp4` | **4×** | DSpark **on by default**; full **1,048,576** still fits. `DSPARK=0` for plain decode. |

Pick the GPU with `HIP_VISIBLE_DEVICES=<index>` — do not copy another host’s
device list out of the recipe comments. TunableOp is **off** on these recipes
(no rocBLAS GEMM on the serving path).

Default speed switches (leave on unless A/B’ing):
`VLLM_INKLING2_PREFILL_BM=1`, `VLLM_INKLING2_FUSE_GLUE=1`,
`VLLM_INKLING2_DECODE_FUSED=1`, `VLLM_INKLING2_FUSE_ATTN_CHAIN=1`,
`VLLM_INKLING2_PREFILL_ATTN_TILE` on (`0` is the shipped tile).
`VLLM_INKLING2_PREFILL_INT8=1` is experimental and **changes quality**.

### LoopCD (opt-in) {#loopcd}

[`#210`](https://github.com/opengfx1030/vllm-rdna/pull/210) (25 Nov): opt-in
LoopCD (`arXiv:2610.02185`) for Inkling-2-Mini. Default **`LOOPCD_ALPHA=0`**
(off; bit-identical). `#general` (24 Nov) discussed the paper the same day the
PR landed. Not a day-to-day recipe — A/B with
[`eval_loopcd.py`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/inkling2/eval_loopcd.py)
and the explore write-up
[`docs/explore/loopcd-2610.02185/README.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/explore/loopcd-2610.02185/README.md).

Launcher knobs: `LOOPCD_ALPHA`, `LOOPCD_MODE=hidden|logits`, `LOOPCD_ADAPTIVE`,
`LOOPCD_BETA`, `LOOPCD_BLEND_BLOCKS`, `LOOPCD_WEAK_PASS` (also `VLLM_INKLING2_LOOPCD_*`).
[`#216`](https://github.com/opengfx1030/vllm-rdna/pull/216) (25 Nov):
`VLLM_INKLING2_LOOPCD_ENABLE` defaults **1** so per-request `vllm_xargs` keep
working; set **0** to strip the three graph-baked LoopCD launches (idle path
is then cheaper). Author-host: **hidden** `alpha=0.35` is near-free; **logits**
`alpha=0.25` adaptive lifted a 20-problem Math+Code set **75% → 90%** and costs
~10% decode. **Fork-source**, not wiki-tested.

## HI2 3.5 bpw (HEAD) {#hi2-35bpw}

Merged [`#240`](https://github.com/opengfx1030/vllm-rdna/pull/240) (29 Nov 17:38 UTC)
and [`#242`](https://github.com/opengfx1030/vllm-rdna/pull/242) (29 Nov 18:01 UTC).
`#vllm-rdna` / `#hi2` posted the same day. **Not** Hub.

Public pack:
[`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw)
(HI2 v4.1, mixed **INT3/INT4** QAD, ~3.51 bpw). The pack config sets `bit_widths` to `[3, 4]` and `rotation` to `1d_fwht_128` (about 51% INT3 / 49% INT4). There is no INT2 in this checkpoint. This is **not** the NVFP4/MXFP8
`inkling2-mini-*` recipes above. Those packs are software-decoded onto fdot2, not a hardware FP4/FP8 path. Different checkpoint, different kernels.

Default activation path is **A8** INT8 `sdot4`. Fall back to FP16 `v_dot2` with
`VLLM_RDNA2_HI2_ACT_MODE=a16`.

```sh
MODEL=/path/to/Inkling-2-Mini-HI2-3.5bpw VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=inkling2-hi2-tp1
```

| Recipe | Cards | Notes |
|---|---|---|
| `inkling2-hi2-tp1` | **1× 32 GB** | Plain decode. Port **18226**, `MAXLEN=262144`, SEQS=16, one image/prompt. |
| `inkling2-hi2-tp1-dspark` | **1× 32 GB** | DSpark on. `MAXLEN=194000` (`ADAPTIVE=1` → `180000`). |
| `inkling2-hi2-tp1-rust` | **1× 32 GB** | Sources `-tp1-dspark` with `ADAPTIVE=1` default. `RUST_FRONTEND=1`. **`language-model-only`** — no vision (`vllm-rs` hit empty `mm_embeddings` on this model). |
| `inkling2-hi2-tp2` | **2×** | DSpark on. Port **18227**, `MAXLEN=760000` (`ADAPTIVE=1` → `720000`; `DSPARK=0` → 1M). One-shot HIP AR. |
| `inkling2-hi2-tp2-rust` | **2×** | Same layout + Rust frontend. **`language-model-only`**. |
| `inkling2-hi2-tp8-rust` | **8×** | [`#248`](https://github.com/opengfx1030/vllm-rdna/pull/248) (30 Nov). TP=8 HI2 unlock + DSpark `ADAPTIVE=1`. `RUST_FRONTEND=1`, **`language-model-only`**, `MAXLEN=1048576`, `MAXBAT=4096`. [`#249`](https://github.com/opengfx1030/vllm-rdna/pull/249) defaults `VLLM_RDNA_AR_HIER=auto` (cascaded dual-switch 4+4). Replace any `PCI_BUSES` list. **Not** Hub. |

Org GHCR `nightly` after [`#245`](https://github.com/opengfx1030/vllm-rdna/pull/245)
(29 Nov) builds release `vllm-rs` into the image. `#vllm-rdna` posted a Docker
TP=2 DSpark line against `ghcr.io/opengfx1030/vllm-rdna:nightly` with
`VLLM_RDNA2_HI2_ACT_MODE=a8` and the same 256 KiB AR caps as other HEAD
all-reduce recipes — prefer `RECIPE=` over pasting a host’s device list.

`#242` author-host TP=1 Rust vs Python CLI was essentially tied at c=1
(~**89** vs ~**88** tok/s agg) — **Fork-source**, not wiki-tested. `#vllm-rdna`
(29 Nov) also compared HI2 vs stock NVFP4 on Launch80; that A/B was **read
backwards in chat** — do not treat either pack as the speed winner without
your own run. **Community / Needs verify.**

`#248` author-host **8× V620** Launch80 vs the TP=2 HI2 Rust baseline:
combined decode **110.4 → 167.3** tok/s (**+51.5%**), c=8 agg **287.6 → 412.6**,
8k PP **3161 → 4437**, 64k PP **2727 → 4293**. KV headroom **~1.77M** tokens at
`MAXLEN=1048576`. **Fork-source**, not wiki-tested. Leave `DRAFT_VOCAB` unset on
TP=8 (the PR A/B dropped DSpark accept). Do not copy PCI BDFs from the PR body.

## Author-host numbers (Fork-source)

One **V620** unless noted. **Not** wiki-tested. Prefill TP=2/4 cells below are
after [`#205`](https://github.com/opengfx1030/vllm-rdna/pull/205) (24 Nov):
NVFP4 prefill used to fall back to a less-optimized kernel at TP=2/4 — Discord
`#general` the same morning.

| Setup | Prefill | Decode |
|---|---|---|
| TP=1 plain, 1k (`#209`) | — | **~55.5** tok/s (~18 ms) |
| TP=1 DSpark K=2, 1k (`#209`) | — | **~104** tok/s |
| TP=1 DSpark adaptive + 32k vocab, 1k RAG (`#209`) | — | **~172** tok/s (~5.8 ms) |
| TP=1 DSpark adaptive, 16k chat (`#209`) | — | **~161** tok/s |
| TP=1 DSpark, 1k c=1 (`#207`) | **~2085** tok/s | **~94** tok/s/req (real-text ~70) |
| TP=1 DSpark, c=8 (`#207`) | — | **~185** tok/s agg |
| TP=2 1k after `#205` | **~2334** tok/s (was ~1698) | — |
| TP=2 16k after `#205` | **~2330** tok/s (was ~1635) | — |
| TP=2 DSpark, 1k c=1 (`#207`) | **~3044** tok/s | **~136** tok/s/req |
| TP=4 1k after `#205` | **~3884** tok/s (was ~3112) | — |
| TP=4 DSpark, 1k c=1 (`#207`) | **~3867** tok/s | **~164** tok/s/req |
| TP=1 offload `#211` (32 GB, native copy) | 1k **~512** / 16k **~645** | b=1 **~19** / b=8 **~65** tok/s |
| TP=1 plain after [`#215`](https://github.com/opengfx1030/vllm-rdna/pull/215) KV floor | — | **~55.3** tok/s (unchanged); KV **7.08 → 9.08** GiB (**152k → 195k** tokens) |

[`#215`](https://github.com/opengfx1030/vllm-rdna/pull/215) (25 Nov) drops the
RDNA KV-margin floor from the CDNA-sized **3 GiB** default to **1 GiB** (512 MiB
non-torch reserve). That is why the TP=1 boot above grew KV without a decode
change. Recipe files may still pin `VLLM_KV_CACHE_MARGIN_FLOOR_MIB` (TP=2 uses
**2048**; offload **1536**).

TP=1 conversation grown to **~144k** with prefix cache (older `#196` table):
new-token prefill falls from ~1800 to ~730 tok/s; decode from ~54 to ~36 tok/s.
Prefix cache **off** at that depth is minutes of TTFT — leave it on.

`#211` offload is slower than resident TP=1. Use it when the card is **16 GB**
or you want extra KV on 32 GB (`MAXLEN=430000` verified on the author 32 GB
host). 16 GB simulated peak **12.94 GiB**, KV **~71k**.

## vs Flash-Next

`#general` (23 Nov): on **4× V620** hosts, community still prefers
**Flash-Next** for day-to-day. Inkling-2-Mini is the **1×** looping-MoE path
(HEAD also has TP=2/4) — **not** a QFN replacement. Same thread: more mileage
from **TP2 Flash-Next INT4 MoE offload** than from switching a 4-card QFN box
to Inkling.

`#general` (24 Nov): at **W4A16**, Inkling Mini is **not** competitive with
Qwen3.8 Flash-Next and is only barely in the Qwen3.8 **27B** quality band.
People who like it are usually on **1–2 cards**. Treat as **Opinion /
Community**. Independent **BetterBench 0.6.1** weighted decode (23 Nov,
**Community**): **~56** tok/s TP=1 / **~79** tok/s TP=2 — same ballpark as
the older short-agent numbers. `#vllm-rdna` (29 Nov) posted later BetterBench
links at **~92** tok/s TP=1 / **~109** tok/s TP=2 on the 0.34 fork — still
**Community**, not wiki-tested.

`#vllm-rdna` (29 Nov): a second host retested **stock NVFP4** Inkling-2-Mini on
org GHCR `nightly` (ROCm **7.14**, image at `#231` / `506b34698`) with DSpark +
`DRAFT_VOCAB` and called it clearly faster than an earlier ~400–500 PP try.
Use `RECIPE=inkling2-mini-tp1` / `-tp1-dspark` / `-tp2` — do not copy another
host’s device nodes. Same thread: Strata Inkling around **~300** PP is still
the wrong stack for this model.

`#hi2` / `#vllm-rdna` (29 Nov): the **HI2 3.5 bpw** pack is the other 1–2 card
HEAD option — [HI2](#hi2-35bpw). It does not change the 4-card Flash-Next
default.

`#strata` (23–26 Nov): **Inkling-2-Mini on Strata** is still **hard-locked to
2 GPUs** on a 4-card host (~250 PP / ~40 TG in an early try; later Strata
tuning reported ~680 PP / ~119 TG on a **single** card — **Community / Needs
verify**, not a vLLM number). Use these vLLM HEAD recipes, not Strata, for
Inkling. Hardcoded **bf16** prompt GEMMs on that path fall back badly on
V620 — keep `STRATA_HIP_PROMPT_F16=1` (force FP16 I/O).

## llama.cpp GGUF {#llamacpp-gguf}

`#general` (21–22 Nov): community **1× V620** llama.cpp (not the vLLM recipes)
on Unsloth **Q4_K_XL** (~17–20 GB class): about **90** tok/s decode at 4k
context, **~50** at 230k; later **~2k** tok/s prefill after raising
`--batch-size` / `--ubatch-size` (one host used **16384 / 1024**; another
OOM’d above **512** ubatch). The HIP path software-decodes NVFP4 onto `v_dot2_f32_f16`. A GGUF is a requant of the weights, not an FP4 instruction. **Community / Needs verify.** No wiki command line.

`#general` (24 Nov): a later 1× V620 llama.cpp first-pass (~824 PP / ~29 TG)
is thinner than that GGUF table — skip it as a recipe.

## Next

- [Serve scripts](serve-scripts.md) — `RECIPE=` table
- [Recipes](recipes.md) — 1× card-count pick
- [Fork progress](fork-progress.md)
- [Choose a stack](../choose-a-stack.md)
