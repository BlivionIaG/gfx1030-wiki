# vLLM Quantization on gfx1030

> **WIP:** Throughput numbers are **community-reported**. See
> [Verification status](../reference/verification.md#vllm-quantizationmd).

## GPTQ vs AWQ

| Format | `-extras` kernel path | Notes |
|---|---|---|
| **GPTQ** (e.g. `btbtyler09/Qwen3.8-27B-GPTQ-4bit`) | `RDNA2W4A16LinearKernel` — native gfx1030 HIP | Best `-extras` throughput. Force with `VLLM_DISABLED_KERNELS=ExllamaLinearKernel,TritonW4A16LinearKernel`. |
| **AWQ** (e.g. `Qwen3.8-27B-AWQ-INT4`) | `RDNA2W4A16LinearKernel` on gfx10x | As of Aug 2026 extras, AWQ dense routes through the same native W4A16 kernel as GPTQ (fork-author reported ~151 output t/s; **needs verify** on your image). |
| **compressed-tensors** (e.g. `cyankiwi/Qwen3.8-27B-AWQ-INT4`) | Mixed — use `--quantization compressed-tensors` | Custom int4 re-quants; benchmark against GPTQ/AWQ. |
| **AWQ-vd** (e.g. `ikantkode/Qwen3.8-27B-AWQ-vd`) | `RDNA2W4A16LinearKernel` when dense | Community-tuned AWQ variant; confirm kernel in logs. |

On **older images** (before the AWQ→RDNA2 dispatch fix), AWQ fell through to Triton/Exllama and could
stall at ~4–5 t/s on a 27B. Pull the latest `-extras` image and confirm
`Using RDNA2W4A16LinearKernel` in startup logs. Qwen3.8-27B AWQ also needs the fork's
**`head_size=256`** FlashAttention path — without it, FA falls back or never lists `RDNA_ATTN`.

Kernel dispatch details: [rdna_extras fork](fork.md#kernel-dispatch-on-gfx1030).

`#vllm-rdna` (14 Oct) + merged [`#98`](https://github.com/opengfx1030/vllm-rdna/pull/98): RDNA2 W4A16
**MoE** no longer synthesizes **symmetric** zero points. Asymmetric compressed-tensors checkpoints
(e.g. `cyankiwi/*-AWQ-INT4`, group 32, int8 zeros) used to miss the native experts kernel and fall
back to generic Triton WNA16 MoE. Asymmetric **8-bit** checkpoints still fall back. Confirm
`RDNA2W4A16MoEExperts` (or dense `RDNA2W4A16LinearKernel`) in logs. **Not** in Hub
`v0.31.0-extras` (11 Oct bake) — clone HEAD.

## KV-cache dtype

| Dtype | When people use it | `#vllm-rdna` notes |
|---|---|---|
| **`float16`** | Long-context / agents / tool calling | Default recommendation. `VLLM_USE_FA_RDNA2=1` currently needs fp16 KV. **Required** on current QSA / Flash-Next backends (see below). |
| **`int8_per_token_head`** | Throughput on older GPTQ / Triton FA | Reported **5–10 t/s above fp8** in TG (and higher PP) in limited testing. One report that it misbehaves with chunked prefill. **Not selected** on QSA Flash-Next — those backends do not list int8 KV. |
| **`fp8`** | VRAM savings (older dense 27B) | `#vllm-rdna` Sep 22: **blocked** on current QSA / Flash-Next. Two independent gates — [troubleshooting](../troubleshooting/vllm-flash-next.md#fp8-kv-rejected-on-qsa). Older dense-27B reports that fp8 was slower than `int8_per_token_head` and dropped quality on long sessions. |
| **KVarN** | Third-party KV compression | Raised concurrency on Qwen, **broke tool calling**, failed on Gemma 4. Community verdict: skip for agents. |

Prefer **`float16`**. Do not plan on `--kv-cache-dtype fp8` for QSA / Flash-Next until the extras fork
re-enables a gfx1030 path. `#vllm-rdna` (Sep 23–24): community is **testing INT8 KV** via upstream
[quantized KV cache](https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/)
(RDNA2 has no FP8) aiming at more concurrent long context (e.g. **4× 256k**). That is **not** the
same as INT8 **decode shadows**, and QSA backends still **do not list** int8 KV — treat as
**Needs verify**, not a recipe.

## MTP speculative decoding

MTP (`--speculative-config '{"method":"mtp","num_speculative_tokens":N}'`) can boost throughput on GPTQ
models with CUDA graphs enabled. Acceptance rates dropped after a v0.27.1 speculator update (~0.25), but
base decode speed remains good — worth testing on your model. Example in
[Configuration](configuration.md#docker-compose-example-gptq--mtp--cuda-graphs).

MTP is **not free at high concurrency**. A `#vllm-rdna` TP4 matrix on **Qwen3.6-35B-A3B-FP16**
(4× V620, `--enforce-eager`, 16k/1k-style bench) reported MTP-2 **+17%** output tok/s at `c=1`, but
**−53%** at `c=8`. Use MTP for latency-critical single-stream; leave it off for batched throughput.

`#vllm-rdna` (Sep 15): `RDNA2W4A16MoEExperts` was reported to raise **usable concurrency** on MoE
W4A16 — confirm the kernel in logs. **Pipeline-parallel MTP** needs upstream
[`vllm#46994`](https://github.com/vllm-project/vllm/pull/46994) (merged; next vLLM release). A 3×
V620 Flash-Next + MTP squeeze is the in-tree `flashnext-pp3-mtp2` recipe on HEAD
([PP3](flash-next-serve.md#flash-next-3x-pp3)); the older leapdragon overlay is
[historical](flash-next-serve.md#flash-next-3x-pp3-mtp). Hub **`v0.31.0-extras`** lags.

`#vllm-rdna` (Sep 18): on Flash-Next, **MTP can block the int4 PLE fused decode path**. If logs show
Triton GDN / PLE fallback and decode is stuck in the teens of t/s, A/B **MTP off** before blaming
P2P. Separately, the MTP **draft head** may still be **bf16 MoE** even when the main experts are
W4A16 — quantize those draft experts offline if you stay on MTP
([3× overlay](flash-next-serve.md#flash-next-3x-moe-hip-overlay)). `#vllm-rdna` Sep 18: **no MTP on the
Hub `v0.28.0-extras` line**; that work is aimed at the `rdna_extra/v0.29.0` rebase.

`rdna_extras` HEAD
[`700753d9`](https://github.com/opengfx1030/vllm-rdna/commit/700753d9add5c4a5586126d561f23c6099e71609)
(25 Sep) **unbreaks MTP draft inference** on gfx1030: `amdsmi_shut_down()` exceptions no longer
mask a successful MoE config lookup (that used to kill the drafter on ranks 1–3 and deadlock
NCCL), and Qwen4Exp MTP uses **local-argmax** draft sampling when
`speculative_config.use_local_argmax_reduction=true`. Author-host 4× V620 W4A16 Flash-Next
**MTP-2** then **boots** (FA + `FULL_DECODE_ONLY` **~46 t/s**; Triton + `FULL_AND_PIECEWISE`
**~49 t/s**) but stays **below MTP-0 (~61 t/s)** — documented **~0.73–0.85×** penalty. `#vllm-rdna`
(Sep 25): community still reports the same “boots, not faster than MTP-0” class.

[`30632b2`](https://github.com/opengfx1030/vllm-rdna/commit/30632b2fa3239ea9057afd39595b84b540359d69)
(27 Sep) captures the **draft** decode graph at `max_num_reqs` (MTP-2 **c=8** was eager).
Author-host: **+18%** at 8×1k / **+5%** at 8×16k; still **~0.87× vs MTP-0** at 16k. One later
host with a matching TunableOp table reported MTP **above** MTP-0 — treat that as **Needs
verify**, not a retraction of the 0.73–0.87× class. Present in Hub **`v0.31.0-extras`**;
commits after the bake pin still want clone + [host venv](host-venv.md).

Merged [`#26`](https://github.com/opengfx1030/vllm-rdna/pull/26): concurrent MTP-2 (9–16 rows)
can stay on HIP MoE with `VLLM_ROCM_MOE_SKINNY_MAX_M=16`. Default remains **8**. See
[prefill vs decode](../troubleshooting/vllm.md#prefill-blocks-decode--mtp-stalls-under-concurrency).

`#vllm-rdna` (Oct 8): on current `rdna_extras` MTP-2, if **temperature > 0**, set
`"draft_sample_method":"probabilistic"` inside `--speculative-config`. The greedy / local-argmax
draft path (`700753d9`) is the default; non-zero temp without the probabilistic sampler is the
community-reported miss. Example:

```bash
--speculative-config '{"method":"mtp","num_speculative_tokens":2,"draft_sample_method":"probabilistic"}'
```

Same thread: day-to-day `rdna_extras` MTP-2 was **~60–90 t/s** on one host (community; not a
recipe). Hub **`v0.31.0-extras`** includes the MTP=2 path; A/B acceptance on your host.

## INT4 on gfx1030 (no native int4 ALUs)

RDNA2 has no hardware int4 matrix units. The `-extras` W4A16 kernels use **vdot2 on fp16 with on-the-fly
dequant** — int4 weights packed and processed via `dp4a`-style instructions. Both GPTQ and AWQ dense now
hit the same native HIP kernel on current `-extras` images.

Recent fork work on hybrid GDN models (Qwen3.8-27B-AWQ-INT4, TP4) **reported** **~93 output tok/s** with CUDA
graphs (1024/512), **~331 total tok/s** at 8 concurrent requests (16k/512), and prefill peaks of
**1450–1573 tok/s** — with the full HIP GDN prefill + decode chain replacing Triton JIT.

## Tips

- Lower `--gpu-memory-utilization` (e.g. `0.9` → `0.8`) if KV-cache allocation OOMs on 16 GB cards.
- For GPTQ or AWQ on `-extras`: set `VLLM_DISABLED_KERNELS=ExllamaLinearKernel,TritonW4A16LinearKernel` and
  watch logs for `RDNA2W4A16LinearKernel`.
- On older images, AWQ could fall through to Triton (~4–5 t/s on a 27B). Pull latest `-extras` and confirm
  the native kernel is active before blaming the quant format.
- Don't force `--attention-backend` or `--quantization` — let vLLM auto-select unless A/B testing.
- Mount Triton and torch-compile caches (see [Configuration](configuration.md#cache-volumes-first-boot-is-slow)).

## Experimental: EXL3 and Quark (`#vllm-rdna`, Sep–Oct 2026)

`#announcements` (11 Oct 2026): **EXL3** is listed among the **v0.31.0** extras features, and
the launcher ships `RECIPE=27b-exl3`. Older Hub tags (`v0.27.1-extras*`, `v0.28.0-extras*`) do
**not** have that bake. Treat EXL3 as **experimental** even on 0.31 — mul1-tested path; A/B
before production. **AMD Quark** is still not a drop-in on current `-extras`.

| Format | Status | Notes |
|---|---|---|
| **EXL3** (e.g. community 9B 3bpw Ornith builds) | **Experimental** | Single-card serve recipes with CUDA graphs (`FULL_AND_PIECEWISE`, capture sizes `1,2,4,8`) were shared in `#vllm-rdna`. Goal is fitting small models on **16 GB** consumer cards; Triton leftovers can still bloat VRAM. Sep 19 kernel was [3inst only](#exl3-3inst-only-vllm-rdna-sep-19); `#vllm-rdna` Sep 24: **`rdna_extra/v0.29.0` now has mul1**. `#vllm-rdna` Oct 2: **HEAD is mul1-tested only**; 3inst is untested. Not a drop-in on every Hub tag. |
| **AMD Quark** (e.g. [`amd/Qwen3.8-27B-Quark-Qronos-INT4-W4A16`](https://huggingface.co/amd/Qwen3.8-27B-Quark-Qronos-INT4-W4A16)) | **Needs verify** | Marketed near MXFP4 quality; needs Quark-capable runtime (upstream PRs `#48606` / `#46110`). Community hit import issues — not a drop-in on current `-extras`. |

### EXL3: 3inst only (`#vllm-rdna`, Sep 19) {#exl3-3inst-only-vllm-rdna-sep-19}

`#general` (Sep 18) and `#vllm-rdna` (Sep 19): the gfx1030 EXL3 kernel on **`rdna_extras` HEAD** was
**3inst**, not **mul1**. 3inst is easier to execute at inference, **not** higher quality. Mixed
bit-widths are still not wired: MTP at 6 bpw, `lm_head` at 8 bpw, and vision in bf16 will not load
together. On **published Hub `-extras`**, keep **uniform 3 bpw** and the **head in bf16**.

`#vllm-rdna` (Sep 24): [`rdna_extra/v0.29.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.29.0)
now implements **mul1**, so **existing EXL3 packs can load**. HIP EXL3 work is still in testing.
**Needs verify** — do not assume Hub tags have this.

`#vllm-rdna` (Sep 29–30) + `rdna_extras` commits (30 Sep–1 Oct): EXL3 is a **weight format** —
you do not need the **exllamav3** runtime. mul1 decode / K=1..8 from `rdna_extra/v0.30.0` is
now **on `rdna_extras` HEAD** and **GPU-run on gfx1030** (215/215 EXL3 tests; Qwen3.8-27B
3.00 bpw mul1 **TP=4** `FULL_AND_PIECEWISE` + `RDNA_ATTN` coherence pass). Author-host
[`74315f4`](https://github.com/opengfx1030/vllm-rdna/commit/74315f4cf7e6f20a31363dbbc6e4b6c3fae51f4d):
1k/512 **~18.9 t/s** (c=1) / **~81.8 t/s** agg (c=8); 16k/1k **~13.7 t/s** / **~830 tok/s**
PP (c=1). **Needs verify** on other hosts. Not in Hub `-extras`. Draft
[`#32`](https://github.com/opengfx1030/vllm-rdna/pull/32) is the earlier kernel-port PR; the
loader rewrite landed as follow-up commits on HEAD.

Stale inductor artifacts: `VLLM_DISABLE_COMPILE_CACHE` does **not** clear
`TORCHINDUCTOR_CACHE_DIR` — [troubleshooting](../troubleshooting/vllm.md#torchinductor-cache-survives-vllm-disable-compile-cache).

`#vllm-rdna` (Oct 2): current `rdna_extras` HEAD is **tested for mul1 only**. The maintainer has
**not** run 3inst. Prefer a **mul1** pack on HEAD. Public community mul1 27B:
[`quark75/Qwen3.8-27B-EXL3-3.0bpw`](https://huggingface.co/quark75/Qwen3.8-27B-EXL3-3.0bpw)
(use with the [27b-exl3 serve recipe](serve-scripts.md)). A calibrated 3inst Flash-Next upload
exists — [`BlivionIaG/Qwen3.8-Flash-Next-EXL3-3bpw-3inst`](https://huggingface.co/BlivionIaG/Qwen3.8-Flash-Next-EXL3-3bpw-3inst)
— but was **not GPU-tested** on that date. Do not treat it as a recipe.

A mixed 3+6 bpw pack around **50 GB** was called tight for **2× V620** and still needed
calibration. Experimental kernels had only been tried on an **Ornith 1.5 9B** quant — not
confirmed on 2× Flash-Next. `#general` (Sep 18) and `#vllm-rdna` (Oct 2): older **0.27 / 0.28**
images can **unpack** an EXL3 download (one ~12.5 GB pack ballooned to **~54 GB**) and OOM —
size host RAM, not just the download. Flash-Next EXL3 is still **not a 1× V620 path** without
heavy RAM offload.

An uncalibrated public 3inst upload was posted and immediately flagged for rework — do not treat
it as a stable checkpoint:
[`BlivionIaG/Qwen3.8-Flash-Next-EXL3-3bpw-3inst-uncalibrated`](https://huggingface.co/BlivionIaG/Qwen3.8-Flash-Next-EXL3-3bpw-3inst-uncalibrated).
The later **calibrated** 3inst repo above is still **Needs verify**.

`#vllm-rdna` (27 Oct): **EXL3 vs AWQ** on current gfx1030 kernels — EXL3 wins
**size and quality**; AWQ wins **speed and complexity**. Day-to-day testing still
uses **AWQ**. EXL3 kernel work is **paused** in favor of a new RDNA-oriented
weight format ([`BlivionIaG/hi2`](https://github.com/BlivionIaG/hi2)). Public
README: `rdna_hint_flex` stores each row as **INT2 or INT4** (INT8 on request)
plus block scales, an optional smoother, and an **order-16 Hadamard**; you set a
**quality target** and the tool reports the bit rate (`--target-bpw 3.0` is the
compact recipe). HIP kernels and the vLLM loader live in the **vLLM RDNA2 fork**,
not in the hi2 repo. `#vllm-rdna` (30 Oct): **3 bpw** was called a bit
aggressive; **3.5 bpw** may hold quality better but QAD is slow. `#hi2` (1 Nov):
public
[`BlivionIaG/Qwen3.8-27B-HI2-3.0bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-27B-HI2-3.0bpw)
is a **~15 GiB** 27B pack (HF may mis-report the parameter count). Author card:
**66 % INT2 / 34 % INT4**, measured **3.012 bpw**; tool-call / first-tool match
is weaker than **AWQ INT4** at this rate (community: 3.2 bpw may be the next
try). `#vllm-rdna` (12 Nov): TP4 / TP8 hi2 export ranks were **future work**.
Merged [`#171`](https://github.com/opengfx1030/vllm-rdna/pull/171) (15 Nov): HEAD
recipes **`27b-hi2-tp2`** (MTP=0) and **`27b-hi2-tp2-mtp2`** (MTP=2) serve that
pack on **2× V620**. Speed switches stay **off in code** and **on in those two
recipes**. [`#217`](https://github.com/opengfx1030/vllm-rdna/pull/217) (25 Nov)
copies the same validated 27B RDNA2 switch set onto `RECIPE=27b-awq` and
tightens HI2 MoE dispatch — [serve scripts](serve-scripts.md). Guide:
[`docs/rdna2/hi2-27b-tp2-serving.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/rdna2/hi2-27b-tp2-serving.md).
**Not** Hub. Fork-source numbers are **2×** only; do not paste them onto 4× / 8×.
Do not treat hi2 as a Hub day-to-day path — kernels stay on the RDNA2 fork, not a
second clone.

`#benchmarks` (20 Nov): a **second 2× V620** host (Haswell-era **X99**, PCIe **3.0** x8+x16,
**ROCm 7.2.4**) booted `RECIPE=27b-hi2-tp2` with **MAXBAT=256**. Single-stream decode sat next
to the `#171` scoreboard (~**44** vs ~**45** tok/s at 1k/512 c=1); **prefill and TTFT** were
slower. **Community / Needs verify** — not a retraction of the author-host 7.14 table. Prefer
**7.2.0 or 7.14.0** for TP — [ROCm pin](../setup/installing-rocm.md#multi-gpu-pin-rocm-720-or-7140).
Pack author: a same-size quality pass is still in flight. — [community table](recipes.md#community-2x-hi2-tp2).

`#vllm-rdna` / `#hi2` (29 Nov): merged
[`#240`](https://github.com/opengfx1030/vllm-rdna/pull/240) serves an Inkling-2-Mini
**3.5 bpw** HI2 v4.1 pack
([`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw))
on **1–2×** V620 (`RECIPE=inkling2-hi2-tp1` / `-tp2`; Rust siblings `#242` are
text-only). Default `VLLM_RDNA2_HI2_ACT_MODE=a8`. **Not** Hub. This is a
different checkpoint from native NVFP4 `inkling2-mini-*` — [Inkling HI2](inkling.md#hi2-35bpw).

`#vllm-rdna` (5–6 Dec): merged
[`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) / [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266)
serves Qwen4-35B-A3B **HI2 v5.0**
([`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw),
`format_version="5.0"`, `gauss_lm_i8`) on **1–2×** V620
(`RECIPE=qwen4-35b-hi2-tp1` / `-tp2`, vision-on). **Merged**
[`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec) aligns the
default `gauss_lm_i8` codebook with the v5 spec (PPL down, same speed).
**Merged** [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec)
adds HI2 **v6.0** (`u24_trellis`) and
[`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw);
same recipes auto-dispatch on `format_version`. **Not** Hub. Different runtime
from HI2 v4.1 Inkling / 27B packs — [Qwen4 HI2](qwen4.md#hi2-v5) /
[v6](qwen4.md#hi2-v6).

`#vllm-rdna` (12–15 Nov): **oQ6e** Flash-Next packs are public on Hugging Face (search
[`Qwen3.8-Flash-Next-oQ6e`](https://huggingface.co/models?search=Qwen3.8-Flash-Next-oQ6e);
one listed pack is
[`mlx-community/Qwen3.8-Flash-Next-oQ6e-mtp`](https://huggingface.co/mlx-community/Qwen3.8-Flash-Next-oQ6e-mtp)).
Community described the format as an MLX-oriented higher-accuracy quant (often compared to
~8–10 bpw naive) aimed at **TP8**, **not** as a Hub recipe. gfx1030 HIP kernels were **not**
a serve path: first inference ran at about **10 tok/s prefill**, then later MLX-side
tinkering. `#vllm-rdna` (16 Nov): draft
[`#178`](https://github.com/opengfx1030/vllm-rdna/pull/178) is still **open** (native oQ6e
kernels); community TP8/MTP2 benches (~680–708 tok/s prefill / ~68–69 decode on one host)
are **Needs verify**, not a recipe. Stay on GPTQ/AWQ (or documented EXL3/hi2 / GGUF
caveats) until a public fork recipe exists.

HEAD after 16 Nov also serves Unsloth **UD-Q4_K_XL** Flash-Next GGUF
(`RECIPE=flashnext-gguf-mtp0`) — [GGUF](flash-next-serve.md#flash-next-gguf). That is
**not** oQ6e.

HEAD after 3 Dec also serves Morrowmake **FITQ v1** Flash-Next
(`RECIPE=flashnext-fitq-mtp0`, merged [`#261`](https://github.com/opengfx1030/vllm-rdna/pull/261)).
Native gfx1030 trellis kernels + `.fitq` loader. Pack
[`Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake);
spec [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq). **MTP=0** (this
checkpoint has no MTP tensors). [`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263)
adds `flashnext-fitq-dflash2` (FITQ or BF16 DFlash2 drafter). **Not** Hub. Not a
replacement for `flashnext-mtp2` — [FITQ](flash-next-serve.md#flash-next-fitq).

Prefer GPTQ/AWQ on published images until EXL3/Quark land in a tagged Docker build.

`#vllm-rdna` (Sep 29): **W4A8** started as an explore path (public
[`opengfx1030/vllm-rdna#9`](https://github.com/opengfx1030/vllm-rdna/pull/9), `w4a8-wiring` branch).
`#vllm-rdna` (Oct 1): W4A8 is **in `rdna_extras` HEAD** (`VLLM_RDNA2_W4A8_SDOT4` / serve-script
`W4A8=1`) but was **not much faster** than W4A16 dequant-on-the-fly — the stated win then was
**more context**, not decode. `#vllm-rdna` (Oct 9): a later kernel on the **v0.31.0** test line
was called **somewhat competitive vs W4A16**. Merged
[`#140`](https://github.com/opengfx1030/vllm-rdna/pull/140) (26 Oct): `27b-awq` recipe defaults
**`W4A8=1`** on HEAD (int8-activation prefill GEMMs for M≥33; decode stays W4A16). Author-host
4× TP4: 16k c=1 PP **860 → 1075** tok/s; c=8 aggregate out **42.5 → 52.3**; paired PPL ~unchanged.
[`#217`](https://github.com/opengfx1030/vllm-rdna/pull/217) (25 Nov) also turns on unfused FA
prefill, fused add-norm, in-place GDN, and LM-head GEMV on that recipe. Author-host **2×**
AWQ-INT4 c=8 **147 → 190** tok/s (bit-identical greedy). **Fork-source** on those hosts; Hub
**`v0.31.0-extras`** may still leave the knobs off — check `PRINT=1`. Set `W4A8=0` to force
W4A16 prefill. EXL3 still **needs optimizations**. **W8A8** was called theoretically the fastest int8 layout. **Merged**
[`#221`](https://github.com/opengfx1030/vllm-rdna/pull/221) (27 Nov, `#vllm-rdna`)
is the HIP W8A8 dense/HC **prefill** path (flags default **off**). Recipe
`flashnext-w8a8-mtp2` ([`#228`](https://github.com/opengfx1030/vllm-rdna/pull/228))
turns them on. Author-host 4× Flash-Next **2552 → 3627** tok/s cold PP at 16k —
**Fork-source** on that host, taken **before** merged [`#222`](https://github.com/opengfx1030/vllm-rdna/pull/222)
was in the same tree; post-rebase receipt **+27–35%** agg prefill — **Needs verify**.
Lossy (token-exact is the wrong gate). `#vllm-rdna` (27–28 Nov): community said W8A8 vs
W4A16 **felt similar** with some loss — no paired bench. Day-to-day stays `flashnext-mtp2`.

**Merged** [`#231`](https://github.com/opengfx1030/vllm-rdna/pull/231) (28 Nov):
opt-in AWQ→W8A8 prefill on **27B** (`VLLM_RDNA2_AWQ_W8A8=prefill` or `1`; default
**0**). Recipe `27b-awq-tp2-w8a8` sources the TP=2 W4A16 file and turns that on
(`MAXLEN=131072` so both weight tables fit with FP16 KV). `27b-awq-tp2-rust`
adds MTP=2, INT4 KV, and `RUST_FRONTEND=1`. Author-host **2×** 1k c=1 PP
**748.7 → 1444.6** tok/s with `prefill`. **Not** a native W8A8 checkpoint —
`#vllm-rdna` (28 Nov): no useful public pack.

**Merged** [`#237`](https://github.com/opengfx1030/vllm-rdna/pull/237) (29 Nov):
asymmetric per-token INT8 activation scale (`VLLM_RDNA_W8A8_ASYM=1`, now on
`flashnext-w8a8-mtp2`; `#230` closed into this). vs exact FP16 on author-host
4×: KL **0.089 → 0.061**, top-1 **0.902 → 0.922**. Still lossy vs W4A16.

**Merged** [`#243`](https://github.com/opengfx1030/vllm-rdna/pull/243) (30 Nov):
prefill-only W8A8 quality on top of `#237`. Defaults on the W8A8 path:
`VLLM_RDNA_W8A8_ROT=full` (HC-up `D*H64` + Householder; decode keeps the plain
weight) and `VLLM_RDNA_W8A8_EXCLUDE=lm_head` (keeps `ParallelLMHead` on exact
fp16 for `M≥64`). Optional `VLLM_RDNA_W8A8_SHIFT=/path/to/calib` after a
one-shot `VLLM_RDNA_W8A8_CALIB=capture:<dir>` boot. Author-host 16×2048 docs vs
exact FP16: KL **0.05686 → 0.03730** (zero-calib) / **0.03486** (shift). Recipe
`flashnext-w8a8-mtp4` sources `flashnext-w8a8-mtp2` with **MTP=4** and KV **4 GiB**.
Decode GEMV is unchanged. **Not** Hub. **Merged**
[`#267`](https://github.com/opengfx1030/vllm-rdna/pull/267) (6 Dec) is the
prefill-kernel follow-up (rebased `#250`); [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269)
(7 Dec) adds MixedStepController / adaptive MTP defaults on that recipe.

## INT4 KV cache (`int4_fp16_block`, HEAD)

Merged [`#138`](https://github.com/opengfx1030/vllm-rdna/pull/138) (25 Oct): opt-in
`--kv-cache-dtype int4_fp16_block` — packed INT4 payload + FP16 per-32-channel block scales
(plus a 4-bit zero-point in the low nibble of each scale word). The RDNA2 QSA path
**reads/writes natively** (dequant in registers into the same FP16 LDS tile). Backends that
cannot pack the record **refuse** the dtype up front. Default FP16 KV is unchanged.

**Not** in Hub `v0.31.0-extras`. MonoKernel + this dtype still **Needs verify**.
`#vllm-rdna` (21 Oct): maintainer priority for longer context is still restoring the
**INT8** KV HIP path ([draft `#71`](https://github.com/opengfx1030/vllm-rdna/pull/71)), not
replacing day-to-day FP16 with experimental packs.

**Merged** [`#226`](https://github.com/opengfx1030/vllm-rdna/pull/226) (27 Nov 09:48 UTC):
the writer now accepts QSA’s `BLNHC` / `slot_outer` layout (`[blocks][slots][side][heads][record]`).
Before that, warmup raised `cache records must not overlap` on Flash-Next QSA (reported on
**3× V620** `flashnext-pp3-mtp2`). Author-host **4×** `flashnext-mtp0`: KV **297,756 → 864,517**
tokens (**2.90×**), long-prose PPL **+0.396%**, passkey **3/3** at 32k/64k/128k. Default FP16
is unchanged. INT4 KV doubles QSA `block_size` to **2048**; with recipe `MAXBAT=2048` concurrent
prefills serialize. `#vllm-rdna` (27 Nov) community 3× PP3 boot before
the merge: ~**399k → 1.25M**, PPL **+0.2%**, decode **~−8%** — **Needs verify** vs the 4×
receipt.

**Merged** [`#238`](https://github.com/opengfx1030/vllm-rdna/pull/238) (29 Nov):
`int4_fp16_block` **v2** stores per-32-channel `half2(scale, min)` and applies a
Wave32 Randomized Hadamard Transform on Keys (`VLLM_RDNA_INT4_KV_RHT=1` default).
Author-host 4× `flashnext-w8a8-mtp2` vs exact FP16: doc PPL drift **+0.315% →
+0.105%**. Same PR adds `--kv-cache-dtype int8_fp16_block` (W8A8 `sdot4`):
**1.60×** KV vs FP16 on that receipt (**426,661** vs **266,945** tokens), 64k/1k
c=1 **~2921** PP / **~146** TG. Concurrent INT4 overlap on the v2 receipt used
**`MAXBAT=4096`** (the `#226` ≥2560 floor is no longer enough once `block_size`
is 2048). Default `auto` / FP16 unchanged. Still **not** Hub. Snapshot:
[Fork progress](fork-progress.md).

### QSA KV host streaming (`#254`, HEAD) {#qsa-kv-resident}

**Merged** [`#254`](https://github.com/opengfx1030/vllm-rdna/pull/254) (2 Dec):
opt-in **host-authoritative** QSA main K/V. Full history lives in pinned
device-mapped host RAM (shared `memfd` across replicated KV TP ranks) with a
fixed VRAM ring / 1-layer stage. **Default off.** Not a day-to-day recipe.

```sh
# additional-config (preferred) or env fallback
--additional-config '{"qsa_kv_resident_tokens": 32768}'
# VLLM_RDNA_QSA_KV_RESIDENT_TOKENS=32768
```

`0` = off. Optional keys: `qsa_kv_stage_max_tokens`, `qsa_kv_host_headroom_gb`
(default **8.0**), `qsa_kv_max_host_gb_per_rank`, `qsa_kv_share_replicated_host`
(default **true**). Author-host 4× `flashnext-mtp2` + `int4_fp16_block`: usable
KV **~3.93×** at 262k vs resident INT4. Median ITL **+0.6–2.4 ms**. Pair W8A8
serves with HEAD **after `#259`**. **Fork-source**. **Not** Hub. Sibling
[`#255`](https://github.com/opengfx1030/vllm-rdna/pull/255) is still **not** a
recipe. [`#257`](https://github.com/opengfx1030/vllm-rdna/pull/257) **merged**
4 Dec (FA split; not this KV path).

## LeapQuant (GDN recurrent state, HEAD `#168`) {#leapquant}

[LeapQuant](https://arxiv.org/abs/2609.38166) stores GDN / KDA **recurrent state** as an INT8
blob instead of FP32. Paper speedups are **NVIDIA**. Upstream RFC
[`vllm#64725`](https://github.com/vllm-project/vllm/issues/64725) is Triton / CUDA + MI355X —
**not** gfx1030 HIP, and MTP is a non-goal of that RFC.

Merged [`#168`](https://github.com/opengfx1030/vllm-rdna/pull/168) (14 Nov 2026) is the
**fork HIP** path: **lossy**, gfx10x only, no Triton. Default stays FP32 with
**1024**-token blocks. MTP2, MonoKernel, `FULL_AND_PIECEWISE`, and prefix caching
stay enabled. Recipe `flashnext-leapquant-mtp2` uses **512**-token blocks and
`--monokernel`. `#vllm-rdna` (14 Nov): the kernels are **RDNA2-shaped**, not a portable
MI300 / CUDA port. Upstream ReplaySSM GDN decode
([`vllm#62004`](https://github.com/vllm-project/vllm/pull/62004)) is **not** in this tree.

Merged [`#170`](https://github.com/opengfx1030/vllm-rdna/pull/170) (15 Nov) **replaces**
the `#168` env `VLLM_RDNA_GDN_LEAPQUANT` with `--replayssm-state-dtype leapquant`
(launcher `REPLAYSSM_STATE_DTYPE=leapquant`). There is **no alias**. The launcher
**exits** if the old env is still set. Opt-in page packing
`VLLM_RDNA_GDN_LEAPQUANT_PACK=1` **gains nothing** at the shipped **512**-token
block. KV capacity vs `#168` is unchanged on that recipe (**+2.44%** vs FP32
MTP-2, not a 2× KV win). Merged [`#172`](https://github.com/opengfx1030/vllm-rdna/pull/172)
(16 Nov): after `#170` + `#171` landed together, `import …gdn_attn` raised
`cannot import name 'leapquant_gdn_enabled'` and **no GDN model booted** (Flash-Next
and 27B / HI2). Pull HEAD **after `#172`**.

This is **not** fork INT4 KV (`int4_fp16_block`) and **not** INT8 decode shadows. **Not** in
Hub **`v0.31.0-extras`**. Day-to-day stays `flashnext-mtp2`. Serve line:
[LeapQuant](flash-next-serve.md#flash-next-leapquant).

`#general` (12–13 Nov) community TP4 overnight run (before `#168`) saw **almost no gain at
low concurrency** — that matches the PR matrix **1k c=1 −6.6%** TG aggregate. The same
matrix reports **32k/2048 c=8 +20%**, but that run changes **block size and admission
together** (FP32 preempted; LeapQuant did not). Owner accepted the 1k c=1 loss. KV capacity
**+2.44%** (266,945 → 273,456 tokens) — **not** a 2× KV win. **Fork-source**.

Use `RECIPE=flashnext-leapquant-mtp2` on HEAD after `#172`. Do **not** export
`VLLM_RDNA_GDN_LEAPQUANT`. Links: [resources](../meta/resources.md#upstream-projects).

## Intel AutoRound W4A16 (Flash-Next, `#vllm-rdna` Sep 2026)

Not in published `-extras` tags. Community + draft
[`opengfx1030/vllm-rdna#5`](https://github.com/opengfx1030/vllm-rdna/pull/5) are exercising Intel
**W4A16 AutoRound** Flash-Next:

| Checkpoint | Role |
|---|---|
| [`Intel/Qwen3.8-Flash-Next-W4A16-AutoRound`](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-AutoRound) | PR-validation checkpoint (W4A16 weights, FP16 serve path) |
| [`Intel/Qwen3.8-Flash-Next-W4A16-RTN-AutoRound`](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-RTN-AutoRound) | RTN sibling cited in `#vllm-rdna` (high publisher recovery %) |
| [`ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AWQ`](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AWQ) | `#vllm-rdna` Sep 25 — shorter-reasoning AWQ (`compressed-tensors`). [Swift notes](flash-next.md#swift-15-flash-next) |
| [`ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AutoRound`](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AutoRound) | Swift AutoRound sibling — **50-iter light** tune; not the Intel 200-iter pack. `#vllm-rdna` Sep 27: **looped badly** on one host — prefer the AWQ sibling first |

Community take: Intel AutoRound sits **between Unsloth Q5_XL and Q6_XL** on quality while the
weight pack is tens of GB smaller (~**75 GB**). That still wants **four 32 GB** cards plus a
large **CPU PLE / n-gram** table (embedded BF16 table is ~**95 GiB** — offload to RAM).

Do **not** assume the historical group-16 INT4 PLE **sidecar** matches published AutoRound benches
(those used BF16 PLE). Merged [`#49`](https://github.com/opengfx1030/vllm-rdna/pull/49) (11 Oct)
plus the v0.31.0 launcher (`PLE=int4|int4-disk`) is the current INT4 path. See
[overview](flash-next.md#intel-autoround-flash-next).

`#vllm-rdna` (12 Oct): latest `rdna_extras` can fail at construction on this Intel pack
(`NotImplementedError` / `INCConfig` for the unquantized PLE table). Upstream
[vLLM #59990](https://github.com/vllm-project/vllm/pull/59990) is merged; the gfx1030 cherry-pick
was still queued. [Troubleshooting](../troubleshooting/vllm-flash-next.md#autoround-ple-incconfig).

`#vllm-rdna` (Sep 20): merged [`opengfx1030/vllm-rdna#15`](https://github.com/opengfx1030/vllm-rdna/pull/15)
used this Intel AutoRound pack with the **unquantized / original BF16** PLE table (~**100 GB** class
in RAM), **not** `wtdcode` AWQ + `primitive-ai` PLE-quant. **INT8 decode shadows** remain
experimental — they are **excluded** from that merge (one host reported ~42 → ~55 t/s without MTP;
**Needs verify**, and quality loss was already seen on Sep 16).
