# Qwen4-35B-A3B (vLLM HEAD)

> **WIP / HEAD-only.** Native gfx1030 serving landed on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`
> ([`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) merged 5 Dec 2026;
> HI2 v5 [`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) 5 Dec 16:35 UTC;
> 1×/2× vision recipes [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266)
> 5 Dec 20:55 UTC; HI2 codebook [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268)
> 6 Dec 14:35 UTC; HI2 v6 [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270)
> 8 Dec 12:49 UTC). **Not** in Hub **`v0.31.0-extras`**. See
> [Verification status](../reference/verification.md#qwen4md).

Official [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B)
(**Apache-2.0**) is a **35B / 3B-active** MoE (`qwen4_moe`, Qwen4Exp architecture).
HEAD has three families:

| Family | Cards | Recipe | Weights |
|---|---|---|---|
| Stock BF16 served as FP16 | **4×** V620 (`TP=4` / `EP=4`) | `qwen4-35b-mtp2` / `qwen4-35b-mtp0` | [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| HI2 v5.0 ~4 bpw | **1×** or **2×** | `qwen4-35b-hi2-tp1` / `qwen4-35b-hi2-tp2` | [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw) |
| HI2 v6.0 ~4 bpw (`u24_trellis`) | **1×** or **2×** | same `qwen4-35b-hi2-tp*` (auto-dispatch) | [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw) |

`#general` / `#vllm-rdna` (4–6 Dec): this is an option for hosts that were on
3.5 **35B / 27B**, **not** a Flash-Next replacement. Day-to-day Flash-Next stays
`RECIPE=flashnext-mtp2`.

Pull HEAD **after `#270`** (merge `c534871d`) for HI2 v6, or **after `#268`**
(merge `b31f9a6e`) for HI2 v5 only. Org GHCR `nightly` from that merge. Flash-Next
prefill / mixed-step [`#267`](https://github.com/opengfx1030/vllm-rdna/pull/267) /
[`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) are **not** Qwen4
recipes — they change `flashnext-w8a8-mtp*` on the same HEAD.

Stock llama.cpp on 1× V620 remains a community first-day path for the **BF16**
checkpoint — [choose a stack](../choose-a-stack.md#what-fits-well-on-v620). HEAD
vLLM 1× is the **HI2** pack, not stock BF16.

## Stock BF16 (4×)

Files:
[`qwen4-35b-mtp2.env`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/recipes/qwen4-35b-mtp2.env)
and
[`qwen4-35b-mtp0.env`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/recipes/qwen4-35b-mtp0.env).
Clone + [host venv](host-venv.md), then:

```sh
MODEL=/path/to/Qwen4-35B-A3B VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=qwen4-35b-mtp2 \
  EXTRA_ARGS='--tokenizer /path/to/Qwen4-35B-A3B/tokenizer-compat'
```

Use `RECIPE=qwen4-35b-mtp0` for MTP=0. The Hugging Face tree ships
`tokenizer-compat/` because the root tokenizer is tiktoken remote code; the
native Qwen4 renderer is **not** ported. Pass that directory as `--tokenizer`.

| Knob | In-tree default | Notes |
|---|---|---|
| Cards | **4×** V620, `TP=4` / `EP=4` | Not a 1- or 2-card stock-BF16 recipe |
| Port | **18120** | Recipe `HOST=127.0.0.1` — pass `HOST=0.0.0.0` to bind all interfaces |
| `MAXLEN` | **65536** | Receipts stop at 32k cells. `FULL_AND_PIECEWISE` |
| Spec | **MTP=2** or **MTP=0** | Checkpoint MTP layer (`mtp_num_hidden_layers=1`) |
| Frontend | API server | `FEATURES` includes **`vision-cap`** after `#266`. Recipe comments: BF16 vision is **not** GPU-qualified. HI2 1×/2× **is** — [HI2](#hi2-v5) |
| PLE | **`bf16`** | Recipe comments: ~**41 GB** 16×10M n-gram table in **host RAM** (not VRAM). Backbone ~**18 GB** FP16 per card at TP=4 |
| HIP prefill GEMM | **on** (`VLLM_RDNA_HIP_PREFILL_GEMM=1`) | Code default is **0**. These recipes turn it on |
| MonoKernel | **off** | K2 kernel is Flash-Next H=2560 / E=512 |
| Hub | **No** | Clone HEAD / GHCR `nightly` after `#268` |

Do **not** copy another host’s `HIP_VISIBLE_DEVICES` list. The launcher default
on a 4-card box is `0,1,2,3`. `PRINT=1` dumps the exact argv.

`#264` author-host 4× V620 (`serve_validate.sh`, Fork-source, not wiki-tested):

| Recipe | 1k c=1 | 1k c=8 | 16k c=1 | 16k c=8 |
|---|---:|---:|---:|---:|
| `qwen4-35b-mtp2` | 127.0 | 380.0 | 95.1 | 186.0 |
| `qwen4-35b-mtp0` | 78.0 | 299.9 | 60.5 | 164.4 |

MTP=2 acceptance **79.3%**, PPL **6.77**, concurrency probe **PASS**. Treat those
as **Fork-source**. Discord tok/s stays **Needs verify**.

`#264` also landed five gfx1030 correctness / GEMV-stagger changes that apply
to **existing** recipes (skip `-1` MoE ids under EP, QSA compress request stride,
HIP conv1d null-block skip, fused QK-RMSNorm/RoPE/gate Triton split, empty
MonoKernel QSA position cache). `VLLM_RDNA_HIP_PREFILL_GEMM` stays **off** unless
the recipe turns it on.

## HI2 v5 4 bpw (1× / 2×) {#hi2-v5}

[`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) is the HI2 v5.0
runtime (`--quantization hi2`, `format_version="5.0"`, `gauss_lm_i8` codebooks).
[`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) adds the 1× / 2×
recipe files plus native gfx1030 HIP ViT (`VLLM_RDNA_VIT_HIP=1`,
`Qwen4MoeProcessor`).
[`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec) aligns the
default `_GAUSS_LM_I8` codebook with the HI2 v5 spec — **no new flags**.
Layers that omit per-tensor `cb*_i8` tables no longer over-scale
(+2.3% to +5.6% on the old 4-bit fallback). Author-host 2×
`qwen4-35b-hi2-tp2` WikiText-2 PPL **6.70 → 6.53** (−2.51%); ITL / TTFT stay
flat. `#vllm-rdna` / `#general` (6 Dec): same speed, better results.
**Fork-source.** Pull HEAD **after `#268`**.

Public pack:
[`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw)
(~**39.93 GiB**, measured **4.26 bpw**, ~**97%** INT4 / ~**3%** plain INT8,
QAD on the published card). Quantizer [`BlivionIaG/hi2`](https://github.com/BlivionIaG/hi2).
`#vllm-rdna` (5–6 Dec).

Files:
[`qwen4-35b-hi2-tp1.env`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/recipes/qwen4-35b-hi2-tp1.env)
and
[`qwen4-35b-hi2-tp2.env`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/recipes/qwen4-35b-hi2-tp2.env)
(both source `qwen4-35b-mtp2.env`). There is **no** `qwen4-35b-hi2-tp4.env`; 4×
HI2 uses the stock `qwen4-35b-mtp*` recipes pointed at this pack (`#265`).

```sh
MODEL=/path/to/Qwen4-35B-A3B-HI2-4bpw VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=qwen4-35b-hi2-tp1
```

Use `RECIPE=qwen4-35b-hi2-tp2` on two cards. The recipe selects
`--tokenizer $MODEL/tokenizer-compat` when that directory exists and you did
not pass `EXTRA_ARGS`. If you do pass `EXTRA_ARGS`, include the tokenizer
yourself.

| Knob | `qwen4-35b-hi2-tp1` | `qwen4-35b-hi2-tp2` |
|---|---|---|
| Cards | **1×** V620, `TP=1`, `RDNA_AR=0` | **2×** V620, `TP=2` / `EP=2`, `RDNA_AR=1` |
| Port | **18120** | **18120** |
| Spec | **MTP=2** (pass `MTP=0` for plain decode) | same |
| Vision | **`vision-cap`** + HIP ViT | same |
| PLE default | `bf16` pinned UVA (~**19.1 GiB** host RAM rank 0) | `bf16` (~**9.6 GiB**/rank) |
| Disk PLE | `PLE=engram-disk` (Mode B) or `PLE=hi2-disk` (Mode A) cuts per-worker `VmLck` to ~**0.41 GiB** (`#265`) | same |
| Hub | **No** | **No** |

`#266` author-host vision-on (`serve_validate.sh`, Fork-source, not wiki-tested):

| Recipe | 1k c=1 PP / TG | 1k c=8 agg TG | 16k c=1 PP / TG | PPL |
|---|---|---|---|---|
| `qwen4-35b-hi2-tp1` | 2885 / 116.4 | 185.0 | 2725 / 111.2 | 7.14 |
| `qwen4-35b-hi2-tp2` | 3890 / 154.4 | 354.2 | 3956 / 144.2 | 7.20 |

Author-host multimodal (384×384 and 1024×768) **PASS**. Weights ~**21.2 GiB** on
1× / ~**11.3 GiB**/GPU on 2×. Treat those as **Fork-source**.

`#general` / `#vllm-rdna` (6 Dec) published a BetterBench 0.6.1 report of the
HI2 recipes on **1× / 2× / 4×** V620 (tree `6f64da6d`, MTP=2, vision on,
**before** `#268`):
[Qwen4-35B-A3B HI2 on V620](https://blivioniag.github.io/benchmarks/qwen4-35b-a3b-hi2-v620/REPORT.html).

| Arm | Launch | Combined decode (c=1) | c=8 agg | ~47k prefill |
|---|---|---:|---:|---:|
| TP=1 | `RECIPE=qwen4-35b-hi2-tp1` | 100.9 | 164.9 | 2575 tok/s |
| TP=2 | `RECIPE=qwen4-35b-hi2-tp2` | 131.1 | 326.7 | 3804 tok/s |
| TP=4 | `RECIPE=qwen4-35b-hi2-tp2 TP=4` | 155.5 | 459.0 | 4300 tok/s |

TP=4 is **not** a shipped recipe — it is `-tp2` with `TP=4` (EP=4). The 1-card
arm saturates by c=4; a concurrency-only `MAXBAT=2048` rerun cut c=8 TTFT p50
**4521 → 1628** ms. **Community / Needs verify** — not wiki-tested, not the
author-host `serve_validate.sh` table, and the pin is pre-`#268` so quality
(not the speed table) may differ after the codebook fix.

`#vllm-rdna` (7 Dec): a **1× 32 GB** host serving the published HI2 pack from
GHCR `:nightly-0.34.0-rocm7.14.0` with **FP8 E4M3** KV saw weights ~**21–22 GiB**
and KV ~**3–4 GiB**, leaving little room for two **128k** pools. Recipe default
is still `KV=auto` / `MAXLEN=65536` (author-host comment: ~**5.25 GiB** KV at
~124k tokens). Disk PLE (`PLE=engram-disk` / `hi2-disk`) is the documented
host-RAM cut. Author pointed at **INT8 KV** as a possible follow-up — **not** a
shipped `qwen4-35b-hi2-tp1` flag. Same thread: swapping Unsloth's official Qwen4
MTP weights onto the pack was reported to help decode; the published HF card is
already QAD. **Community / Needs verify.**

## HI2 v6 4 bpw (1× / 2×) {#hi2-v6}

[`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) merged **8 Dec
12:49 UTC** (`c534871d`). It is the HI2 **v6.0** runtime
(`--quantization hi2`, `format_version="6.0"`, `u24_trellis` 33-codec SoA
tiles + `int8row` PLE). `HI2Config` auto-dispatches on `format_version`, so
the same `qwen4-35b-hi2-tp1` / `-tp2` recipe files serve v5 or v6 — point
`MODEL` at the matching pack. v5 `#268` is **not** retracted.

Public pack:
[`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw)
(~**40.55 GiB**, measured **4.41 bpw**, QAD). Quantizer
[`BlivionIaG/hi2`](https://github.com/BlivionIaG/hi2) v6.0. `#vllm-rdna` (8–9
Dec). Pull HEAD **after `#270`**. **Not** Hub.

```sh
MODEL=/path/to/Qwen4-35B-A3B-HI2-v6-4bpw VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=qwen4-35b-hi2-tp2
```

`#270` author-host 2× V620 (`RECIPE=qwen4-35b-hi2-tp2`, TP=2 / EP=2, MTP=2,
vision-on, Fork-source, not wiki-tested):

| Cell | Prefill tok/s | Decode tok/s/req |
|---|---:|---:|
| 1k × 512, c=1 | 3959 | 154.26 |
| 1k × 512, c=4 | — | 71.05 (252.42 agg) |
| 1k × 512, c=8 | — | 50.56 (345.99 agg) |
| 16k × 1k, c=1 | 3999 | 149.49 |

Weights ~**10.68 GiB**/GPU, KV **15.56 GiB** (~885k tokens). Served PPL probe
**6.85** vs **7.20** on the v5 pack. Prefix-cache TTFT **2.36×**. Stall probe
**PASS**. Treat those as **Fork-source**. Discord tok/s stays **Needs verify**.

`#vllm-rdna` (9 Dec): HI2 v6 4bpw is **roughly on par** with Unsloth
**UD-Q4_K_XL** (HF card: Unsloth KLD **0.028** vs HI2 v6 QAD **0.036** on the
same 18-window BF16 teacher). Same thread: do **not** treat it as near-lossless
vs Flash-Next / AWQ until an A/B lands. vLLM **GGUF** for this model is
plugin-supported on the image but **not** the recommended Qwen4 path (HI2 is).
**Community / Needs verify.**

A separate experimental engine, not this vLLM path: [hix2](../choose-a-stack.md)
(`#hix2`). Morning **9 Dec** `MissingHi2Tensor` on a v6 pack is **historical** —
HEAD after [`hix2#89`](https://github.com/BlivionIaG/hix2/pull/89) packs HI2
v5/v6 `index_qk_proj`; the README lists Qwen4 HI2 **v5 / v6.0**. Wave 2
prefill is [`hix2#77`](https://github.com/BlivionIaG/hix2/pull/77). Day-to-day
vLLM v6 is still HEAD after `#270`. **Not** a wiki default.

`#hi2` (10 Dec): a **custom** HI2 v6 pack that **quantizes `lm_head`** failed to
load in vLLM-rdna (v5 loaded). That is **not** the published
`Qwen4-35B-A3B-HI2-v6-4bpw` card. Do not treat unpublished 8 bpw / `lm_head`-quant
experiments as recipes. **Community / Needs verify.**

## Related

- [Serve scripts](serve-scripts.md) — launcher hygiene
- [Recipes](recipes.md) — card-count picks
- [Fork progress](fork-progress.md) — Hub vs HEAD
- [Choose a stack](../choose-a-stack.md) — llama.cpp first-day numbers
- [Radiance](../radiance.md) — experimental HIP engine (Qwen4 `.rad` packs, not these vLLM recipes)
