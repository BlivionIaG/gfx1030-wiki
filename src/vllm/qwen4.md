# Qwen4-35B-A3B (vLLM HEAD)

> **WIP / HEAD-only.** Native gfx1030 serving landed on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`
> ([`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) merged 5 Dec 2026;
> HI2 v5 [`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) 5 Dec 16:35 UTC;
> 1×/2× vision recipes [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266)
> 5 Dec 20:55 UTC). **Not** in Hub **`v0.31.0-extras`**. See
> [Verification status](../reference/verification.md#qwen4md).

Official [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B)
(**Apache-2.0**) is a **35B / 3B-active** MoE (`qwen4_moe`, Qwen4Exp architecture).
HEAD has two families:

| Family | Cards | Recipe | Weights |
|---|---|---|---|
| Stock BF16 served as FP16 | **4×** V620 (`TP=4` / `EP=4`) | `qwen4-35b-mtp2` / `qwen4-35b-mtp0` | [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| HI2 v5.0 ~4 bpw | **1×** or **2×** | `qwen4-35b-hi2-tp1` / `qwen4-35b-hi2-tp2` | [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw) |

`#general` / `#vllm-rdna` (4–6 Dec): this is an option for hosts that were on
3.5 **35B / 27B**, **not** a Flash-Next replacement. Day-to-day Flash-Next stays
`RECIPE=flashnext-mtp2`.

Pull HEAD **after `#266`** (tip `6f64da6d`) or org GHCR `nightly` from that merge.
Draft [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (HI2 v5
`gauss_lm_i8` codebook alignment) is **not** a recipe. Open Flash-Next drafts
`#250` / `#262` / `#267` are also **not** Qwen4 recipes.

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
| Hub | **No** | Clone HEAD / GHCR `nightly` after `#266` |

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

`#vllm-rdna` (6 Dec) posted a public BetterBench 0.6.1 run of
`RECIPE=qwen4-35b-hi2-tp1` on **1×** V620 (tree `6f64da6d`, MTP=2, vision on):
combined decode ~**101** tok/s, c=8 aggregate ~**165** tok/s, 64k-class prefill
median ~**2575** tok/s. **Community / Needs verify** — not wiki-tested, not the
author-host `serve_validate.sh` table.

Draft `#268` may change the **default** `gauss_lm_i8` codebook to match the
normative spec. Stay on merged `#266` until that lands.

## Related

- [Serve scripts](serve-scripts.md) — launcher hygiene
- [Recipes](recipes.md) — card-count picks
- [Fork progress](fork-progress.md) — Hub vs HEAD
- [Choose a stack](../choose-a-stack.md) — llama.cpp first-day numbers
