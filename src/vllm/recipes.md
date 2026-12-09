# vLLM recipes (pick a path)

> **WIP:** Stack picks and tok/s figures are **community-reported** (`#vllm-rdna`, Sep 2026). See
> [Verification status](../reference/verification.md#vllm-recipesmd). Prefer this page when you want
> “which image / which model / how many cards” — not a kernel deep-dive.

Discord keeps asking the same questions: which Docker stack, which Hugging Face weights, and whether
**1× V620** is enough. This page consolidates those answers. Details for env vars and CUDA graphs live
on [Configuration](configuration.md); fork history on [vLLM forks](fork.md).

## Which stack?

| Goal | Use | Image / repo |
|---|---|---|
| Day-to-day serving with RDNA HIP kernels | Hub **`-extras`** | [`blivioniag/vllm-rdna:v0.31.0-extras`](https://hub.docker.com/r/blivioniag/vllm-rdna) (same digest as `v0.31.0-extras-rocm7.14.0`) — [Onboard](onboarding.md) / [Running](running.md). `#announcements` (11 Oct 2026). Older `v0.27.1-extras*` / `v0.28.0-extras*` stay on Hub for A/B. |
| Latest Flash-Next / kernels newer than the bake | Host **venv** **or** Hub 0.31 | Clone [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) (`rdna_extras` = v0.31.0) + [Host venv](host-venv.md), then [`tools/rdna/serve_rdna.sh`](serve-scripts.md). The 0.31 Hub tag already served Flash-Next MTP-2 (BF16 + INT4-disk) — [Onboard](onboarding.md#flash-next-in-docker-4-v620). |
| Tuned **27B / 122B** presets, host needs only `amdgpu` + Docker | Recipe book container | [`ghcr.io/leapdragon/vllm-rdna2-recipe:0.27.1-rocm7.2.3-gfx1030`](https://github.com/leapdragon/vllm-rdna2-recipe) (`preset:…`) — mirror [`opengfx1030/vllm-rdna2-recipe`](https://github.com/opengfx1030/vllm-rdna2-recipe) |
| **Qwen3.8 Flash-Next** on **4×** V620 | Hub 0.31 **or** host venv + launcher | [`tools/rdna/serve_rdna.sh`](serve-scripts.md) `RECIPE=flashnext-mtp2` (or `flashnext` / `flashnext-mtp0`). HEAD also has `flashnext-dflash2` (`#132`), opt-in `flashnext-leapquant-mtp2` (`#168`/`#170`, after `#172`), `flashnext-gguf-mtp0` (`#169`/`#189`, UD-Q4_K_XL, MTP=0), `flashnext-fitq-mtp0` (`#261`, FITQ v1, MTP=0), and `flashnext-fitq-dflash2` (`#263`) — MTP-2 AWQ is still the daily path. Default branch is [`rdna_extras`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extras) (HEAD **v0.34.0**; Hub bake **0.31.0**). Docker: `blivioniag/vllm-rdna:v0.31.0-extras` — [overview](flash-next.md#qwen38-flash-next-on-vllm) |
| **Qwen4-35B-A3B** | Host **venv** (HEAD) | [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec): stock BF16 `RECIPE=qwen4-35b-mtp2` / `qwen4-35b-mtp0` on **4×**. [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) / [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268): HI2 v5 `qwen4-35b-hi2-tp1` (**1×**) / `-tp2` (**2×**). [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec): same recipes serve HI2 v6. **Not** Hub. Not a Flash-Next replacement. — [Qwen4](qwen4.md) |

`#vllm-rdna` (Sep 2026): the recipe repo is treated as a **parts pile** (compose/env/patches against
pristine vLLM 0.27.1). New Flash-Next work lives on **`opengfx1030/vllm-rdna` `rdna_extras`** (Sep
14–15 cherry-picks); `vllm-rdna2-qwen` is the older published container. Official kernel
development is the same org extras repo — Hub `-extras` tags may lag HEAD until bake retargets.

**Do not mix** host ROCm userspace into the recipe container — the image carries its own stack.
Mounting host ROCm into it is a common break (recipe `TROUBLESHOOTING.md`).

## Pick by card count

| Cards | Community starting point (`#vllm-rdna`) |
|---|---|
| **1× V620 (32 GB)** | Prefer **MoE** (e.g. Qwen3.6 **35B-A3B**, Ornith-class, **Inkling-2-Mini**) over dense 27B when prefill matters. Dense **Qwen3.8-27B AWQ** works for day-to-day chat; expect weaker PP than MoE. HEAD `RECIPE=inkling2-mini-tp1` serves native NVFP4/MXFP8 on one card — [Inkling](inkling.md). HEAD after [`#240`](https://github.com/opengfx1030/vllm-rdna/pull/240) (29 Nov): HI2 pack `inkling2-hi2-tp1` ([`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw)). HEAD after [`#231`](https://github.com/opengfx1030/vllm-rdna/pull/231): opt-in `27b-awq-tp1-rust` / `27b-hi2-tp1-rust`. HEAD after [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec): **Qwen4** HI2 v5 `RECIPE=qwen4-35b-hi2-tp1` ([`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw)). HEAD after [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270): same recipe + v6 pack [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw) — [Qwen4 HI2](qwen4.md#hi2-v5). **16 GB** Navi 21: `inkling2-mini-tp1-offload` (`#211`). **Not** Hub. **Flash-Next is not a 1-card path** without heavy CPU/DRAM offload (weights ~60+ GB class + PLE). **GLM-5.3-Flash** is an **8×** community path, not 1-card even with 256 GB host RAM — [GLM-5.3-Flash](#glm-53-flash). |
| **2× V620** | Recipe **TP=2** presets for 27B GPTQ / AWQ / MixedInt4, or Hub `-extras` / a [host-venv](host-venv.md) clone with `--tensor-parallel-size 2`. HEAD after [`#171`](https://github.com/opengfx1030/vllm-rdna/pull/171) (15 Nov): **HI2** `RECIPE=27b-hi2-tp2` / `27b-hi2-tp2-mtp2` for [`BlivionIaG/Qwen3.8-27B-HI2-3.0bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-27B-HI2-3.0bpw). HEAD after [`#231`](https://github.com/opengfx1030/vllm-rdna/pull/231) (28 Nov): AWQ TP=2 `27b-awq-tp2-w8a8` / `27b-awq-tp2-rust`. HEAD after [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268): Qwen4 HI2 `RECIPE=qwen4-35b-hi2-tp2`. HEAD after [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270): same recipe serves the v6 pack. **Not** Hub. — [serve scripts](serve-scripts.md). `#benchmarks` (20 Nov): a second 2× host booted that recipe — [community table](#community-2x-hi2-tp2). `#vllm-rdna` (Sep 26): one host built `vllm-rdna` from source and served **cyankiwi 27B AWQ-INT4** TP=2 — [community table](#host-venv-tp2-qwen38-27b-awq). `#vllm-rdna` (Oct 6): **Qwen3.8-27B fp16** TP=2 + MTP **~40–48 t/s** single-stream; a **Swift 1.5** 27B tune on the same layout **~48 t/s** single / **~70 t/s** across two instances — **not** Flash-Next. `#vllm-rdna` (5 Nov): with only **~16 GB** host RAM, community still pointed at **Qwen3.8 27B**, not Flash-Next (PLE + experts want tens of GB DRAM). **Flash-Next** on 2 cards still needs host RAM for experts: HEAD after [`#146`](https://github.com/opengfx1030/vllm-rdna/pull/146) (28 Oct) has `tools/rdna/mono/serve_offload.sh` — [2× offload](flash-next-serve.md#flash-next-2x-moe-offload). HEAD after [`#244`](https://github.com/opengfx1030/vllm-rdna/pull/244) / [`#247`](https://github.com/opengfx1030/vllm-rdna/pull/247) (29–30 Nov) also has `RECIPE=flashnext-tp2-w8a8-offload-rust` (W8A8 + Rust frontend + W4A8 ping-pong; keep `MAXBAT=4096`) — **Needs verify**. llama.cpp RAM/MoE offload remains the non-HEAD path (`#vllm-rdna` Sep 14) — [llama.cpp 2×](../llama-cpp/rdna2-speculative.md#flash-next-2x-iq4). |
| **3× V620** | vLLM **tensor parallel needs an even world size**. Use **pipeline parallel 3** (`PP=3`, `TP=1`). Current `rdna_extras` HEAD: `RECIPE=flashnext-pp3` / `flashnext-pp3-mtp2` — [PP3 recipes](./flash-next-serve.md#flash-next-3x-pp3). `#vllm-rdna` (6 Dec): `flashnext-w8a8-mtp2` / `flashnext-w8a8-mtp4` / `flashnext-tp4-w8a8-rust` are **TP=4** env files, not a 3-card path. Hub **`v0.31.0-extras`** (11 Oct) **lags** those recipes. Pull HEAD **after [`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225)** (27 Nov) or `flashnext-pp3-mtp2` dies on the last stage — [PP3 0.34](../troubleshooting/vllm-flash-next.md#flash-next-pp3-mtp-034). `#vllm-rdna` (16 Nov): PP3 **not recently re-tested**; prefer GHCR `nightly-rocm7.14.0` after `#225`. Older pins corrupted PP3 output — [corruption](../troubleshooting/vllm-flash-next.md#flash-next-pp3-output-corruption). Pin `b33f9b6` (Sep 19) boots graphs but dies on small captured prefill — [KeyError](../troubleshooting/vllm-flash-next.md#flash-next-pp3-graph-keyerror). llama.cpp can still report TP across three cards (TP3 has [crash notes](../llama-cpp/rdna2-serving.md#notable-limits)). |
| **4× V620** | Best vLLM path for **Flash-Next** is still **TP=4**. Prefer **latest `rdna_extras`** with merged [`vllm-rdna#17`](https://github.com/opengfx1030/vllm-rdna/pull/17) (23 Sep) — [fast stack](./flash-next-serve.md#flash-next-4x-pr17). HEAD after [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) / [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258) (2–3 Dec): **Hy4-flash** HI2 is `RECIPE=hy4-flash-hi2-tp4-rust` — [Hy4-flash](hy4-flash.md). HEAD after [`#261`](https://github.com/opengfx1030/vllm-rdna/pull/261) / [`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263) (3 Dec): Flash-Next **FITQ** is `RECIPE=flashnext-fitq-mtp0` (DFlash2 sibling `flashnext-fitq-dflash2`) — [FITQ](flash-next-serve.md#flash-next-fitq). HEAD after [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec): **Qwen4-35B-A3B** stock BF16 is `RECIPE=qwen4-35b-mtp2` / `qwen4-35b-mtp0` — [Qwen4](qwen4.md). HEAD after [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268): 1×/2× HI2 is `qwen4-35b-hi2-tp1` / `-tp2`. HEAD after [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269): W8A8 MTP4 is `RECIPE=flashnext-w8a8-mtp4` (prefill `#267` + mixed-step). **Not** Hub; none of these replace Flash-Next MTP-2. `#vllm-rdna` (Sep 19): **PP=4** can look great on 32k prefill then **tank decode**. `#vllm-rdna` (Sep 21): `#15`-only public merge reproduced **~1.1–1.45k** PP. Prefer TP4 over PP4. Hub **`v0.31.0-extras`** is the current extras bake. **Needs verify** on a second host. Same **gfx1030** class: `#benchmarks` (Oct 10) **4× W6800X Duo**, vLLM **0.30.0** TP4, Qwen3.8-27B **fp16**, ALU **0.9.4**, **MTP-2** — [community table](../troubleshooting/vllm.md#w6800x-duo-alu-093). Not a V620 serve line. |
| **6× V620** | Flash-Next **minimum is 3** cards. `#vllm-rdna` (Sep 24): start with **`PP=3` + `TP=2`** or **`PP=6`**; keep **TP power-of-2** (avoid `PP=2` + `TP=3` as the first try). Clone HEAD + [host venv](host-venv.md) — Hub tags lag. Disagg prefill/decode across switches is open [`#23`](https://github.com/opengfx1030/vllm-rdna/pull/23) (**Needs verify**). |
| **8× V620** | Not a day-to-day Flash-Next recipe. HEAD now ships `flashnext-tp8-mtp2` and `flashnext-tp4pp2-mtp2` (`PP_PARTITION=24,24`) — replace the host-specific `PCI_BUSES` list; **not** Hub. Inkling HI2 on 8 cards: `RECIPE=inkling2-hi2-tp8-rust` ([`#248`](https://github.com/opengfx1030/vllm-rdna/pull/248) / [`#249`](https://github.com/opengfx1030/vllm-rdna/pull/249), 30 Nov) — **not** Hub. [Inkling HI2](inkling.md#hi2-35bpw). `#vllm-rdna` (15 Nov) community production snapshot: **TP=4 × PP=2 (26,22)**, Flash-Next AWQ-W4A16, MTP=2, **MAXBAT=2048**, KV **15 GiB**, **150 W / 1900 MHz**, ECC off — **Community**, not those recipe files. `#vllm-rdna` (Sep 30): community **GLM-5.3-Flash** AWQ on a **local vLLM 0.30 fork**, **TP=8**, **P2P off**, **150 W** — [GLM-5.3-Flash](#glm-53-flash). `#general` / `#vllm-rdna` (4–8 Nov): community **QFN** on dual **PLX88096** is still **Needs verify** — `PLE=int4-disk` on ~128 GB hosts, `--language-model-only`, TP inside one switch, per-switch PSU. **175 W** was the first dual-PX1600 cap; two hosts then stayed up on **TP8** and **TP=4,PP=2** at **~120 W / ~1900 MHz**. Skip `--enable-eplb` with 64 redundant experts (community **~200–250k** KV tax); **8** and **32** replicas also did not pay for the lost KV (`#vllm-rdna` 9 Nov). Same host (10 Nov): after a long EPLB soak, freezing experts in place (no live EPLB) reclaimed KV; linear layout stayed ~**20–25%** imbalanced. `#vllm-rdna` (12 Nov): **400B** traces still ~**22%** linear rank delta (drafter ~**27%**); a local rebalance evened per-card power — **Needs verify**, not a serve flag. Community A/B (6 Nov): **TP8** is expected to win **decode**; **TP=4,PP=2** looked better on **prefill**. Day-to-day org extras are Hub **`v0.31.0-extras`** (11 Oct); the GLM serve was still a **local 0.30 fork**, not Hub. |

Also see [What fits well on V620](../choose-a-stack.md#what-fits-well-on-v620).

`#vllm-rdna` (Oct 8), for llama.cpp migrants: **`--pipeline-parallel-size N`** is the vLLM analogue
of llama.cpp **layer split** (`-sm layer`); **`--tensor-parallel-size N`** is the analogue of
**tensor split** (`-sm row` / `-ts`). vLLM can **combine** them (example: **TP=2 + PP=2** on four
cards). Prefer **power-of-2 TP**. Flash-Next on four cards still wants **TP=4**, not PP=4
(PP=4 can look great on long prefill then **tank decode** — table above).

### 8× Flash-Next community production {#community-8x-flashnext}

HEAD recipes `flashnext-tp4pp2-mtp2` (`PP_PARTITION=24,24`, KV **13 GiB**) and
`flashnext-tp8-mtp2` exist — replace the host-specific `PCI_BUSES` list; **not** Hub.
`#benchmarks` (22 Nov, recorded 13 Nov UTC, **Community**): an **8× V620** dual-**PLX88096**
host (Tyan S8030 / EPYC 7532 class) posted a live Flash-Next AWQ-W4A16 **TP=4 × PP=2
(26,22)** snapshot — MTP=2, **MAXBAT=2048**, KV **15 GiB**, dense INT8 **on**,
**150 W / 1900 MHz**, ECC off. That partition and KV size are **not** the in-tree
`24,24` / 13 GiB file. Same-host 15 Nov config note:
[8× TP vs PP](../troubleshooting/vllm-flash-next.md#flash-next-8x-tp-vs-pp).

Cold TTFT / prefill (vs that host’s earlier baseline 02):

| Cell | TTFT | Prefill | Decode / req |
|---|---:|---:|---:|
| 2k c=1 | 0.613 s | 3188 tok/s | 138.6 |
| 8k c=1 | 1.876 s | 4032 tok/s | 129.2 |
| 16k c=1 | 3.260 s | 4614 tok/s | 130.4 |

Aggregate decode: **c=1 117.9** / **c=4 185.0** / **c=8 335.3** tok/s. MTP accept
length **2.31–2.78**. Agentic c=1 **73.8** tok/s agg (3/3 tool calls); c=4 **165.1**
(12/12); 8-session harness c=8 **346.5** tok/s agg. Vision sanity passed. **Needs
verify** on a second 8× host. Do not copy PCI bus lists or systemd unit names from
Discord.

`#forum` (29 Nov, **Community**): the same host class re-ran that layout after
HEAD `#237`/`#238`/`#239` (tree `a63a6b0010` → `8d596b073f`). Extra knobs vs the
13 Nov snapshot: asymmetric W8A8 prefill + dense INT8-only shadows,
`CAUSAL_CONV1D_RDNA2_*=0` (Triton conv1d), AR caps **256** KiB, `SMALLM=4M`,
`HWQ=4`. VRAM used **25.8 / 26.9** GiB (about **−1.5 GiB/GPU**). **Needs verify**
on a second 8× host.

| Cell | Pre-29 Nov | Post-29 Nov tuned |
|---|---:|---:|
| Cold TTFT 2k c=1 | 0.614 s | 0.477–0.482 s |
| Cold TTFT 16k c=1 | 3.264 s | 2.387–2.398 s (~6300 tok/s) |
| Prefill ~10.8k c=1 / c=4 | 3002 / 3653 | 3786 / 4830 tok/s |
| Prefill ~43.1k c=1 / c=4 | 4225 / 4235 | 5636 / 5835 tok/s |
| Decode c=1 req / agg | 120.7 / 100.8 | 127–136 / 116.9 |
| Decode c=8 agg | 322.7 | 361–367 |

Do not treat those tok/s as wiki-tested, and do not copy `PCI_BUSES`.

### Gemma 4 note

Community reports **Gemma 4 ~26B** still fails or is unfinished on current gfx1030 vLLM paths
(`#vllm-rdna`, Sep 13 2026). Prefer Qwen / Ornith until someone posts a working recipe.

## Model cheat sheet

| Model | Cards | Stack | Notes |
|---|---|---|---|
| [`thinkingmachines/Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | **1–4×** | `rdna_extras` HEAD `RECIPE=inkling2-mini-tp1` (or `-tp1-dspark` / `-tp1-offload` / `-tp2` / `-tp4`) | Merged `#195`–`#216` (22–25 Nov). Native NVFP4/MXFP8 HIP. **Not** Hub. `#general` (23–24 Nov): **not** a 4-card Flash-Next replacement; W4A16 quality is behind QFN. [Inkling](inkling.md). |
| [`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw) | **1–2×** (HEAD also **8×**) | HEAD `RECIPE=inkling2-hi2-tp1` (or `-tp1-dspark` / `-tp2`; Rust siblings `#242` are text-only). **8×:** `inkling2-hi2-tp8-rust` (`#248`/`#249`) | Merged `#240`/`#242` (29 Nov); TP=8 `#248` (30 Nov). HI2 v4.1 MoE. **Not** Hub. [Inkling HI2](inkling.md#hi2-35bpw). |
| [`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw) | **4×** | HEAD `RECIPE=hy4-flash-hi2-tp4-rust` | Merged [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) (2 Dec) + prefill [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258) (3 Dec). `#vllm-rdna` (3 Dec): community TP=4 serve **runs**. **Not** Hub. **Not** a Flash-Next replacement. Tok/s **Fork-source** on the author host / Discord **Needs verify**. [Hy4-flash](hy4-flash.md). |
| [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) | **4×** | HEAD `RECIPE=qwen4-35b-mtp2` / `qwen4-35b-mtp0` | Merged [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec). Stock BF16 as FP16. **Not** Hub. [Qwen4](qwen4.md). |
| [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw) | **1–2×** | HEAD `RECIPE=qwen4-35b-hi2-tp1` / `-tp2` | Merged [`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) / [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) (5 Dec); codebook [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec). HI2 v5.0, vision-on. **Not** Hub. `#vllm-rdna` 5–7 Dec. [Qwen4 HI2](qwen4.md#hi2-v5). |
| [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw) | **1–2×** | HEAD `RECIPE=qwen4-35b-hi2-tp1` / `-tp2` (auto-dispatch) | Merged [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec). HI2 v6.0 `u24_trellis`. **Not** Hub. hix2 does not load this pack. `#vllm-rdna` 8–9 Dec. [Qwen4 HI2 v6](qwen4.md#hi2-v6). |
| [`cyankiwi/Qwen3.8-27B-AWQ-INT4`](https://huggingface.co/cyankiwi/Qwen3.8-27B-AWQ-INT4) | 1–4× | Hub `-extras` or recipe preset | Current day-to-day **27B** pick in `#vllm-rdna` (Sep 13 2026). compressed-tensors AWQ. |
| [`BlivionIaG/Qwen3.8-27B-HI2-3.0bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-27B-HI2-3.0bpw) | **2×** | `rdna_extras` HEAD `RECIPE=27b-hi2-tp2` | Merged `#171` (15 Nov). **Not** Hub. Second-host `#benchmarks` (20 Nov) — [community table](#community-2x-hi2-tp2). |
| [`btbtyler09/Qwen3.8-27B-GPTQ-4bit`](https://huggingface.co/btbtyler09/Qwen3.8-27B-GPTQ-4bit) | 2×+ | Recipe `preset:qwen38-27b-gptq` or Hub `-extras` | Recipe **reference** preset; native GPTQ → `RDNA2W4A16` on `-extras`. |
| [`Pilcothink/Qwen3.8-27B-MixedInt4-AutoRound`](https://huggingface.co/Pilcothink/Qwen3.8-27B-MixedInt4-AutoRound) | 2× | Recipe builds/ | AutoRound MixedInt4 sibling in the recipe book. |
| [`Intel/Qwen3.5-122B-A10B-int4-AutoRound`](https://huggingface.co/Intel/Qwen3.5-122B-A10B-int4-AutoRound) | 3–4× | Recipe builds/ (not a one-line preset) | MoE 122B — needs recipe wrapper / weight prep; see build `BUILD.md`. |
| Qwen3.6 **35B-A3B** (FP16 / community quants) | 1–4× | Hub `-extras` | MoE sweet spot; MTP helps **c=1**, hurts high concurrency — [Quantization](quantization.md#mtp-speculative-decoding). |
| [`wtdcode/Qwen3.8-Flash-Next-AWQ-W4A16`](https://huggingface.co/wtdcode/Qwen3.8-Flash-Next-AWQ-W4A16) + [`primitive-ai/Qwen3.8-Flash-Next-PLE-quant`](https://huggingface.co/primitive-ai/Qwen3.8-Flash-Next-PLE-quant) | **4×** | Flash-Next fork | Production Flash-Next weights + PLE sidecar in `#vllm-rdna`. |
| [`unsloth/Qwen3.8-Flash-Next-GGUF`](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF) `UD-Q4_K_XL/` | **4×** | `rdna_extras` HEAD `RECIPE=flashnext-gguf-mtp0` | Merged `#169`/`#189` (16 Nov). MTP=0, text only. Needs the gfx1030 plugin fork. **Not** Hub. [GGUF](flash-next-serve.md#flash-next-gguf). |
| [`Intel/Qwen3.8-Flash-Next-W4A16-AutoRound`](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-AutoRound) | **4×** | `rdna_extras` HEAD (QSA `#15`) / draft `#5` | W4A16 + original BF16 CPU PLE. QSA live-context merge: [overview](flash-next.md#intel-autoround-flash-next). Not Hub `-extras`. |
| [`cyankiwi/Qwen3.8-Flash-Next-AWQ-INT4`](https://huggingface.co/cyankiwi/Qwen3.8-Flash-Next-AWQ-INT4) | **4×** | Experimental | `#vllm-rdna` (Oct 11): **incoherent** output on one 4× host — prefer `wtdcode` AWQ-W4A16 + primitive-ai PLE. |
| [`ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AWQ`](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AWQ) | **3–4×** | `rdna_extras` HEAD / host venv | `#vllm-rdna` Sep 25–26 — shorter-reasoning AWQ. 3× community **~1300 PP / ~45 TG**. Two-card fit unconfirmed. [Swift](flash-next.md#swift-15-flash-next). |
| [`wtdcode/GLM-5.3-Flash-AWQ-W4A16`](https://huggingface.co/wtdcode/GLM-5.3-Flash-AWQ-W4A16) | **8×** | Local vLLM **0.30** fork (not Hub / not `rdna_extras` HEAD) | `#vllm-rdna` Sep 30 — TP=8, MTP-2, P2P off. [Notes](#glm-53-flash). |

Small-VRAM experiment: Ornith **9B** EXL3 (~6.8 GB) vs AWQ (~9 GB) — **experimental**, not in published
`-extras` tags yet. See [Quantization](quantization.md#experimental-exl3-and-quark-vllm-rdna-sep-2026).

---

## Path A — Hub `-extras` (recommended default)

```bash
docker pull docker.io/blivioniag/vllm-rdna:v0.31.0-extras

docker run -it --rm \
  --device /dev/kfd --device /dev/dri \
  --group-add video --group-add render \
  --security-opt seccomp=unconfined \
  --ipc host \
  -p 8000:8000 \
  -v "$HOME/.cache/huggingface:/root/.cache/huggingface" \
  docker.io/blivioniag/vllm-rdna:v0.31.0-extras \
  vllm serve cyankiwi/Qwen3.8-27B-AWQ-INT4 \
    --dtype float16 \
    --max-model-len 8192 \
    --language-model-only --skip-mm-profiling --trust-remote-code
```

Short V620 walkthrough: [Onboard on V620](onboarding.md).

- Add `--tensor-parallel-size N` for multi-GPU. Enable [PCIe P2P](../tuning/p2p.md) when possible.
- Prefer `--dtype float16`. Mount Triton / torch-compile caches for faster restarts —
  [Configuration](configuration.md#cache-volumes-first-boot-is-slow).
- Force the native W4A16 path when needed:
  `VLLM_DISABLED_KERNELS=ExllamaLinearKernel,TritonW4A16LinearKernel` — confirm
  `Using RDNA2W4A16LinearKernel` in logs.

Full env block and Compose (GPTQ + MTP): [Configuration](configuration.md).

### Hub `-extras` TP4 Qwen3.8-27B AWQ {#hub--extras-tp4-qwen38-27b-awq}

Sanitized from a `#vllm-rdna` (Aug 31 2026) bench recipe on **4× V620** with working P2P / custom
all-reduce. Drop the custom-AR block if P2P is broken on your board — use
`VLLM_DISABLE_CUSTOM_ALL_REDUCE=1` instead ([Configuration](configuration.md#custom-all-reduce--p2p-two-community-stacks)).

```bash
export VLLM_USE_V2_MODEL_RUNNER=1
export VLLM_ROCM_USE_AITER=0
export VLLM_ROCM_USE_AITER_MOE=0
export FLASH_ATTENTION_TRITON_AMD_ENABLE=TRUE
export VLLM_RDNA_FORCE_FP16=1
export VLLM_USE_RDNA2_FA=1
export TORCH_BLAS_PREFER_HIPBLASLT=0
export PYTORCH_TUNABLEOP_ENABLED=1
export PYTORCH_TUNABLEOP_HIPBLASLT_ENABLED=0
export VLLM_WORKER_MULTIPROC_METHOD=spawn
export VLLM_BATCH_INVARIANT=0
export GPU_MAX_HW_QUEUES=2

# Only when GPU↔GPU P2P works:
export VLLM_FORCE_CUSTOM_ALL_REDUCE=1
export NCCL_P2P_LEVEL=pix
export RCCL_P2P_NET_DISABLE=1
export RCCL_P2P_BATCH_ENABLE=1
export NCCL_PROTO=Simple
export RCCL_MSCCL_ENABLE=0

cd /tmp   # avoid sys.path collisions with a local vllm checkout
vllm serve cyankiwi/Qwen3.8-27B-AWQ-INT4 \
  --port 8000 \
  --tensor-parallel-size 4 \
  --max-model-len 20480 \
  --max-num-seqs 8 \
  --gpu-memory-utilization 0.88 \
  --dtype float16 \
  --language-model-only --skip-mm-profiling --trust-remote-code \
  --enable-prefix-caching --enable-chunked-prefill \
  --compilation-config '{"cudagraph_mode": "FULL_AND_PIECEWISE", "compile_ranges_endpoints": []}'
```

### Host-venv TP=2 Qwen3.8-27B AWQ (community, Sep 26) {#host-venv-tp2-qwen38-27b-awq}

`#vllm-rdna` (Sep 26): one host **cloned `opengfx1030/vllm-rdna` and built from source** (not a Hub
tag), then served **cyankiwi** AWQ-INT4 at **TP=2**. Same short test on both models; answers
coherent, no NaNs. **Community / Needs verify.**

| | Qwen3-14B, TP=2 | Qwen3.8-27B, TP=2 |
|---|---|---|
| Weights per GPU | 4.69 GiB | 9.73 GiB |
| KV cache (logged) | 266k tokens (4k context) | 159k tokens (32k context) |
| Engine start | 39 s | 425 s (**first run only**) |
| 4 prompts at once | 88.3 tok/s | 46.9 tok/s |
| One prompt, decode | 59.5 tok/s | 29.5 tok/s |

Day-to-day 27B on **4 cards** still uses the [TP4 block](#hub--extras-tp4-qwen38-27b-awq) or a
recipe preset. This table is only the **two-card / source-build** snapshot.

`#vllm-rdna` (Oct 6): a different 2× host ran **unquantized fp16** Qwen3.8-27B at **TP=2** with
**MTP** and reported **~40–48 t/s** single-stream. A shorter-reasoning **Swift 1.5** 27B (not the
[Flash-Next Swift packs](flash-next.md#swift-15-flash-next)) on the same card count was **~48 t/s**
single-stream and **~70 t/s** across two instances. **Community / Needs verify.** Concurrency
notes for wvSplitK vs stacked LLMM1: [troubleshooting](../troubleshooting/vllm.md#wvsplitk-concurrency).

### Community 2× HI2 TP=2 (`#benchmarks`, 20 Nov) {#community-2x-hi2-tp2}

`#benchmarks` (20 Nov): a **Haswell-era X99** host served
[`BlivionIaG/Qwen3.8-27B-HI2-3.0bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-27B-HI2-3.0bpw)
with HEAD recipe **`27b-hi2-tp2`** (MTP=0) via `tools/rdna/port_v031/serve_validate.sh`,
**MAXLEN=32768**, **MAXBAT=256**. **2× V620**, Ubuntu 24.04, kernel **7.0.0-34-generic**,
**ROCm 7.2.4** (HIP 7.2 / torch 2.14.1+rocm7.2 / Triton 3.8.0), PCIe **3.0** x8+x16,
`rdna_extras` pin `1e1cac5340`. **Community / Needs verify.** This is **not** the `#171`
author-host 7.14 scoreboard — decode at 1k c=1 is close; **prefill and TTFT are slower**.
Prefer **ROCm 7.2.0 or 7.14.0** for TP
([pin](../setup/installing-rocm.md#multi-gpu-pin-rocm-720-or-7140)). Do not copy that
host’s env paste as a recipe (`VLLM_USE_BREAKABLE_CUDAGRAPH=1` is a Flash-Next anti-pattern
and may not belong on HI2 either — use `PRINT=1` on `serve_rdna.sh`).

| Cell | Community PP / TG (tok/s) | TTFT | `#171` MTP=0 ballpark (author-host) |
|---|---|---|---|
| 1k × 512, c=1 | **463** / **44.1** (agg 37.1) | 2.21 s | PP ~737 / decode ~45.2 / TTFT ~1.39 s |
| 1k × 512, c=8 | **179** / **16.2** (agg **110**) | 5.73 s | output ~135–148 tok/s |
| 16k × 1k, c=1 | **441** / **32.9** (agg 15.0) | 37.2 s | PP ~720 / decode ~34.9 / TTFT ~22.8 s |
| 16k × 1k, c=8 | **209** / **3.94** (agg 24.0) | 78.4 s | output ~29–35 tok/s |

Community probes on that boot: prefix-cache TTFT **2.0×** (4.28 s → 2.12 s), concurrency
determinism **45/48** bit-identical (0 failures), **0** amdgpu faults. A 261-token PPL of
**5.73** is a **different probe** than `#171` long-context PPL **~3.66** — not a quality
retraction. Pack author: a same-size quality pass is still in flight.

Day-to-day HI2 path is still clone HEAD + [`serve_rdna.sh`](serve-scripts.md)
`RECIPE=27b-hi2-tp2`. **Not** Hub.

---

## Path B — Recipe container (27B / 122B presets)

Fastest path when you want the recipe book's measured knobs without installing ROCm on the host:

```bash
IMG=ghcr.io/leapdragon/vllm-rdna2-recipe:0.27.1-rocm7.2.3-gfx1030
docker pull "$IMG"
docker run --rm "$IMG" list-presets

docker run -d --name vllm-rdna2 --network=host \
  --device /dev/kfd --device /dev/dri \
  --group-add "$(getent group render | cut -d: -f3)" \
  --group-add "$(getent group video | cut -d: -f3)" \
  --ipc=host --ulimit memlock=-1 --security-opt seccomp=unconfined \
  -e ROCR_VISIBLE_DEVICES=0,1 \
  -v "$HOME/.cache/huggingface:/root/.cache/huggingface" \
  "$IMG" preset:qwen38-27b-gptq
```

| Knob | Meaning |
|---|---|
| `preset:qwen38-27b-gptq` | Reference GPTQ 27B (TP=2). AWQ / MixedInt4 siblings are also presets. |
| `ROCR_VISIBLE_DEVICES` | Exactly **two** indices for TP=2 presets. |
| `MTP=0..3` | Speculative depth (default 2 in the recipe image). |
| `list-presets` / `DRYRUN=1` | Enumerate presets or print the resolved `vllm serve` line. |

First boot cold-compiles for **~10–15 minutes**; mount `/compile-cache` and Triton caches for ~3 min
warm boots — see the recipe [`containers/README.md`](https://github.com/leapdragon/vllm-rdna2-recipe/blob/main/containers/README.md).
Community ballpark on **2× V620**: ~40–49 tok/s decode when TunableOp rows are seeded; ~27 t/s flat if
they are missing (recipe troubleshooting).

122B builds need the repo wrapper / one-time weight prep — not a bare `preset:` one-liner.

---

## Path C — Flash-Next

Flash-Next (Qwen3.8, PLE sidecar, 3×/4× V620 serve lines, AutoRound, DeepSeek-V4) lives on
[Flash-Next](./flash-next.md). This page stays the picker for Hub `-extras` and the recipe-container presets.

## GLM-5.3-Flash (community, Needs verify) {#glm-53-flash}

`#vllm-rdna` (Sep 30): a community **8× V620** host served public
[`wtdcode/GLM-5.3-Flash-AWQ-W4A16`](https://huggingface.co/wtdcode/GLM-5.3-Flash-AWQ-W4A16)
(AWQ W4A16 of [`zai-org/GLM-5.3-Flash`](https://huggingface.co/zai-org/GLM-5.3-Flash); routed
experts INT4, attention / vision / MTP left BF16) on a **local vLLM 0.30 fork**. **TP=8**,
**MTP-2**, **P2P off** (PLX), **150 W** caps, dual-socket Broadwell-EP class. This is **not**
Hub `-extras` and **not** `rdna_extras` HEAD.

Org draft [`opengfx1030/vllm-rdna#2`](https://github.com/opengfx1030/vllm-rdna/pull/2) is a
**runtime-unverified** Glm5Next load path on a **side branch** (`later/glm53-flash-awq`); HIP
gates default **off**. `#vllm-rdna` (Sep 30): at that time day-to-day extras were still
**0.28** and the maintainer **paused** the 0.30 rebase, inviting a PR of the community 0.30
work. `#announcements` (11 Oct 2026): day-to-day is now Hub **`v0.31.0-extras`** — re-check
GLM on that line before treating the Sep 30 pause as current. V2 model runner **can** work on
the local-fork line.

Community snapshot (one host — **Needs verify**):

| Metric | Before local-fork work | After |
|---|---|---|
| Decode | ~2.2 t/s | **~32 t/s** |
| Prefill | ~50 t/s | **~320–500 t/s** (others called this **low** vs Flash-Next; hoped **~1000**) |
| Context | — | **262k** with vision; needle tests to **180k** |
| Reliability | — | 377 agent requests at 40–125k tokens: 0 failures / 0 GPU faults; 5–8 s TTFT with prefix cache |

gfx1030-relevant lessons (do **not** treat the unpublished kernel list as a Hub recipe):

- Serve **`--dtype float16`**, not bf16 — no bf16 hardware. Same quality; community **+68%**
  decode on this host.
- **Vision:** MIOpen compiled the downsample conv **per image size** (3–4 min; killed the
  engine once). Community used **conv-as-matmul** (158 s → 4 ms). Separate from the Flash-Next
  `max_pixels` OOM — [troubleshooting](../troubleshooting/vllm.md#glm-vision-miopen-compile).
- Indexer / tiled-fp8 / fused mHC / skinny-int4 MoE work lived on the **local fork**.

Not a drop-in for 4× Flash-Next hosts. `#general` (25 Oct): **1× V620 + host-RAM offload**
is also a poor fit. Community Maya snapshot ~**200** PP / ~**13** TG on one host (**Needs
verify**, not recently rechecked). Public **18B active** implies a theoretical decode
ceiling around **30 t/s** before MTP if experts stayed on-GPU; real offload will not get
close.

## Related

- [Serve scripts](./serve-scripts.md) — in-tree `serve_rdna.sh` after a host-venv build
- [Running (Docker)](./running.md) — image matrix and minimal `docker run`
- [Flash-Next](./flash-next.md) — Path C serve lines
- [Configuration](./configuration.md) — env vars, CUDA graphs, Compose
- [Quantization](./quantization.md) — GPTQ/AWQ, KV, MTP
- [vLLM forks](./fork.md) — `rdna_extras` vs Flash-Next vs recipe ports
- [Useful resources](../meta/resources.md)

