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
| [`blivioniag/v620_toolbox`](https://github.com/blivioniag/v620_toolbox) | V620 power cap + PCIe P2P — [`powertuning/`](https://github.com/blivioniag/v620_toolbox/tree/master/powertuning) (Fedora), [`ubuntu_powertuning/`](https://github.com/blivioniag/v620_toolbox/tree/master/ubuntu_powertuning) (Ubuntu 26.04); see [Power tuning](../tuning/power.md) |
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
| [`leapdragon/vllm-rdna2-qwen`](https://github.com/leapdragon/vllm-rdna2-qwen/tree/rdna2/qwen38-flash-next) | Older **Flash-Next** container / `docs/rdna2` — prefer org `rdna_extras` / Hub **`v0.31.0-extras`** for day-to-day; tree still receives occasional commits (last push 11 Oct 2026) — [ROCR idle-CPU fix](https://github.com/leapdragon/vllm-rdna2-qwen/blob/rdna2/qwen38-flash-next/docs/rdna2/ROCR-CPU-FIX.md) |
| `blivioniag/vllm` @ `rdna2_extras` | **Historical** — predecessor of `opengfx1030/vllm-rdna`; public repo **404** as of Oct 2026. Current Hub extras bakes clone the org repo; only older `v0.26` / `v0.27.1-extras*` bake targets still name this clone |
| [`leapdragon/vllm-rdna2-recipe`](https://github.com/leapdragon/vllm-rdna2-recipe) | Community recipe book + GHCR presets (27B/122B; parts pile; concurrent MTP PRs) — [wiki recipes](../vllm/recipes.md) |
| [`opengfx1030/vllm-rdna2-recipe`](https://github.com/opengfx1030/vllm-rdna2-recipe) | Org mirror of the recipe book (`#vllm-rdna`) |
| [`edwinbrowwn/llama.cpp-rdna2`](https://github.com/edwinbrowwn/llama.cpp-rdna2) | RDNA2/V620 llama.cpp fork — see [overview](../llama-cpp/rdna2-overview.md) |
| [`stew675/llama-cpp-rdna-boosts`](https://github.com/stew675/llama-cpp-rdna-boosts) | Upstream llama.cpp patch series (weekly rebase). `#llamacpp` (29 Nov) pointed at it. README: **gfx1030 is best-effort**; RDNA3/4 are the supported arches. `#llamacpp` (3 Dec): one **2× W6800 Pro** host found Flash-Next **slower than vanilla** llama.cpp and the series unstable without extra config. **Needs verify** on V620 — not a replacement for `llama.cpp-rdna2`. |
| [`Niko1221/Strata`](https://github.com/Niko1221/Strata) | Separate HIP engine (not llama.cpp / vLLM). gfx1030 notes in [`docs/AMD_HIP.md`](https://github.com/Niko1221/Strata/blob/main/docs/AMD_HIP.md). Opt-in `STRATA_HIP_PROMPT_F16=1` (PR **#835**) runs 16-bit prompt GEMMs FP16 I/O on gfx103x. `#general` Oct 7–8: 2× V620 0.1.39 + **#835/#849** ~doubled PP vs 0.1.38; 0.1.40.2 similar with the env on. 3-card: prefill still behind vLLM; decode collapsed with concurrency. `#strata` (25 Oct): **0.1.49.2** signed DeepSeek-engine feed has **no gfx1030** HIP package (HIP build lists gfx1200/gfx1201; CUDA packages are a different arch). `#vllm-rdna` (28 Oct): easier onboarding than vLLM; more interesting below 4 cards / when experts spill. `#strata` (31 Oct–1 Nov): **`--calibrate`** is the host-tuning knob people A/B; one **4× V620** host used `--prefill-pipe 3072` + `STRATA_SH_STREAM=1`. Decode still behind vLLM. **Avalon** (llama.cpp fork, `#general` / `#strata` 31 Oct) is **RDNA3-only** — not a V620 path. `#strata` (3 Nov): **2× V620** extra streams gave little/no total TG (two streams **slower**); second host also a miss. `#strata` (5 Nov): `STRATA_HIP_PROMPT_F16=1` still first (one host **~500 → ~1000** PP); then **`--tune thorough`**. Same thread: **4× V620** **Q8** prefill beat **Q4** (~1900 PP on Q4) while decode was similar — **Needs verify**. `#strata` (7–9 Nov): Qwen3.8 Flash-Next **Q8** + **VS Code Copilot** dropped tool calls. **`tool_call_recovery`** is **on since 0.2.8** ([DETAILS](https://github.com/Niko1221/Strata/blob/main/docs/DETAILS.md)); it recovered some malformed calls but did not stop the misses. One host had no failures with **pi.dev**. Community V620 patch stack: [`andrewprock/Strata` `v620-gfx1030-tuned`](https://github.com/andrewprock/Strata/tree/v620-gfx1030-tuned) ([README-gfx1030.md](https://github.com/andrewprock/Strata/blob/v620-gfx1030-tuned/README-gfx1030.md)). `#strata` (18 Nov): about **+2%** PP vs vanilla **0.2.15-dev** on one **1× V620** IQ3_S Qwen3.8 Flash-Next host after upstream captured part of an earlier larger gap. Opt-in `STRATA_HC_MIX_H16=1`; CMake `STRATA_PREFILL_MMQ=ON` (needs `STRATA_MMQ=ON`; k-quants off on that box). Older snapshot: [`v620-stack-0210-f2-mmq`](https://github.com/andrewprock/Strata/tree/v620-stack-0210-f2-mmq). `#strata` (10 Nov): stock Strata **DeepSeek** still not AMD — use Maya / [Cilla](https://github.com/crispyging/cilla-v620). **2× V620** Qwen Flash-Next community ballpark **~1200–1600** PP / **~40–70** TG on IQ3-class packs with **128 GB** DRAM (one Q3 host ~800/40). `#strata` (11 Nov): OS-level **2 MiB hugepages** (`vm.nr_hugepages`) was required for stability on one **2×** host (Strata **0.2.7** DeepSeek note; not a JSON flag; container untested). That **IQ3_S** host ~**1200–2000** PP / ~**50–70** TG. Prefer **QFN / q3.8fn** over Mix-128G-class DeepSeek packs. `#strata` (16 Nov): **0.2.14.1** vs **0.2.12** on one **2× V620** POWER8 S822LC IQ4_XS host — modest PP gain, decode noise. `#strata` (23–24 Nov): community **Hy4** (Hunyuan-4 class, quant unspecified) decode can match **QFN** while **prefill stays far behind** (~250 PP **2×** / ~525 **4×**, decode ~45–50 on Maya). Custom hipBLAS tables on ROCm 10 did not move prefill. `#strata` (26 Nov): **`--layer-split 0`** (not auto) was the Hy4 prefill knob on one 4-card host (~**350 → ~475–500**); put conversation cache on tmpfs (`/dev/shm/…`, recreate each boot). Inkling on Strata still **2-GPU locked** — use vLLM HEAD and `STRATA_HIP_PROMPT_F16=1`. **Needs verify.** **No wiki serve recipe.** |
| [`crispyging/cilla-v620`](https://github.com/crispyging/cilla-v620) | Experimental **gfx1030** HIP fork of [Project Maya](https://github.com/mw00/project-maya) (Strata-descended). `#general` (9 Nov): public `release/cilla-v620`. README: DeepSeek-V4.1-Flash-1017, **ROCm 7.2.4**, Python 3.11, four-V620 opt-in profile in [`docs/LAUNCHING.md`](https://github.com/crispyging/cilla-v620/blob/release/cilla-v620/docs/LAUNCHING.md). Pinned Engram + copied CPU experts can take **hundreds of GB** host RAM. **No tested 8× preset.** `#strata` (10 Nov): one **2× V620** + **128 GB DDR4** Maya DeepSeek host ~**30** t/s decode / ~**200** PP vs ~**1.5k** Qwen Flash PP on the same cards. `#strata` (11 Nov): Mix-128G-class DeepSeek packs were a poor **2×** fit; if **Engram** hits **NVMe**, tokens can drop to **single digits** — keep the table in RAM. `#strata` (24 Nov): one Maya host serving **Hy4** reported **~250** PP on **2×** V620 / **~525** on **4×**, decode **~45–50** — QFN-like decode, prefill stuck. Follow the public README — not Discord private launchers. **No wiki serve recipe.** |
| [`BlivionIaG/hix2`](https://github.com/BlivionIaG/hix2) | Zero-ROCm Zig **0.17.1** inference engine for gfx1030 (`/dev/kfd`, no ROCm userspace). `#hix2` (7 Dec): public repo + GHCR `ghcr.io/blivioniag/hix2:latest` (`:v0.2.0` 4 Dec; README also names **0.3.0**). Distroless ~29 MB. README: Inkling-2-Mini HI2 v4.1 at TP=1/2/4; **Qwen4 HI2 v5 / v6.0** + MTP + Vision. [`#77`](https://github.com/BlivionIaG/hix2/pull/77) (9 Dec) Wave 2: **1× V620** Qwen4 v5 4bpw decode **87.9** tok/s; prefill **2910 / 2744 / 2712** at 4K / 16K / 32K. [`#79`](https://github.com/BlivionIaG/hix2/pull/79) MTP **93.85** (v5) / **74.92** (v6). [`#89`](https://github.com/BlivionIaG/hix2/pull/89) packs v5/v6 — retracts morning `MissingHi2Tensor` on HEAD. [`#91`](https://github.com/BlivionIaG/hix2/pull/91) DFlash2. **Needs verify.** Follow the README for the tag you pull (`:v0.2.0` used `--gpu` / `--serve`; HEAD uses `serve` / `--gpus`). **No wiki serve recipe.** — [choose a stack](../choose-a-stack.md) |
| [`opengfx1030/radiance`](https://github.com/opengfx1030/radiance) | gfx1030 fork of [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance) (C++20 HIP, `libgfx1030`). Default branch **`gfx1030`** / **2.9.0** as of 10 Dec (merged [`#2`](https://github.com/opengfx1030/radiance/pull/2)). Org Docker still WIP; unofficial Hub [`schimazing/radiance-gfx1030`](https://hub.docker.com/r/schimazing/radiance-gfx1030) is **not** a wiki default. Upstream Hub is RDNA3/4/Halo. **No PP.** DeepSeek-V4.1 / GLM-5.3 / ERNIE-5.5 **unsupported** on gfx1030. Merged [`#1`](https://github.com/opengfx1030/radiance/pull/1) `i4r`/`i6r` KV; [`#3`](https://github.com/opengfx1030/radiance/pull/3) Inkling. **Needs verify.** **No wiki serve recipe.** — [Radiance](../radiance.md) |
| [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) | FITQ v1 spec (Fewest-Instruction Trellis Quantization). Merged [`vllm-rdna#261`](https://github.com/opengfx1030/vllm-rdna/pull/261) (3 Dec): native gfx1030 kernels + `RECIPE=flashnext-fitq-mtp0`. Pack [`Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake). [`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263): `flashnext-fitq-dflash2` + drafter [`Morrowmake/Qwen3.8-Flash-Next-DFlash2-FITQ-6.00bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-DFlash2-FITQ-6.00bpw-Morrowmake). **Not** Hub. `#general` / `#vllm-rdna` 3 Dec. — [FITQ](../vllm/flash-next-serve.md#flash-next-fitq) |
| [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Official Qwen4 35B / 3B-active MoE (**Apache-2.0**, 4 Dec). Merged [`vllm-rdna#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec): `RECIPE=qwen4-35b-mtp2` / `qwen4-35b-mtp0` on **4×** V620. **Not** Hub. `#general`: stock llama.cpp still a 1× BF16 path. HEAD HI2 1×/2× is the next row. — [Qwen4](../vllm/qwen4.md) |
| [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw) | HI2 v5.0 ~4 bpw pack of Qwen4-35B-A3B. Merged [`vllm-rdna#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) / [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) (5 Dec): `RECIPE=qwen4-35b-hi2-tp1` (**1×**) / `qwen4-35b-hi2-tp2` (**2×**). [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec) codebook. **Not** Hub. `#vllm-rdna` 5–7 Dec. Public [1×/2×/4× BetterBench](https://blivioniag.github.io/benchmarks/qwen4-35b-a3b-hi2-v620/REPORT.html) (tree `6f64da6d`, **Community**). — [Qwen4 HI2](../vllm/qwen4.md#hi2-v5) |
| [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw) | HI2 v6.0 (`u24_trellis`) ~4 bpw pack of Qwen4-35B-A3B. Merged [`vllm-rdna#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec): same `qwen4-35b-hi2-tp*` recipes auto-dispatch on `format_version="6.0"`. Author-host 2× 1k c=1 **154.26** tok/s / **3959** PP. **Not** Hub. hix2 HEAD after [`#89`](https://github.com/BlivionIaG/hix2/pull/89) packs v5/v6 (9 Dec morning `MissingHi2Tensor` is historical). `#vllm-rdna` 8–9 Dec. — [Qwen4 HI2 v6](../vllm/qwen4.md#hi2-v6) |
| [`BlivionIaG/hi2`](https://github.com/BlivionIaG/hi2) | Quantizer for `rdna_hint_flex` (variable INT2/INT4/INT8 rows). `#vllm-rdna` / `#hi2` (27 Oct): intended middle ground vs EXL3 (quality) and AWQ (speed). `#hi2` (1 Nov): example pack [`BlivionIaG/Qwen3.8-27B-HI2-3.0bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-27B-HI2-3.0bpw) (~15 GiB). Merged [`vllm-rdna#171`](https://github.com/opengfx1030/vllm-rdna/pull/171) (15 Nov): HEAD `RECIPE=27b-hi2-tp2` / `27b-hi2-tp2-mtp2` (2× V620). `#vllm-rdna` / `#hi2` (29 Nov): Inkling pack [`BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Inkling-2-Mini-HI2-3.5bpw) + `RECIPE=inkling2-hi2-tp*` (`#240`/`#242`). `#vllm-rdna` (2–3 Dec): Hy4-flash pack [`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw) + merged [`vllm-rdna#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) / [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258) (`RECIPE=hy4-flash-hi2-tp4-rust`) — [Hy4-flash](../vllm/hy4-flash.md). `#vllm-rdna` (5–6 Dec): Qwen4 HI2 v5 pack [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw) + merged [`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) / [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) (`RECIPE=qwen4-35b-hi2-tp1` / `-tp2`) — [Qwen4 HI2](../vllm/qwen4.md#hi2-v5). `#vllm-rdna` (8 Dec): HI2 v6 pack [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw) + merged [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) — [Qwen4 HI2 v6](../vllm/qwen4.md#hi2-v6). **Not** Hub. `#benchmarks` (20 Nov): second 2× host booted `27b-hi2-tp2` — [community table](../vllm/recipes.md#community-2x-hi2-tp2). |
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
- [`BlivionIaG/hf-mirror`](https://github.com/BlivionIaG/hf-mirror) — local Hugging Face Hub
  proxy / cache (`#homelab` 10 Dec). Not gfx1030-specific.

> Know a gfx1030 resource that belongs here? [Contribute](./contributing.md) a link and say which section
> it fits (official / Docker / upstream / community).
