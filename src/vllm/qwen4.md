# Qwen4-35B-A3B (vLLM, after the 4 Dec pin)

Native gfx1030 serving is on [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras` **after** the kernel pin [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123). Those later merges were not re-audited line by line. **Not** in Hub **`v0.31.0-extras`**. Author tok/s below are **Fork-source**. Discord tok/s stay **Community / Needs verify** — [verification](../reference/verification.md#qwen4md).

Official [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) (**Apache-2.0**) is a 35B / 3B-active MoE. Pull `rdna_extras` after [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (merge `c534871d`, 8 Dec 2026) for HI2 v6. `#264` is stock BF16. `#265` / `#266` / `#268` are HI2 v5.

| Family | Cards | Recipe | Weights |
|---|---|---|---|
| Stock BF16 served as FP16 | **4×** (`TP=4` / `EP=4`) | `qwen4-35b-mtp2` / `qwen4-35b-mtp0` | [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| HI2 v5.0 ~4 bpw | **1×** or **2×** | `qwen4-35b-hi2-tp1` / `qwen4-35b-hi2-tp2` | [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw) |
| HI2 v6.0 ~4 bpw (`u24_trellis`) | **1×** or **2×** | same `qwen4-35b-hi2-tp*` (auto-dispatch on `format_version`) | [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw) |

Day-to-day Flash-Next stays `RECIPE=flashnext-mtp2`. This is not that replacement. Stock llama.cpp on the BF16 checkpoint is a separate community path — [verification](../reference/verification.md#qwen4md). Radiance **1×** IQ4R-V4 (public `.rad` pack, not these recipes): [Radiance](../radiance.md#qwen4-iq4r-v4).

## Stock BF16 (4×)

Files: [`qwen4-35b-mtp2.env`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/recipes/qwen4-35b-mtp2.env) and [`qwen4-35b-mtp0.env`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/recipes/qwen4-35b-mtp0.env). Clone + [host venv](host-venv.md):

```sh
MODEL=/path/to/Qwen4-35B-A3B VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=qwen4-35b-mtp2 \
  EXTRA_ARGS='--tokenizer /path/to/Qwen4-35B-A3B/tokenizer-compat'
```

The model directory ships `tokenizer-compat/` because the root tokenizer is tiktoken remote code. Pass that directory as `--tokenizer`.

| Knob | In the file |
|---|---|
| Cards | **4×**, `TP=4`. Not a 1- or 2-card stock-BF16 recipe |
| Port | **18120**. `HOST=127.0.0.1` — pass `HOST=0.0.0.0` to bind all interfaces |
| `MAXLEN` | **65536**. `MTP=2` or `MTP=0` |
| Vision | `vision-cap` is on. Recipe comment: BF16 vision is **not** GPU-qualified |
| PLE | `bf16`. Comment: ~**41 GB** 16×10M table in host RAM. Backbone ~**18 GB** FP16 per card at TP=4 |
| `VLLM_RDNA_HIP_PREFILL_GEMM` | **1** in this file. Code default is **0** |
| MonoKernel | Off. Not Hub |

Do not copy another host’s `HIP_VISIBLE_DEVICES`. `PRINT=1` dumps argv.

`#264` author-host `serve_validate.sh` (Fork-source, not wiki-tested):

| Recipe | 1k c=1 | 1k c=8 | 16k c=1 | 16k c=8 |
|---|---:|---:|---:|---:|
| `qwen4-35b-mtp2` | 127.0 | 380.0 | 95.1 | 186.0 |
| `qwen4-35b-mtp0` | 78.0 | 299.9 | 60.5 | 164.4 |

MTP=2 acceptance **79.3%**, PPL **6.77**. Discord tok/s are not this table.

## HI2 v5 (1× / 2×) {#hi2-v5}

[`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) is the v5.0 runtime (`--quantization hi2`, `format_version="5.0"`). [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) adds the recipe files and HIP ViT (`VLLM_RDNA_VIT_HIP=1`). [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) aligns the default `gauss_lm_i8` codebook with the spec. No new flags. Author-host 2× WikiText-2 PPL **6.70 → 6.53**. **Fork-source.**

```sh
MODEL=/path/to/Qwen4-35B-A3B-HI2-4bpw VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=qwen4-35b-hi2-tp1
```

`qwen4-35b-hi2-tp2` is the two-card file. Both source `qwen4-35b-mtp2.env` and pass `--tokenizer $MODEL/tokenizer-compat` when that directory exists and you did not set `EXTRA_ARGS`. There is no `qwen4-35b-hi2-tp4.env`.

| Knob | `tp1` | `tp2` |
|---|---|---|
| Cards | **1×**, `TP=1` | **2×**, `TP=2` / `EP=2` |
| Port | **18120** | **18120** |
| Spec | **MTP=2** (pass `MTP=0` for plain decode) | same |
| Vision | `vision-cap` + HIP ViT | same |
| PLE | `bf16`, comment ~**19.1 GiB** host RAM on rank 0 | `bf16`, ~**9.6 GiB**/rank |
| Disk PLE | `PLE=engram-disk` or `PLE=hi2-disk` cuts per-worker `VmLck` to ~**0.41 GiB** (`#265`) | same |

`#266` author-host vision-on (Fork-source): `tp1` 1k c=1 **2885** PP / **116.4** tok/s; `tp2` **3890** / **154.4**. A public BetterBench on tree `6f64da6d` (pre-`#268`) is **Community / Needs verify** — [report](https://blivioniag.github.io/benchmarks/qwen4-35b-a3b-hi2-v620/REPORT.html).

## HI2 v6 (1× / 2×) {#hi2-v6}

[`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec, `c534871d`) is v6.0 (`u24_trellis`). Same recipe files. Point `MODEL` at the v6 pack. v5 `#268` stays valid.

```sh
MODEL=/path/to/Qwen4-35B-A3B-HI2-v6-4bpw VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=qwen4-35b-hi2-tp2
```

`#270` author-host 2×, MTP=2, vision-on (Fork-source): 1k c=1 prefill **3959** tok/s, decode **154.26** tok/s/req. Served PPL **6.85** vs **7.20** is the **pre-`#268`** v5 pack, not the post-`#268` **6.53**. Weights ~**10.68 GiB**/GPU.

`#vllm-rdna` (9 Dec): treat v6 as roughly on par with Unsloth UD-Q4_K_XL, not as near-lossless vs Flash-Next or AWQ. **Community / Needs verify.** vLLM GGUF is not the Qwen4 path these recipes are.

`#hi2` (10 Dec): a custom v6 pack that quantizes `lm_head` did not load in vLLM-rdna (v5 did). That is not [`Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw). **Community / Needs verify.**

hix2 loads this v6 pack (v6.0 since `#75`, v6.1 since `#94`). **vLLM-rdna does not load v6.1:** [`hi2.py`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/vllm/model_executor/layers/quantization/hi2.py) `SPEC_VERSIONS` is `("4.0", "4.1", "5.0", "6.0")`. `#hix2` (13 Dec): HEAD at `c534871d` / `#270` refused a HI2 **v6.1** pack with `hi2 version '6.1' is not supported (supported: ('4.0', '4.1', '5.0', '6.0'))`. Use the published **v6.0** pack for these recipes. Details: [resources](../meta/resources.md). Radiance `.rad` packs are [Radiance](../radiance.md).

`#benchmarks` (24 Dec): one **2× V620** host on vLLM Qwen4-35B-A3B **HI2 v6 4bpw** TP=2 (BetterBench 0.6.1) reported combined decode **114.1** tok/s and prefill ~**3.0–3.3k**. **Community / Needs verify.** That is below the `#270` author-host 2× **154** tok/s — different host, not a recipe change.

## Related

- [Serve scripts](serve-scripts.md)
- [Recipes](recipes.md)
- [Fork progress](fork-progress.md#after-the-4-dec-pin)
