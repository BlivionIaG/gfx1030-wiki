# Qwen4-35B-A3B (vLLM HEAD)

> **WIP / HEAD-only.** Native gfx1030 serving landed on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`
> ([`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) merged 5 Dec 2026).
> **Not** in Hub **`v0.31.0-extras`**. See
> [Verification status](../reference/verification.md#qwen4md).

Official [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B)
(**Apache-2.0**) is a **35B / 3B-active** MoE (`qwen4_moe`, Qwen4Exp architecture).
HEAD serves the **stock BF16 checkpoint as FP16** on **4× V620** (TP=4 / EP=4).
Two in-tree recipes: `qwen4-35b-mtp0` and `qwen4-35b-mtp2`. `#general` /
`#vllm-rdna` (4–5 Dec): this is an option for hosts that were on 3.5 **35B / 27B**,
**not** a 4-card Flash-Next replacement.

Day-to-day Flash-Next stays `RECIPE=flashnext-mtp2`. Pull HEAD **after `#264`**
(tip `b13917f1`) or org GHCR `nightly` from that merge. Draft
[`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) (HI2 v5.0 for this
model) is **not** a recipe.

1× / 2× vLLM recipes do **not** exist. Stock llama.cpp on 1× V620 is the
community first-day path — [choose a stack](../choose-a-stack.md#what-fits-well-on-v620).

## Recipe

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
| Cards | **4×** V620, `TP=4` / `EP=4` | Not a 1- or 2-card recipe |
| Port | **18120** | Recipe `HOST=127.0.0.1` — pass `HOST=0.0.0.0` to bind all interfaces |
| `MAXLEN` | **65536** | Receipts stop at 32k cells. `FULL_AND_PIECEWISE` |
| Spec | **MTP=2** or **MTP=0** | Checkpoint MTP layer (`mtp_num_hidden_layers=1`) |
| Frontend | API server | **`language-model-only`** — vision is **not** validated on RDNA |
| PLE | **`bf16`** | Recipe comments: ~**41 GB** 16×10M n-gram table in **host RAM** (not VRAM). Backbone ~**18 GB** FP16 per card at TP=4 |
| HIP prefill GEMM | **on** (`VLLM_RDNA_HIP_PREFILL_GEMM=1`) | Code default is **0**. These two recipes turn it on |
| MonoKernel | **off** | K2 kernel is Flash-Next H=2560 / E=512 |
| Hub | **No** | Clone HEAD / GHCR `nightly` after `#264` |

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

## Related

- [Serve scripts](serve-scripts.md) — launcher hygiene
- [Recipes](recipes.md) — card-count picks
- [Fork progress](fork-progress.md) — Hub vs HEAD
- [Choose a stack](../choose-a-stack.md) — llama.cpp first-day numbers
