# Useful Resources

Curated links for gfx1030 / RDNA2 work. Grouped by type — not everything here is “official” or
wiki-maintained; see [Verification status](../reference/verification.md) for claim audits on guides
that reference these projects.

## Community Discord

Primary hangout for V620 / gfx1030 inference work. Wiki pages often cite channel names
(`#vllm-rdna`, `#llamacpp`, `#general`, `#benchmarks`, `#lmcache`) — that is where the claim came from.

| | |
|---|---|
| **Server** | **gfx1030 club** |
| **Invite** | [https://discord.gg/mESex2aBp](https://discord.gg/mESex2aBp) |

## Official documentation

- [ROCm documentation](https://rocm.docs.amd.com/)
- [ROCm install on Linux](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/)
- [System requirements & supported GPUs](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/reference/system-requirements.html)
- [GPU architecture specs (Navi 21 = gfx1030)](https://rocm.docs.amd.com/en/latest/reference/gpu-arch-specs.html)
- [ROCm Device Support Wishlist](https://github.com/ROCm/ROCm/discussions/4276) — community-tracked
  support matrix on the official ROCm repo

## Docker images

Prebuilt images for RDNA (gfx1030 through RDNA4). See [Running vLLM](../vllm/running.md) for run
commands and [Building images](../vllm/images.md) for how they are produced.

| Image | Purpose |
|---|---|
| [`blivioniag/rocm-rdna`](https://hub.docker.com/r/blivioniag/rocm-rdna) | ROCm + PyTorch base for RDNA cards |
| [`blivioniag/vllm-rdna`](https://hub.docker.com/r/blivioniag/vllm-rdna) | vLLM serving images (upstream and `-extras` / `rdna_extras` lineage) |

Tags are listed on Docker Hub and in [Running (Docker)](../vllm/running.md#image-matrix). Re-pull before
debugging — tags are refreshed in place when fixes land.

## Upstream projects

Stock projects this wiki builds on or tracks. Use these when you want upstream behavior or to compare
against forks.

- [vLLM](https://github.com/vllm-project/vllm) — upstream serving engine
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — GGUF inference (HIP/ROCm and Vulkan)
- [vLLM RFC #64725](https://github.com/vllm-project/vllm/issues/64725) /
  [LeapQuant paper](https://arxiv.org/abs/2609.38166) — INT8 GDN/KDA recurrent-state
  quantization. Fork HIP path: merged
  [`opengfx1030/vllm-rdna#168`](https://github.com/opengfx1030/vllm-rdna/pull/168)
  + [`#170`](https://github.com/opengfx1030/vllm-rdna/pull/170)
  (`RECIPE=flashnext-leapquant-mtp2`, `--replayssm-state-dtype leapquant`, opt-in, lossy).
  Pull HEAD after [`#172`](https://github.com/opengfx1030/vllm-rdna/pull/172). RFC itself is **not** gfx1030 HIP.
  [Quantization](../vllm/quantization.md#leapquant)
- [vLLM PR #52391](https://github.com/vllm-project/vllm/pull/52391) — RDNA gfx1030 platform detection
  (upstream CI enablement for consumer Radeon)
- [TheRock: RDNA2 (gfx103X) support](https://github.com/ROCm/TheRock/pull/1629) — ROCm/TheRock gfx1030
  enablement work

## Community projects

Forks, recipes, and tooling maintained outside (or alongside) upstream. Often where gfx1030-specific
performance work happens first.

| Project | What it is |
|---|---|
| [`opengfx1030/v620_toolbox`](https://github.com/opengfx1030/v620_toolbox) | V620 power cap + PCIe P2P — [`powertuning/`](https://github.com/opengfx1030/v620_toolbox/tree/master/powertuning) (Fedora), [`ubuntu_powertuning/`](https://github.com/opengfx1030/v620_toolbox/tree/master/ubuntu_powertuning) (Ubuntu 26.04); see [Power tuning](../tuning/power.md). `blivioniag/v620_toolbox` redirects here (`#general` 11 Dec). `#general` (19 Dec): [`quark-stack/amd-v620-power-limit-llm`](https://github.com/quark-stack/amd-v620-power-limit-llm) is a **ROCm amdgpu-dkms 7.2.3** variant plus a public 250→120 W sweep that still picks **180 W**. |
| [`Tamalero/amd-v620-soft-unlock`](https://github.com/Tamalero/amd-v620-soft-unlock) | V620 OverDrive soft unlock in **passthrough VMs** (QEMU `romfile=` pptable patch; no flash, keeps 72 CUs) — [Power tuning](../tuning/power.md#soft-unlock-passthrough-vms) |
| [`opengfx1030/vllm-rdna-docker`](https://github.com/opengfx1030/vllm-rdna-docker) | Docker bake for `rocm-rdna` / `vllm-rdna` — **moved here** `#vllm-rdna` Sep 14 2026; Hub tags still `blivioniag/*` — [Building images](../vllm/images.md) |
| [`BlivionIaG/vllm-rdna-docker`](https://github.com/BlivionIaG/vllm-rdna-docker) | **Historical** bake repo (pre-move) |
| [`opengfx1030/vllm-rdna` @ `rdna_extras`](https://github.com/opengfx1030/vllm-rdna) | **Official vLLM extras fork** — RDNA HIP kernels + Flash-Next cherry-picks. HEAD **v0.34.0** as of 25 Nov 2026 (README). Hub bake still **`v0.31.0-extras`**. Org GHCR `ghcr.io/opengfx1030/vllm-rdna:nightly` / `:nightly-0.34.0-rocm7.14.0` (GGUF plugin after `#189`; Inkling after `#211`; kernels `#217` then `#221`/`#222`/`#227`; INT4 KV `#226`/`#238`; PP3 MTP boot `#225`; 27B W8A8 `#231`; W8A8 asym `#237`; HI2 Inkling `#240`/`#242`; Docker `vllm-rs` `#245`; INT8 dequant `#236`; MoE EP `#232`). Git tip [`#232`](https://github.com/opengfx1030/vllm-rdna/pull/232) (30 Nov, `b473bbad84b8`). Do **not** pull git-tag `:v0.34.0` for Inkling (19 Nov). Merged [`#195`](https://github.com/opengfx1030/vllm-rdna/pull/195)–[`#217`](https://github.com/opengfx1030/vllm-rdna/pull/217): native HIP [`thinkingmachines/Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini) plus 27B AWQ RDNA2 switches; `#240` HI2 3.5 bpw — [Inkling](../vllm/inkling.md). — [Running](../vllm/running.md#ghcr-nightly), [fork landscape](../vllm/fork.md#fork-landscape) |
| [`opengfx1030/vllm-gguf-plugin`](https://github.com/opengfx1030/vllm-gguf-plugin) | gfx1030 fork of `vllm-gguf-plugin` (`rdna_extras`). Required for `RECIPE=flashnext-gguf-mtp0` — PyPI wheel drops experts 256+. GHCR nightly after `#189` already has it. [GGUF](../vllm/flash-next-serve.md#flash-next-gguf) |
| [`BlivionIaG/hippihx`](https://github.com/BlivionIaG/hippihx) | HIP kernel op zoo (gfx1030 / gfx1100 / gfx900 tile contracts) — `#hippihx` Sep 16: intended to keep `rdna_extras` thin; **not** a published vLLM image yet |
| [`ashhart/TensorFold`](https://github.com/ashhart/TensorFold) [`#389`](https://github.com/ashhart/TensorFold/pull/389) | Draft **ROCm** backend (`--backend rocm`) for MLX affine checkpoints (Qwen3.5 / 3.8 dense, Qwen3.6-35B-A3B). **RDNA2** is FP16 `v_dot2`, **not** WMMA. Earlier community work: [`BlivionIaG/TensorFold#1`](https://github.com/BlivionIaG/TensorFold/pull/1). `#tensorfold` (Oct 4): **not faster than vLLM** yet. `#tensorfold` (Oct 6): the **Python** engine was **frozen**; the ROCm path is being rewritten in **Zig**. No wiki serve recipe. Author PR has a V620 / W7800 matrix — **Needs verify**. |
| [`BlivionIaG/vllm-rdna-qa`](https://github.com/BlivionIaG/vllm-rdna-qa) | Maintainer QA / landing playbook for `opengfx1030/vllm-rdna` (`#vllm-rdna` Sep 17) — not a second kernel wiki |
| [`alanoo81/flashnext-v620-pp3`](https://github.com/alanoo81/flashnext-v620-pp3) | Temporary 3× V620 PP3 overlay (leapdragon image + org MoE HIP) — `#vllm-rdna` Sep 17–18; `#general` Sep 23 **unmaintained** (KV-pool dump loops at high concurrency) — [recipe](../vllm/flash-next-serve.md#flash-next-3x-moe-hip-overlay) |
| [`yiminyuan/vllm` @ `gfx1030/v0.28.0`](https://github.com/yiminyuan/vllm/tree/gfx1030/v0.28.0) | Community DeepSeek-V4 Flash gfx1030 tree — `#vllm-rdna` Sep 17; [weights](https://huggingface.co/yiminyuan/DeepSeek-V4-Flash-0731-INT4-W4A16); **Needs verify** |
| [`7mxy/vllm-rdna`](https://github.com/7mxy/vllm-rdna) | Personal fork of org `vllm-rdna` for DeepSeek V4 / V4.1 Flash on **4× V620**. `#vllm-rdna` (14 Dec): DeepSeek-specific kernels; author intends to upstream. README `main` (14 Dec): IQ2 TP4, DSpark, 450k context; C1 **31.7** / C2 **45.8** tok/s, 8K PP **525** — **Community / Needs verify**. Stack is ROCm **10.1** / torch **2.13** — not the wiki 7.14 pin. **Not** Hub and **not** a replacement for org extras. — [DeepSeek](../vllm/flash-next-serve.md#deepseek-v4-flash) |
| [`leapdragon/vllm-rdna2-qwen`](https://github.com/leapdragon/vllm-rdna2-qwen/tree/rdna2/qwen38-flash-next) | Older **Flash-Next** container / `docs/rdna2` — prefer org `rdna_extras` / Hub **`v0.31.0-extras`** for day-to-day; tree still receives occasional commits (last push 11 Oct 2026) — [ROCR idle-CPU fix](https://github.com/leapdragon/vllm-rdna2-qwen/blob/rdna2/qwen38-flash-next/docs/rdna2/ROCR-CPU-FIX.md) |
| `blivioniag/vllm` @ `rdna2_extras` | **Historical** — predecessor of `opengfx1030/vllm-rdna`; public repo **404** as of Oct 2026. Current Hub extras bakes clone the org repo; only older `v0.26` / `v0.27.1-extras*` bake targets still name this clone |
| [`leapdragon/vllm-rdna2-recipe`](https://github.com/leapdragon/vllm-rdna2-recipe) | Community recipe book + GHCR presets (27B/122B; parts pile; concurrent MTP PRs) — [wiki recipes](../vllm/recipes.md) |
| [`opengfx1030/vllm-rdna2-recipe`](https://github.com/opengfx1030/vllm-rdna2-recipe) | Org mirror of the recipe book (`#vllm-rdna`) |
| [`edwinbrowwn/llama.cpp-rdna2`](https://github.com/edwinbrowwn/llama.cpp-rdna2) | RDNA2/V620 llama.cpp fork — see [overview](../llama-cpp/rdna2-overview.md) |
| [`stew675/llama-cpp-rdna-boosts`](https://github.com/stew675/llama-cpp-rdna-boosts) | Upstream llama.cpp patch series (weekly rebase). `#llamacpp` (29 Nov) pointed at it. README: **gfx1030 is best-effort**; RDNA3/4 are the supported arches. `#llamacpp` (3 Dec): one **2× W6800 Pro** host found Flash-Next slower than vanilla. **Needs verify** on V620 — not a replacement for `llama.cpp-rdna2`. |
| [`Niko1221/Strata`](https://github.com/Niko1221/Strata) | Separate HIP engine (not llama.cpp / vLLM). gfx1030 notes: [`docs/AMD_HIP.md`](https://github.com/Niko1221/Strata/blob/main/docs/AMD_HIP.md). Community gfx1030-tuned fork [`andrewprock/Strata`](https://github.com/andrewprock/Strata) branch `v620-gfx1030-tuned` / [`README-gfx1030.md`](https://github.com/andrewprock/Strata/blob/v620-gfx1030-tuned/README-gfx1030.md) (**2026-12-13**): combined daily (upstream `e654c3151` + hix2-based power-strata kernels + F-2). Author-host **1× V620** Qwen3.8-Flash-Next IQ3_S ~**1200–1270** PP / ~**97–103** TG (~**+20%** PP vs that branch’s previous daily). `#strata` (13 Dec): the patch occupancy is **72 CU** (V620); earlier kernels targeted **40**. Do **not** copy the README line that calls a V620 “40 CU” — [hardware](../setup/hardware.md). `#strata` (22 Dec): another ~**20%** TG from recent upstream Strata plus ~**20%** PP from that kernel fork on **Qwen4-35B-A3B**. `#welp` (23–24 Dec): Strata on V620 is mainly Qwen; Mistral 5 Nano was a miss. Copy env keys from the README, not home paths. **No wiki serve recipe.** Community reports stay in [verification](../reference/verification.md). |
| [`crispyging/cilla-v620`](https://github.com/crispyging/cilla-v620) | Experimental **gfx1030** HIP fork of [Project Maya](https://github.com/mw00/project-maya) (Strata-descended). `#general` (9 Nov): public `release/cilla-v620`. README: DeepSeek-V4.1-Flash-1017, **ROCm 7.2.4**, Python 3.11, four-V620 opt-in profile in [`docs/LAUNCHING.md`](https://github.com/crispyging/cilla-v620/blob/release/cilla-v620/docs/LAUNCHING.md). Pinned Engram + copied CPU experts can take **hundreds of GB** host RAM. **No tested 8× preset.** `#strata` (10 Nov): one **2× V620** + **128 GB DDR4** Maya DeepSeek host ~**30** t/s decode / ~**200** PP vs ~**1.5k** Qwen Flash PP on the same cards. `#strata` (11 Nov): Mix-128G-class DeepSeek packs were a poor **2×** fit; if **Engram** hits **NVMe**, tokens can drop to **single digits** — keep the table in RAM. `#strata` (24 Nov): one Maya host serving **Hy4** reported **~250** PP on **2×** V620 / **~525** on **4×**, decode **~45–50** — QFN-like decode, prefill stuck. Follow the public README — not Discord private launchers. **No wiki serve recipe.** |
| [`BlivionIaG/hi2`](https://github.com/BlivionIaG/hi2) | Quantizer for `rdna_hint_flex`. HI2 **v4.1** defaults to **INT3/INT4** rows at ≥3.2 bpw (mixed 2/3/4-bit below that). The old v4.0 note was INT2/INT4 plus opt-in INT8 ([v4 spec](https://github.com/BlivionIaG/hi2/blob/master/docs/format-spec-v4.md)). `#vllm-rdna` / `#hi2` (27 Oct): intended middle ground vs EXL3 (quality) and AWQ (speed). `#hi2` (1 Nov): example pack [`BlivionIaG/Qwen3.8-27B-HI2-3.0bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-27B-HI2-3.0bpw) (~15 GiB). Merged [`vllm-rdna#171`](https://github.com/opengfx1030/vllm-rdna/pull/171) (15 Nov): HEAD `RECIPE=27b-hi2-tp2` / `27b-hi2-tp2-mtp2` (2× V620). `#vllm-rdna` / `#hi2` (29 Nov): Inkling pack [`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw) + `RECIPE=inkling2-hi2-tp*` (`#240`/`#242`). `#vllm-rdna` (2–3 Dec): Hy4-flash pack [`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw) + merged [`vllm-rdna#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) / [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258) (`RECIPE=hy4-flash-hi2-tp4-rust`) — [Hy4-flash](../vllm/hy4-flash.md). **Not** Hub. `#benchmarks` (20 Nov): second 2× host booted `27b-hi2-tp2` — [community table](../vllm/recipes.md#community-2x-hi2-tp2). `#hix2` (11 Dec): [`BlivionIaG/Qwen3.8-Flash-Next-HI2-3.9bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-Flash-Next-HI2-3.9bpw) (HI2 **v6.1**, ~**113 GiB**) — no `serve_rdna.sh` recipe; **1× V620 does not fit**. `#hix2` (13 Dec): vLLM-rdna HEAD (`c534871d` / `#270`) rejects **v6.1** (`supported: 4.0, 4.1, 5.0, 6.0`). |
| [`BlivionIaG/hix2`](https://github.com/BlivionIaG/hix2) | Zero-ROCm Zig **0.17.1** engine (`/dev/kfd`). Latest tag **`v0.6.0`** (24 Dec). Image [`ghcr.io/blivioniag/hix2:latest`](https://github.com/BlivionIaG/hix2/pkgs/container/hix2) (`:latest` on tag release; [`#318`](https://github.com/BlivionIaG/hix2/pull/318) also pushes `:latest` on `main`). README models on gfx1030: Qwen4 HI2 v5/v6, Qwen3.8 Flash-Next, Inkling-2-Mini, LFM3, Mistral-5-Nano (`HI2 v6.2`), Muse Glimmer 1.5 (FITQ), DeepSeek-V4.1 (HI2 v6.x / MXFP). HI2 **v6.0** since [`#75`](https://github.com/BlivionIaG/hix2/pull/75); **v6.1** since [`#94`](https://github.com/BlivionIaG/hix2/pull/94). [`#89`](https://github.com/BlivionIaG/hix2/pull/89) fixes `MissingHi2Tensor` (not v6 support). `#hix2` (11 Dec): public [`BlivionIaG/Qwen3.8-Flash-Next-HI2-3.9bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-Flash-Next-HI2-3.9bpw) (~**113 GiB** HI2 v6.1) — **does not fit 1× V620**. `#hix2` (13 Dec): vLLM-rdna does **not** load v6.1 (`hi2.py` `SPEC_VERSIONS` ends at 6.0). `#vllm-rdna` (24 Dec): TP wants [PCIe P2P](../tuning/p2p.md); a non-P2P patch was promised, not a merged wiki recipe. Open draft [`hi2#166`](https://github.com/BlivionIaG/hi2/pull/166) / [`hix2#320`](https://github.com/BlivionIaG/hix2/pull/320) is HI2 **v7** — do not treat as shipped. **Needs verify.** No wiki recipe. |
| [`opengfx1030/radiance`](https://github.com/opengfx1030/radiance) | gfx1030 fork of Radiance. Default branch `gfx1030`. `#radiance` (24 Dec): Codeberg `StillDeadcode/radiance` **404** — clone this GitHub fork. Org GHCR [`ghcr.io/opengfx1030/radiance:nightly`](https://github.com/opengfx1030/radiance/pkgs/container/radiance) (`#36`, ROCm 10.2 image). Merged [`#38`](https://github.com/opengfx1030/radiance/pull/38) (17 Dec) upstream **v2.10.1**; [`#79`](https://github.com/opengfx1030/radiance/pull/79) (25 Dec) **v2.13.0** (ABI 53). Merged [`#37`](https://github.com/opengfx1030/radiance/pull/37) HWS queue cap; [`#43`](https://github.com/opengfx1030/radiance/pull/43) / [`#44`](https://github.com/opengfx1030/radiance/pull/44) (18 Dec) exact TP4 AR / decode cliffs. Merged `#9` image/video, `#10` Ming-3.0-TTS, `#12` launch/spill (`1258aa28`). Merged [`#20`](https://github.com/opengfx1030/radiance/pull/20) (14 Dec) completes TP8 (`ar_twoshot_8rank_ti8`, `h256_gqa3_bs4`; folded `#21` / `#23`). Merged [`#24`](https://github.com/opengfx1030/radiance/pull/24) Flash-Next / Qwen4 prefill on 4× V620; [`#30`](https://github.com/opengfx1030/radiance/pull/30) (16 Dec) Flash-Next decode; [`#73`](https://github.com/opengfx1030/radiance/pull/73) (25 Dec) QFN TP4. Merged [`#26`](https://github.com/opengfx1030/radiance/pull/26) (15 Dec) DeepSeek-V4.1-Flash kernels; [`#28`](https://github.com/opengfx1030/radiance/pull/28) (16 Dec) Wave 4 IQR-V4 1214 compose + [`docs/DEEPSEEK41-GFX1030.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DEEPSEEK41-GFX1030.md); [`#34`](https://github.com/opengfx1030/radiance/pull/34) (16 Dec) prefill/decode/collectives; [`#81`](https://github.com/opengfx1030/radiance/pull/81) (25 Dec) 1214 loads after v2.13.0 (`RADIANCE_AQL_CHAIN=0` for 8K+ prefill); [`#53`](https://github.com/opengfx1030/radiance/pull/53) / [`#61`](https://github.com/opengfx1030/radiance/pull/61) (25 Dec) BF16 compressor + exact IQR prefill. Merged [`#32`](https://github.com/opengfx1030/radiance/pull/32) (16 Dec) DiT attention + conv2d. Merged [`#48`](https://github.com/opengfx1030/radiance/pull/48) (23 Dec) NemoChonk / Mistral 5; [`#55`](https://github.com/opengfx1030/radiance/pull/55) / [`#60`](https://github.com/opengfx1030/radiance/pull/60) Muse Glimmer 1.5; [`#76`](https://github.com/opengfx1030/radiance/pull/76) (25 Dec) Hy4.1-flash; [`#87`](https://github.com/opengfx1030/radiance/pull/87) (27 Dec) Hy4.1 follow-up. 27 Dec tip `33b7c029`: TP3 `#74`/`#88`/`#89`/`#92`, Qwen4 GQA-8 `#70`, Inkling `#71`/`#72`. [`#93`](https://github.com/opengfx1030/radiance/pull/93) 180 W / 8K+ is on that tip; open [`#95`](https://github.com/opengfx1030/radiance/issues/95) Qwen4 repeated-prompt replay fail — [Radiance HEAD](../radiance.md#head-25-27-dec). Public pack [`Pearcenator/DeepSeek-V4.1-Flash-1214-YOCO-RCO-IQR-V4-RAD`](https://huggingface.co/Pearcenator/DeepSeek-V4.1-Flash-1214-YOCO-RCO-IQR-V4-RAD). **No wiki-tested recipe.** — [Radiance](../radiance.md)
| [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Official 35B / 3B-active MoE (**Apache-2.0**). vLLM recipes after the 4 Dec pin. **Not** Hub. — [Qwen4](../vllm/qwen4.md). Radiance 1× community pack [`davetha/Qwen4-35B-A3B-Radiance-IQ4R-V4`](https://huggingface.co/davetha/Qwen4-35B-A3B-Radiance-IQ4R-V4) (HF card is R9700; V620 numbers on [Radiance](../radiance.md#qwen4-iq4r-v4)). `#radiance` (16 Dec) also named [`StillDeadcode/qwen4-35b-a3b-iq8r-rtn`](https://huggingface.co/StillDeadcode/qwen4-35b-a3b-iq8r-rtn) — no V620 recipe. |
| [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) | FITQ v1. In-tree `flashnext-fitq-mtp0` / `flashnext-fitq-dflash2` (`#261` / `#263`). **Not** Hub. |
| [`BlivionIaG/hf-mirror`](https://github.com/BlivionIaG/hf-mirror) | Local Hugging Face cache (`#homelab` 10 Dec). Not gfx1030-specific. |
| [`franktheglock/yue2-rocm-v620`](https://github.com/franktheglock/yue2-rocm-v620) | gfx1030 HIP runtime + Studio UI / MCP for [`m-a-p/YuE2-3B`](https://huggingface.co/m-a-p/YuE2-3B) music gen (not vLLM). `#general` (20 Nov): community **~4× realtime** on **1× V620**. Author README: **120 s** 48 kHz stereo in **~25 s** (`ar_quant=w4`, 8-step Midpoint) vs stock PyTorch BF16 **~637 s**. `#general` (21–22 Nov): an early clone hit **`hipErrorIllegalAddress`**; public HIP fixes followed — **pull latest**. `#music-generation` (23 Nov): public HEAD adds **From Audio** analysis (style / cover / lyrics via Music Flamingo + transcribe workers) and an **instrumental LoRA** mode ([`305a7f9`](https://github.com/franktheglock/yue2-rocm-v620/commit/305a7f9534c3dc22e1bf848ba4a3a019d85f347f)). Weights are **CC BY-NC 4.0**. **Needs verify.** No wiki serve recipe. — [Hardware](../setup/hardware.md#architecture-highlights-navi-21) |
| [`GeorgeMA-Strong/llm-context-bench`](https://github.com/GeorgeMA-Strong/llm-context-bench) | Reproducible long-context PP/TG benches (real prompts) — used by `#benchmarks` |
| [`vllm-project/vmon`](https://github.com/vllm-project/vmon) | Upstream vLLM author monitor for prefill/decode viz — `#vllm-rdna` Oct 13; **not wiki-validated** on gfx1030 |
| [`LMCache/LMCache`](https://github.com/LMCache/LMCache) | KV cache layer (RAM/SSD/remote) — `#lmcache` WIP; use [`lmcache/standalone`](https://hub.docker.com/r/lmcache/standalone) (CPU) + connector. Official kernels **CDNA-only**; hybrid Qwen needs HMA the connector lacks — [troubleshooting](../troubleshooting/vllm.md#upstream-kv-offload-tanks-decode) |
| [`2kiss/flash-attention-rdna2`](https://github.com/2kiss/flash-attention-rdna2) | Independent RDNA2 FlashAttention kernel — `#vllm-rdna` Sep 22–24: **stale**; org target remains in-tree `fa_rdna2` (currently disabled after `#17`) — [fork](../vllm/fork.md#attention) |
| [`intentee/paddler`](https://github.com/intentee/paddler) | LLM load balancer / multi-instance router — discussed for multi-agent llama.cpp; **not wiki-validated** |
| [`sebastianmechno-sys/vllm-rocm-windows-rdna2`](https://github.com/sebastianmechno-sys/vllm-rocm-windows-rdna2) | Unofficial Windows 11 + ROCm 7.x vLLM for RX 6000 — **not wiki-validated** |
| [`skyne98/wiki-gfx906`](https://github.com/skyne98/wiki-gfx906) | Sibling wiki for gfx906 (Vega 20 / MI50) |

## Tools & write-ups

- [Unsloth: Qwen3.8-Flash-Next / MTP llama.cpp](https://unsloth.ai/docs/models/qwen3.8-next) —
  public MTP build notes (`#llamacpp` / `#general` Sep 16–17).
- [`froggeric/Qwen-Fixed-Chat-Templates`](https://huggingface.co/froggeric/Qwen-Fixed-Chat-Templates)
  — drop-in Jinja for official Qwen chat templates (`#vllm-rdna` Oct 8; also usable with llama.cpp
  `--chat-template-file`). Community: fewer empty-think / KV-invalidation stalls. `#general`
  (Oct 9): tool calls holding up (OG Qwen3.8 + Open WebUI). **Needs verify.**
- [Disabling ECC on Radeon Pro GPUs (lunnova.dev)](https://lunnova.dev/articles/amdgpu-disabling-ecc/) —
  `amdgpu.ras_enable=0` + two reboots; pinned in `#vllm-rdna`. See [Disabling ECC](../tuning/ecc.md).
- `rocminfo`, `rocm-smi`, `amd-smi`, `clinfo` — GPU visibility, topology, and P2P checks. See
  [Environment variables](../reference/env-vars.md#handy-commands). `rocm-smi --showvbios` and
  AMD `amdvbflash` identify / dump stock V620 images — [hardware](../setup/hardware.md#v620-vbios).
  Community D60306 dump: [`baldpope/uncategorized` `amd_v620/`](https://github.com/baldpope/uncategorized/tree/main/amd_v620).
- [UEFITool](https://github.com/LongSoft/UEFITool) / [ReBARUEFI](https://github.com/xCuri0/ReBARUEFI)
  — locate hidden MMIO High / ReBAR / SR-IOV setup vars. See [Host firmware](../setup/host-firmware.md).
- [Precision 7920 MMIO GPU Unlock Guide](https://github.com/user-attachments/files/28905671/Precision_7920_MMIO_GPU_Unlock_Guide.pdf)
  — circulating T5820/T7820/T7920 write-up; **dump your own UEFI**, do not copy another host's
  offsets.
- [GpuMMIOFix](https://github.com/Radi0Glitch/GpuMMIOFix) — OS-side PCI BAR remap above 4 GB
  (`#motherboard` Sep 15–16). Community: typically **reload each boot**; **Needs verify** on V620
  hosts — [Host firmware](../setup/host-firmware.md).

> Know a gfx1030 resource that belongs here? [Contribute](./contributing.md) a link and say which section
> it fits (official / Docker / upstream / community).
