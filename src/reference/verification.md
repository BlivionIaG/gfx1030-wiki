# Verification status (WIP)

**What this page answers:** which wiki statements are backed by a doc, a commit, or a single
community report, and which still need a second host.

> **This wiki is work in progress.** Pages expanded from Discord (`#vllm-rdna`, `#llamacpp`, `#general`)
> and fork release notes mix **solid facts**, **fork-source claims**, and **community benchmarks** that
> have not been independently reproduced in this repo.

## Legend

| Status | Meaning |
|---|---|
| **Solid** | Hardware fact, upstream/ROCm docs, or fork source code confirms the behavior exists. |
| **Fork-source** | Confirmed in `opengfx1030/vllm-rdna` `rdna_extras` commits (and historical personal-fork SHAs where noted); may still need a fresh `-extras` image build. |
| **Community** | Reported in Discord or by a fork author; plausible but not wiki-verified on our hardware. |
| **Needs verify** | Should be re-tested before treating as guidance (image lag, single-host bench, or opinion). |
| **Opinion** | Subjective quality/speed trade-off from community testing. |

## Global gaps (read first)

| Topic | Status | Notes |
|---|---|---|
| Docker `-extras` images vs extras HEAD | **Needs verify** | Hub **`v0.31.0-extras`** (11 Oct 2026) bakes from `opengfx1030/vllm-rdna` @ `rdna_extras` (commit pin in `docker-bake.hcl`). HEAD after that pin still wants clone + [host venv](../vllm/host-venv.md). Older `v0.27.1-extras*` targets named the removed personal `BlivionIaG/vllm` clone. |
| Performance numbers (tok/s, × speedups) | **Community** | Unless marked **Solid**, treat throughput tables as single-host snapshots. |
| Env-var recipes | **Community** | Common stacks from Discord; A/B on your topology. |
| ROCm 7.2.1+ multi-card RCCL bug | **Community** | `#vllm-rdna` (fork author): stay on **7.2.0** or **7.14.0**. Not an AMD release-note ID |
| gfx1030 official ROCm support | **Solid** | As of the [ROCm 7.14.0 matrix](https://rocm.docs.amd.com/en/docs-7.14.0/compatibility/compatibility-matrix.html) (2026-09-02): **W6800** and **V620** only. RX 6000 Navi 21 cards are the same LLVM target and are not listed |
| Triton on gfx1030 | **Solid** | vLLM README pin is **3.7.1** ([`4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/README.md)). Live bake `base-rocm1020` pins Triton **3.9.0**. [Triton 3.9.0](https://github.com/triton-lang/triton/releases/tag/v3.9.0) (2026-10-27) drops gfx10 and says to use **3.8**. Do not install 3.9+ for the vLLM pin. `#vllm-rdna` (15 Dec): a CI base-image rebuild with newer Triton failed `causal_conv1d` (`unsupported target: 'gfx1030'`). Stay on **3.7.1** / **3.8** |
| `expandable_segments` | **Solid** | Leave unset. [pytorch#207633](https://github.com/pytorch/pytorch/issues/207633) (2026-12-02, gfx1100). Default is False |

---

## vLLM (`vllm/`)

Flash-Next narrative lives in `flash-next.md`, serve commands in `flash-next-serve.md`, and
Flash-Next failure modes in `troubleshooting/vllm-flash-next.md`. Rows below still name the page
they were written against (`recipes.md`, `overview.md`, `configuration.md`).



### `onboarding.md`

| Statement | Status | Verify how |
|---|---|---|
| Hub `v0.31.0-extras` is day-to-day Docker | **Community** | `#announcements` 11 Oct 2026; Hub tags `v0.31.0-extras` / `v0.31.0-extras-rocm7.14.0` dated 11 Oct. Still the published bake after the 1 Nov 0.33 rebase |
| `rdna_extras` HEAD = upstream vLLM 0.34.0 + RDNA port | **Fork-source** | Public README 25 Nov names v0.34.0. 1 Nov rebase was 0.32 then 0.33. Hub bake remains 0.31. |
| Path A 1× also has HEAD Inkling | **Fork-source** | `#195`–`#216`; `RECIPE=inkling2-mini-tp1` / `-tp1-offload`. Not Hub |
| Org GHCR `nightly` | **Fork-source / Needs verify** | `#vllm-rdna` 1 Nov + CI `#151`/`#154`. Tag name from author + workflow. Package may need GHCR auth |
| Path A 27B AWQ docker run | **Community** | Same announcement + prior `#vllm-rdna` day-to-day model pick |
| Path B `serve_rdna.sh` + `PLE=int4` Flash-Next | **Community** | `#announcements` + `#vllm-rdna` Oct 11 launcher example |
| `P2P=0` for hosts without PCIe P2P | **Fork-source** | `tools/rdna/serve_rdna.sh` + `#vllm-rdna` Oct 11 |

### `running.md`

| Statement | Status | Verify how |
|---|---|---|
| Image tag matrix | **Needs verify** | [Docker Hub tags](https://hub.docker.com/r/blivioniag/vllm-rdna/tags) |
| Hub `v0.31.0-extras` | **Fork-source** | `#announcements` 11 Oct 2026 + Hub push 11 Oct 15:14 UTC (same digest as `v0.31.0-extras-rocm7.14.0`). ROCm 7.14 / torch 2.12 / Triton 3.7.1. Flash-Next MTP-2 (BF16 + INT4-disk) served. Still day-to-day after 1 Nov HEAD rebase |
| Org GHCR `ghcr.io/opengfx1030/vllm-rdna:nightly` | **Fork-source / Needs verify** | `#vllm-rdna` 1 Nov + `.github/workflows/docker-image.yml`. First nightly had broken CUDA graphs; 2 Nov PLE fix on HEAD |
| Hub `v0.28.0-extras` | **Historical** | Sep 18 test tag. Prefer `v0.31.0-extras`. Source now `rdna_extra/v0.28.0`. |
| `PYTORCH_ROCM_ARCH` list | **Solid** | `vllm-rdna-docker` build |
| Prefer `--dtype float16` | **Solid** | RDNA2 BF16 limitation |
| Default smoke model `cyankiwi/Qwen3.8-27B-AWQ-INT4` | **Community** | `#vllm-rdna` Sep 13 2026 day-to-day 27B pick |

### `recipes.md`

| Statement | Status | Verify how |
|---|---|---|
| Three stacks (Hub `-extras` / recipe GHCR / Flash-Next fork) | **Community** | `#vllm-rdna` Sep 2026; public READMEs |
| Recipe image `0.27.1-rocm7.2.3-gfx1030` + `preset:` | **Community** | Recipe `containers/README.md` |
| 1× V620: prefer MoE; Flash-Next not 1-card | **Community** | `#vllm-rdna` Sep 13 2026. 23 Nov: HEAD Inkling-2-Mini is an additional 1× MoE path (`#195`) |
| Gemma 4 unfinished on gfx1030 vLLM | **Needs verify** | `#vllm-rdna` Sep 13 — single-thread reports. `#radiance` 12 Dec: Gemma 4 ~26B on Radiance 1× V620 is a different engine — [radiance.md](../radiance.md#gemma4-26b) |
| Flash-Next weights `wtdcode` + `primitive-ai` PLE | **Community** | `#vllm-rdna` Aug 30 / Sep 13 |
| Sep 18 4× serve deltas (7 GiB KV, leftover workers, V2 blocked on Qwen4Exp) | **Community** | `#vllm-rdna` Sep 18 host-venv paste |
| MTP draft experts W4A16 (`quant_mtp_experts.py`) | **Community** | `#vllm-rdna` Sep 18 + overlay README; 3× PP3 tok/s **Needs verify** |
| PP3 `b33f9b6` graph KeyError / 1.5e9 KV | **Needs verify** | `#vllm-rdna` Sep 19 — public overlay patches; not a 7 GiB 4× cap |
| PP3 HEAD `flashnext-pp3` / `flashnext-pp3-mtp2` (`#96` / `#95`) | **Fork-source / Community** | `#96` merged 13 Oct. `#general` 13 Oct author-host 16k/1k: MTP-0 **1848/38** c=1, **771/7.7** c=8; MTP-2 **1866/70.9** c=1, **1071/10.1** c=4. Hub `v0.31.0-extras` lags |
| TP4 cyankiwi AWQ env block | **Community** | `#vllm-rdna` Aug 31 bench paste (paths sanitized) |
| Flash-Next 4× PIECEWISE serve (Sep 17) | **Community** | `#vllm-rdna` — GDN sanitizer `388a61b6f`; ~3331/73 @ 16k/1k c=8 |
| Flash-Next 4× `#17` `FULL_DECODE_ONLY` (Sep 23) | **Community** | Merged `opengfx1030/vllm-rdna#17`; second host confirmed 16k PP |
| Flash-Next vLLM PP4 ~1950 PP / decode collapse | **Needs verify** | `#vllm-rdna` Sep 19 — same host returned to TP4 (~1550 PP; ~30–35 t/s MTP-2) |
| QSA live-context `#15` ~1.8–2.0k PP / ~54–73 TG (TP4 PP1) | **Needs verify** | `#vllm-rdna` Sep 20 author-host table + merged `opengfx1030/vllm-rdna#15`. Sep 21: other 4× hosts on `#15` only got **~1.1–1.45k** PP. The unpublished recovery is **`#17`** (merged 23 Sep) |
| Recipe decode ~40–49 vs ~27 without TunableOp | **Community** | Recipe container README / troubleshooting |
| HI2 `27b-hi2-tp2` second 2× host | **Community / Needs verify** | `#benchmarks` 20 Nov — X99 2× V620, ROCm 7.2.4, MAXBAT=256. 1k c=1 PP **463** / TG **44**; 16k c=1 PP **441** / TG **33**. Decode ~`#171`; prefill not |
| Inkling-2-Mini HEAD recipes | **Fork-source** | Merged `#195`–`#216` 22–25 Nov. Five files after `#208`/`#211`. `#213`–`#216` KV/offload/LoopCD follow-ups. Not Hub. [inkling.md](../vllm/inkling.md) |
| Inkling-2-Mini HI2 3.5 bpw | **Fork-source** | Merged `#240`/`#242` 29 Nov; TP=8 `#248`/`#249` 30 Nov. `inkling2-hi2-tp*` incl. `inkling2-hi2-tp8-rust`. Pack `BlivionIaG/Inkling-2-Mini-HI2-3.5bpw`. Rust recipes are text-only. Not Hub |
| 8× Flash-Next community production snapshot | **Community / Needs verify** | `#benchmarks` 22 Nov (recorded 13 Nov) — 8× V620 dual-PLX, TP=4×PP=2 (26,22), KV 15 GiB, DENSE_INT8 on, 150 W / 1900 MHz. Not the in-tree `24,24` / 13 GiB file |
| 8× Flash-Next 29 Nov retune | **Community / Needs verify** | `#forum` 29 Nov — same host class after `#237`/`#238`/`#239`; W8A8+INT8-only, Triton conv1d, AR 256 KiB. 16k c=1 TTFT ~2.39 s. Not wiki-tested |

### `configuration.md`

| Statement | Status | Verify how |
|---|---|---|
| Recommended env block | **Community** | Discord default stack |
| Custom AR disable vs PIX force | **Community** | `#vllm-rdna` Aug 2026 — pick by P2P topology |
| `VLLM_USE_V2_MODEL_RUNNER` +17% vs V1 | **Community** | `#vllm-rdna` bench comment (`-extras`) |
| `VLLM_USE_V2_MODEL_RUNNER=0` for Flash-Next long prompts | **Community** | `#vllm-rdna` Sep 2026 — stalls/timeouts fixed; ~68 t/s dense INT8 |
| `VLLM_USE_AOT_COMPILE=0` / `VLLM_DISABLE_COMPILE_CACHE=1` | **Fork-source** | Multi-GPU TP workaround |
| CUDA graphs preferred over `--enforce-eager` | **Fork-source** | TP `allow_in_graph` fix; **needs verify** on image |
| `ROCM_ATTN` Triton hang | **Community** | Hours-long compile; use `RDNA_ATTN` |
| Throughput table (277/93/331 tok/s) | **Community** | Fork author, TP4, 4× V620 |
| Docker Compose ~24 t/s TP2 | **Community** | `#vllm-rdna` report |
| Cache sizes ~3 GB / ~700 MB | **Community** | Order-of-magnitude |
| `SAFETENSORS_FAST_GPU=1` | **Community** | `#vllm-rdna` Sep 2026 + AMD optimization docs |
| Flash-Next TP4 `GPU_MAX_HW_QUEUES=4` (`#107`) | **Fork-source** | `#107` 16 Oct; launcher default stays **2**. Neutral with fork kernels off |
| `VLLM_CACHE_ROOT` + compile cache on | **Community** | Flash-Next / recipe startups (~5 vs ~10 min) |
| Flash-Next ~580–700 PP / ~50–53 decode | **Community** | Early Sep recipe; **superseded** by prefill campaign below |
| Flash-Next ~1000–1400 PP / ~53–100+ decode | **Community** | `#vllm-rdna` Sep 4–7 + Sep 13 suite + Flash-Next `RESULTS.md`; host-dependent |
| Flash-Next container ~40 t/s vs llama.cpp ~18–19 | **Community** | `#vllm-rdna` Sep 2026 same-host comparison |
| Intel AutoRound Flash-Next ~962 PP / ~41–56 decode | **Community** | `#vllm-rdna` Sep 10–11 + draft `opengfx1030/vllm-rdna#5`; 4× V620; dirty PR |
| `--max-num-batched-tokens 4096` fixes 128k PP cliff | **Community** | `#vllm-rdna` Sep 11 — 375 → ~950 PP; A/B on your scheduler |
| Intel AutoRound ~75 GB / BF16 PLE ~95 GiB | **Community** | Publisher checkpoint + PR validation notes |
| Quantized group-16 INT4 PLE incoherent | **Needs verify** | Historical `#vllm-rdna` sidecar path — not `#49`. Known-good AutoRound benches used BF16 PLE |
| GDN varlen second-seq output bug | **Fork-source** | `gdn_prefill_o_rdna2.cu` in draft PR #5; concurrent prefill |
| Recipe ports / Hybrid gfx10 opt-in | **Needs verify** | Draft `opengfx1030/vllm-rdna#6` — RDNA2 stays auto default |
| vLLM 0.29 defaults V2 runner | **Community** | `#vllm-rdna` Sep 11 (when Hub day-to-day was still 0.27.1); Sep 18 `rdna_extra/v0.29.0` rebase. Day-to-day Hub is now **`v0.31.0-extras`** — re-A/B V2 on that line. |
| No MTP on Hub `v0.28.0-extras` | **Community** | `#vllm-rdna` Sep 18 — MTP aimed at 0.29 / Qwen4Exp |
| MTP can block int4 PLE fused decode | **Community** | `#vllm-rdna` Sep 18 — A/B MTP off on no-P2P hosts |
| MTP-2 ~0.73–0.85× vs MTP-0 after `700753d9` | **Community** | Author-host 4× W4A16 Flash-Next; `#vllm-rdna` Sep 25 “boots, still a loss”. `30632b2` (27 Sep) lifts c=8 but stays **~0.87×** at 16k |
| ROCR 1.21 idle CPU spin on 7.14 | **Community** | TheRock#7051; patch in Flash-Next fork `ROCR-CPU-FIX.md` |
| EXL3 / Quark on gfx1030 | **Needs verify** | `#announcements` 11 Oct: **EXL3** listed on **v0.31.0** extras / `RECIPE=27b-exl3` — still experimental. Sep 29–1 Oct: mul1 + v0.30 loader on `rdna_extras` HEAD **GPU-run** (215/215; 27B TP=4). Oct 2: mul1-tested only; 3inst untested. Quark still not Hub |
| Intel AutoRound W4A16 Flash-Next | **Community** | `#vllm-rdna` Sep 10–11 — draft PR #5; not in Hub `-extras` |
| Official extras source is `opengfx1030/vllm-rdna` `rdna_extras` | **Solid** | `#vllm-rdna` Sep 2026 move; default branch `rdna_extras`; PRs go to the org. Current Hub extras bakes (`v0.28` / `v0.31`) clone this repo |
| Draft PRs `#5` / `#6` on org extras | **Needs verify** | `#5` AutoRound **closed** unmerged (14 Sep); `#6` recipe ports still open/draft — do not treat as released |
| `opengfx1030/vllm-rdna` ready as published Docker | **Fork-source** | Bake repo `opengfx1030/vllm-rdna-docker`; Hub **`v0.31.0-extras`** published 11 Oct 2026 from org `rdna_extras` |
| Flash-Next source is `rdna_extras` | **Fork-source** | `#vllm-rdna` Sep 14–15 cherry-picks + `#announcements` 11 Oct Hub bake served Flash-Next MTP-2. leapdragon tree is legacy container / docs |
| Org 0.28 rebase / Flash-Next cherry-picks | **Historical** | `#vllm-rdna` Sep 3–15 era; superseded by **v0.31.0** release row |
| Flash-Next KV ~24 GiB ≈ 300k tokens | **Community** | `#vllm-rdna` Sep 14 — 4× 32 GB still tight. Sep 14 “128 GB RAM offload not enough” is the **pre-`#24`** path |
| Flash-Next concurrency splits TG / tanks PP | **Community** | `#vllm-rdna` Sep 14 — ~70–80 t/s total vs ~70 single; PP ~500 |
| 2× V620 Flash-Next: llama.cpp not vLLM | **Community** | `#vllm-rdna` Sep 14 — RAM offload |
| vLLM 3-card → PP=3 (even TP) | **Community** | `#vllm-rdna` Sep 14 |
| Flash-Next V2=0: 100% util / ~40 W stall | **Community** | `#vllm-rdna` Sep 15 — TP4 leapdragon container; MoE wants V1 before 0.29 |
| Flash-Next PP3: leapdragon OK, `rdna_extras` garbage | **Needs verify** | `#vllm-rdna` Sep 15–16 — historical pins. HEAD recipes `#96` supersede leapdragon-only advice |
| Flash-Next PP3 HEAD recipes `#96` / `#95` | **Fork-source / Community** | `#96` merged 13 Oct: `flashnext-pp3` / `flashnext-pp3-mtp2`. `#general` 13 Oct author-host table. Not Hub. `#vllm-rdna` 16 Nov: PP3 not recently re-tested; dense INT8 may misbehave; ROCm 10.1 from-source PP3 gibberish — prefer `nightly-rocm7.14.0` |
| Flash-Next PP3 MTP 0.34 boot `#225` | **Fork-source** | `#vllm-rdna` 26–27 Nov + merged `#225` 27 Nov 06:59 UTC. Symptom `Qwen4ExpMTP needs the target input embedding`. `#217` (`93c59de2`) still fails. Pull after `#225` |
| Flash-Next PP3 `b33f9b6` small-prefill KeyError | **Needs verify** | `#vllm-rdna` Sep 19 — capture sizes `[1,2,4,8]`; NaN+concurrent gone on that pin only |
| Flash-Next FULL graphs corrupt; PIECEWISE holds | **Needs verify** | `#vllm-rdna` Sep 16–17 — TP `rdna_extras`; `--max-num-seqs` 4–6 + batched 2048 |
| Flash-Next 4× PIECEWISE serve ~3331 PP / ~73 TG | **Community** | `#vllm-rdna` Sep 17 — 16k/1k c=8; GDN sanitizer `388a61b6f`; not Hub |
| `VLLM_RDNA_DENSE_GEMV=1` avoids wvSplitK fault | **Community** | `#vllm-rdna` Sep 17 — `wvSplitK_hf_sml_*` after profile; multi-GB coredumps |
| Flash-Next hybrid KV log ~2.5× high | **Needs verify** | `#vllm-rdna` Sep 17 — livelock between real pool and max-model-len |
| `VLLM_USE_BREAKABLE_CUDAGRAPH=1` disables compile | **Community** | `#vllm-rdna` Sep 17 — ~39 vs ~55 t/s A/B |
| Prefix cache 0% before `e45dd5cb` | **Fork-source** | `#vllm-rdna` Sep 17 + `opengfx1030/vllm-rdna` commit; TTFT 12.2s → 0.3s |
| `vllm#55506` port `741e5bc3` | **Fork-source** | V2 mamba spec-decode tables; did not fix V1 0% / `!!!` |
| 3× leapdragon + org MoE HIP overlay | **Community** | `#vllm-rdna` Sep 17–18 — `alanoo81/flashnext-v620-pp3`; ~1078–2493 PP / ~57–63 TG |
| DeepSeek-V4 Flash INT4 + gfx1030 tree | **Needs verify** | `#vllm-rdna` Sep 17 — `yiminyuan` HF + `gfx1030/v0.28.0`; intended TP=4 PP=2. Oct 10: extras DSV4 expected after mixed-stall / CUDA-graph-range fix |
| No Q3 on vLLM Flash-Next | **Community** | `#vllm-rdna` Sep 17 — stay W4A16 / AWQ; EXL3 3bpw experimental |
| `--no-enable-prefix-caching` KV offload non-starter | **Community** | `#vllm-rdna` Sep 16 — QSA/RAM **weight** packs; still prefer prefix cache. Native KV overflow is `#24`, not this |
| Intel AutoRound 32–128k ~1296–1393 PP / ~56–73 TG | **Community** | `#vllm-rdna` Sep 16 — 4× V620; pin `4c67bf6…`; int8 decode-shadow quality |
| QSA live-context bound merged on `rdna_extras` | **Fork-source** | `opengfx1030/vllm-rdna#15` merged 20 Sep 2026; Hub `-extras` lags |
| QSA `#15` combined-stack ~1830–2040 PP / ~54–73 TG | **Needs verify** | PR recorded table + `#vllm-rdna` Sep 20 author-host; **not reproduced** on two other 4× hosts Sep 21 (~1.07–1.45k PP). The unpublished recovery is **`#17`** |
| QSA `#15` public-merge prefill ~1.1–1.45k PP | **Community** | `#vllm-rdna` Sep 21 — two 4× hosts after `#15` only |
| V620 fast stack `#17` merged | **Fork-source** | `opengfx1030/vllm-rdna#17` merged 23 Sep 2026; resident W4A16 + Mamba `#55450` + `FULL_DECODE_ONLY` |
| `#17` 16k PP ~1958 / ~1983; second host ~1984 / ~1985 | **Community** | PR-head table + `#vllm-rdna` Sep 23 confirm after TunableOp regen |
| TunableOp rows locked to rocBLAS hash | **Fork-source** | `rdna_extras/tunableop` README; named profiles `rocm7.14-rocblas5.5` (783) and `rocm10-rocblas5.6` (70, thin); mismatch ~25% PP drop / first GEMM abort |
| `#20` PIECEWISE capture (FULL→piecewise redirect) | **Fork-source / Community** | Merged `opengfx1030/vllm-rdna#20` (24 Sep); decode ~26–34 t/s **while redirect was on** |
| Keep-FULL `FULL_AND_PIECEWISE` (`6c26c78d`) | **Fork-source** | `rocm_full_executes_as_piecewise → False` on `rdna_extras` HEAD; `#vllm-rdna` Sep 24; docs `V620-FULL-AND-PIECEWISE.md` |
| `#19` unquantized MTP drafter load | **Fork-source** | Merged `opengfx1030/vllm-rdna#19` (24 Sep) |
| MTP draft unbreak `700753d9` (amdsmi + local-argmax) | **Fork-source** | `rdna_extras` HEAD 25 Sep; MTP-2 boots, **~0.73–0.85×** vs MTP-0 on author 4× host |
| `rdna_extra/v0.30.0` Qwen4 rebase | **Needs verify** | Branch exists (`#vllm-rdna` Sep 25); tip `f87be4dc` MoE capture-buffer fix. Not the day-to-day Flash-Next line |
| v0.31.0 extras release (`#47` closed) | **Fork-source** | `#announcements` 11 Oct 2026 + Hub `blivioniag/vllm-rdna:v0.31.0-extras` (same digest as `v0.31.0-extras-rocm7.14.0`). `rdna_extras` = upstream vLLM 0.31.0 + RDNA port. Old 0.28: `rdna_extra/v0.28.0`. Author 4× V620 TP=4 Flash-Next AWQ ~2000 PP / 45 (MTP-0) / 69 (MTP-2) TG / ~205 agg @ 8 users. **PP3 recipes (`#96`) are HEAD-only** — not in the 11 Oct Hub bake |
| Swift 1.5 Flash-Next AWQ / AutoRound | **Community** | `#vllm-rdna` Sep 25–27 — public HF packs; 3× ~1300 PP / ~45 TG **Needs verify**; AutoRound is 50-iter light, ~5% faster / more quantized; Sep 27 **looping** on one host |
| GLM-5.3-Flash org `#2` vs community 8× | **Needs verify** | `#2` side branch runtime-unverified; `#vllm-rdna` Sep 30 local 0.30 fork ~32 t/s / 320–500 PP on 8× |
| Host-venv TP=2 cyankiwi 27B AWQ | **Needs verify** | `#vllm-rdna` Sep 26 — one source-build host; 29.5 t/s single / 46.9 t/s ×4 |
| Host-venv TP=2 Qwen3.8-27B fp16 + MTP ~40–48 t/s | **Needs verify** | `#vllm-rdna` Oct 6 — 2× V620; Swift 1.5 27B ~48 / ~70 two-instance |
| `#18` GPTQ `BLOCK_KN_SIZE` 128→256 | **Needs verify** | Open PR; hold for M>32…2048 sweep (`#vllm-rdna` Sep 24) |
| `#22` two-shot `rdna_ar` vs force custom AR | **Fork-source** | Merged 27 Sep; library default still off; A/B topology |
| `#23` PCIe P2P KV disagg prefill/decode | **Needs verify** | Open PR; local PLX-switch split — not a recipe |
| Flash-Next 6× `PP=3`+`TP=2` / `PP=6` | **Needs verify** | `#vllm-rdna` Sep 24 — min 3 cards; no published 6× table |
| Qwen3.8-27B fp16 stock 0.29.0 TP4 W6800X Duo | **Community** | `#benchmarks` Sep 24 — 1k–255k ctx, no MTP; ~1394→560 PP / ~29→19 TG |
| Qwen3.8-27B fp16 vLLM 0.30.0 TP4 W6800X Duo ALU 0.9.4 MTP-2 | **Community** | `#benchmarks` Oct 10 — 512 gen; 1k ~1398 PP / ~66 TG; 255k ~546 / ~32; c=3 1k ~165 agg. Not a V620 recipe |
| Flash-Next vision pixel cap (`max_pixels=1605632`) | **Fork-source** | `rdna_extras` `tools/rdna/serve_rdna.sh` `vision-cap` (old `serve_gfx1030_flashnext.sh` is an alias); `--limit-mm-per-prompt` alone is not enough |
| Flash-Next vision ~15–20 s/image + runtime OOM | **Community** | `#vllm-rdna` / `#general` Sep 21 — works with launcher flags; no reserved vision pool; PP3 especially tight |
| Flash-Next `FULL_AND_PIECEWISE` executes as PIECEWISE on ROCm | **Fork-source (historical)** | Launcher comment 18 Sep 2026 + `#20`-era redirect. **Superseded** on HEAD by `6c26c78d` (`rocm_full_executes_as_piecewise → False`) — prefer `FULL_AND_PIECEWISE` again |
| QSA fused MTP-3 draft decode no gain | **Needs verify** | `#vllm-rdna` Sep 20 — one host; prefill held ~2k |
| INT8 decode shadows excluded from `#15` | **Fork-source** | PR body; Discord ~42 → ~55 t/s without MTP is **Needs verify** / quality risk |
| vllm-rdna-qa playbook | **Needs verify** | `#vllm-rdna` Sep 17 — public repo; maintainer QA only |
| Flash-Next PP3 + MTP on 3× V620 | **Needs verify** | `#vllm-rdna` Sep 15 — leapdragon-era; local int8 patches. Prefer HEAD `#96` recipes |
| Upstream MTP under PP (`vllm#46994`) | **Fork-source / Needs verify** | Merged Sep 2026; absent from Hub **0.27.1** `-extras`. Re-check on Hub **`v0.31.0-extras`** / HEAD (PP3 still Needs verify) |
| `RDNA2W4A16MoEExperts` raises concurrency | **Community** | `#vllm-rdna` Sep 15 — confirm kernel in logs |
| Native RDNA2 FA WIP on Flash-Next HEAD | **Community** | `#vllm-rdna` Sep 15 — A/B `VLLM_USE_RDNA2_FA=0`; Hub `-extras` still uses `1` |
| Flash-Next QSA bypasses FA / `--attention-backend` | **Community / Fork-source** | `#vllm-rdna` 13 Oct — QSA Triton owner; FA not dense-only; full HIP QSA/PLE still open (`#64` backlog). Knobs `VLLM_FA_RDNA2_GQA_MODE` / `VLLM_FA_RDNA2_SPLIT_DECODE` in `rdna_attn.py` |
| `rdna_ar` not a recommended default | **Community** | `#vllm-rdna` Sep 15–24 — prefer simpler `RDNA_AR` over force custom AR; `#22` merged 27 Sep (still default-off); one host crash on force custom AR |
| hippihx kernel zoo | **Needs verify** | `#hippihx` Sep 16 — public repo; not in published images |
| Upstream vLLM KV CPU/SSD offload ~1 t/s | **Community** | `#vllm-rdna` Sep 15 **broken baseline**. Superseded as the gfx1030 path by merged `#24` (next row) |
| RAM KV offload `#24` (~0.4 s / ~190k; ~2.1 s reload) | **Fork-source / Needs verify** | Merged `opengfx1030/vllm-rdna#24` (27 Sep); `#vllm-rdna` Sep 26–27. SSD tier untested. 8 GiB ≈ ~100k **Needs verify**. In Hub **`v0.31.0-extras`** |
| `--kv-offloading-size` RAM parking | **Community / Needs verify** | `#vllm-rdna` Oct 7 — community `--kv-offloading-size 64` (GiB **total** across TP). Storage tier still untested |
| KV offload restore token-repeat loops | **Community / Needs verify** | `#vllm-rdna` 25–26 Oct — loops survived MTP off; 4 h+ clean after KV offload disabled |
| MTP `draft_sample_method=probabilistic` when temp>0 | **Community** | `#vllm-rdna` Oct 8 — required on current `rdna_extras` MTP-2; greedy/local-argmax is the default |
| `PLE_OFFLOAD_PREFAULT=0` low-RAM | **Community / Needs verify** | `#vllm-rdna` Oct 8 — ~22–28% slower vs prefault=1 (prose). Unprefixed overlay name; ~1:2 RAM:VRAM OK; 32 GiB + 2× V620 tight |
| Skinny HIP MoE 9–16 rows `#26` | **Fork-source / Community** | Merged 27 Sep; `VLLM_ROCM_MOE_SKINNY_MAX_M=16`; +11% concurrent regular-text. No single-chat claim |
| MTP draft graph `30632b2` | **Fork-source** | 27 Sep; +18% / +5% at c=8 1k / 16k; still ~0.87× vs MTP-0 at 16k |
| Mixed prefill+decode ~1–6 t/s | **Community** | `#vllm-rdna` Sep 27–29 — decode-only 2 streams OK; mixed cliff. Static `--prefill-schedule-interval` / `--long-prefill-token-threshold` trade PP for mixed decode. Sep 29: **unset** those flags for max single-stream PP |
| Adaptive prefill `#36` (`VLLM_RDNA_DYNAMIC_PREFILL=1`) | **Fork-source / Needs verify** | Merged `opengfx1030/vllm-rdna#36` (5 Oct). Default off. In Hub **`v0.31.0-extras`** (opt-in). `rdna_extras` after `#269` (7 Dec) removed `dynamic_prefill.py`. `flashnext-w8a8-mtp4` uses `DECODE_STALL_MS` |
| wvSplitK vs stacked LLMM1 concurrency | **Community / Needs verify** | `#vllm-rdna` Oct 6 — 4× W6800X Qwen3.8-27B fp16 decode-only; C2 ~40 → ~56 t/s. Keep `VLLM_RDNA_DENSE_GEMV=1` if the Sep 17 fault still hits |
| Qwen3.8-27B fp16 2× V620 TP=2 MTP ~40–48 t/s | **Community / Needs verify** | `#vllm-rdna` Oct 6 — no quant; Swift 1.5 27B tune ~48 single / ~70 two-instance. Not Flash-Next |
| `VLLM_RDNA_MOE_RESIDENT=1` missing tanks Flash-Next PP | **Community** | `#vllm-rdna` Sep 29 — latest extras ~2k → ~1450 PP with resident MoE off; `1` recovered ~2k |
| EXL3 mul1 port `#32` + HEAD loader | **Fork-source / Needs verify** | `#vllm-rdna` Sep 29–30 + `rdna_extras` 30 Sep–1 Oct — mul1 / K=1..8 **GPU-run** (215/215 tests; 27B 3.00 bpw TP=4 graphs). Author-host `74315f4` 1k/512 ~18.9 / ~81.8 t/s; 16k/1k ~13.7 t/s / ~830 PP. Not Hub. Oct 2: HEAD **mul1-tested only**; 3inst untested |
| GLM-5.3-Flash AWQ 8× TP=8 ~32 t/s / 320–500 PP | **Community / Needs verify** | `#vllm-rdna` Sep 30 — `wtdcode/GLM-5.3-Flash-AWQ-W4A16` on a **local 0.30 fork**; 262k + vision; org `#2` still unverified side branch |
| W4A8 vs W4A16 | **Needs verify** | `#vllm-rdna` Sep 29 explore `#9`; Oct 1: **in HEAD** (`W4A8=1`) not much faster (context room). Oct 9: 0.31-line kernel called **somewhat competitive vs W4A16** — not a recipe |
| FA-RDNA2 `#28` / split-decode `#29` | **Needs verify** | `#28` merged 28 Sep **without gfx1030 GPU runs**; `#29` draft, stacked, also untested |
| Two-shot `rdna_ar` `#22` | **Fork-source** | Merged 27 Sep; library default still off; A/B topology |
| `vllm#57160` private pinned CPU KV tensors | **Needs verify** | `#vllm-rdna` Sep 20 — mainline ROCm; gfx1030 follow-through is merged `#24`, not this PR alone |
| LMCache RDNA Docker integration | **Needs verify** | `#lmcache` Sep 23–24: 0.5.6.dev wheel built; official kernels CDNA-only; hybrid Qwen HMA + `LMCacheConnectorV1` not HMA-capable. Still no working compose |
| Upstream vLLM 0.28 / 0.30 gfx1030 support | **Needs verify** | Official 0.28–0.30 still omit Navi 21 (`#general` Sep 22: 0.30 + ROCm 10.0). Keep extras |

### `quantization.md`

| Statement | Status | Verify how |
|---|---|---|
| GPTQ → `RDNA2W4A16LinearKernel` | **Fork-source** | Startup logs |
| AWQ dense → `RDNA2W4A16LinearKernel` | **Fork-source** | Commits `73eb04a`/`5ac31e4`; **needs verify** on image |
| Older AWQ ~4–5 t/s (Triton) | **Community** | True on old images only |
| KV cache prefer float16 | **Opinion** | Community quality / agents |
| `int8_per_token_head` vs fp8 | **Community** | Faster TG than fp8 in limited older `#vllm-rdna` testing; **not** the QSA path |
| QSA / Flash-Next `--kv-cache-dtype fp8` startup fail | **Community** | `#vllm-rdna` Sep 22 — QSA backends unquantized-only + AITER/CDNA gate |
| KVarN | **Community** | Skip for tool calling |
| MTP acceptance ~0.25 | **Community** | Model-dependent |
| MTP-2 hurts high concurrency (35B-A3B) | **Community** | TP4 `#vllm-rdna` 4-cell matrix |
| INT4 vdot2 fp16 dequant | **Solid** | `vllm-rdna` `32d4cd85` `csrc/rocm/q_gemm_rdna2_common.cuh` (`dot22_8_f`, four `__builtin_amdgcn_fdot2`) and `csrc/rocm/qdq_4_rdna2.cuh` |
| Qwen3.8-27B AWQ needs `head_size=256` | **Fork-source** | Same as `fa_rdna2` commit; confirm on image |
| GDN hybrid ~93/331 tok/s | **Community** | Fork author bench |
| EXL3 9B / Quark W4A16 | **Needs verify** | `#vllm-rdna` Sep 2026 — experimental; Sep 19 3inst-only; Sep 24 `v0.29.0` mul1; Sep 29–1 Oct HEAD mul1 GPU-run (27B 3.00 bpw TP=4). Oct 2: mul1-tested only; public `quark75` 27B mul1; calibrated 3inst Flash-Next **untested**. Not Hub |
| INT8 KV (not decode shadows) | **Needs verify** | `#vllm-rdna` Sep 23–24 — community testing; QSA backends still unquantized-only |
| HIP MoE non-deterministic vs Triton | **Needs verify** | `#vllm-rdna` Sep 19 — ~3.5% top-token drift; Sep 30 fp32 deterministic path described as **opt-in** (perf cost); flag name not posted |
| Intel AutoRound W4A16 Flash-Next | **Community** | `#vllm-rdna` Sep 10–11 + draft `opengfx1030/vllm-rdna#5`; Sep 20 QSA `#15` used this pack + BF16 PLE (not `wtdcode` + PLE-quant) |
| Swift 1.5 Flash-Next AWQ first-look ~1300/45 on 3× | **Needs verify** | `#vllm-rdna` Sep 25–27 — public `ukisai` packs; AutoRound 50-iter vs Intel 200; Sep 27 AutoRound **looping** |
| INT8 decode shadows not in QSA `#15` | **Fork-source** | `#vllm-rdna` Sep 20 — excluded from merge; quality loss already noted Sep 16 |
| Asymmetric W4A16 MoE `#98` | **Fork-source** | `#98` merged 14 Oct — native experts for asymmetric compressed-tensors (e.g. `cyankiwi/*-AWQ-INT4`). 8-bit still Triton. Not Hub |

### `fork.md`

| Statement | Status | Verify how |
|---|---|---|
| Fork landscape: official `opengfx1030/vllm-rdna` `rdna_extras`; Hub **`v0.31.0-extras`** current bake; HEAD **0.34** | **Solid** | Org repo + default branch README 25 Nov; `#announcements` 11 Oct Hub bake; `#vllm-rdna` 1 Nov 0.33 rebase then 0.34. leapdragon is legacy container/docs |
| v0.32 / v0.33 rebase + GHCR nightly | **Fork-source / Community** | `#vllm-rdna` 1 Nov + CI `#151`/`#154`. Prefill “better on 0.32” is Community. Not a Hub bump |
| 0.33 PLE CUDA-graph NaN / `!!!!` | **Fork-source** | `#vllm-rdna` 1–2 Nov + public 2 Nov commits. Nightly before the fix is unsafe |
| Consolidation / 0.28 gap audit | **Community** | `#vllm-rdna` Sep 3–7 channel notes; treat as WIP |
| No WMMA on RDNA2 | **Solid** | Architecture |
| Kernel file list | **Solid** | Fork tree (`rdna_extras`) |
| `fa_rdna2` head_size=256 | **Fork-source** | Commit `03b2d91` |
| Public extras `fa_rdna2` dropped FP16 pieces | **Community** | `#vllm-rdna` Sep 22 — maintainer focused on W4A16 validation |
| `2kiss/flash-attention-rdna2` | **Needs verify** | `#vllm-rdna` Sep 22–24 — independent kernel; **stale**; org `fa_rdna2` currently disabled after `#17` |
| GDN decode ~9.3× vs Triton | **Community** | Fork microbench |
| GDN full HIP prefill chain | **Fork-source** | Commits `69d2efe`, `b53a7a2c` |
| TP `allow_in_graph` fix | **Fork-source** | Commit `b583d64` |
| HIP MoE non-deterministic (~3.5% top-token drift) | **Needs verify** | `#vllm-rdna` Sep 19 — Triton MoE bit-identical; Sep 30 fp32 deterministic **opt-in** (perf cost); no public flag name |
| QSA live-context prefill bound | **Fork-source** | Merged `opengfx1030/vllm-rdna#15`; Python-only scoring width change |
| Upstream `vllm#57160` CPU KV offload pin | **Needs verify** | `#vllm-rdna` Sep 20 — mainline, not 0.29; `#24` is the gfx1030-facing follow-through |
| Adaptive prefill `#36` | **Fork-source / Needs verify** | Merged 5 Oct. Hub **`v0.31.0-extras`** (opt-in). HEAD after `#269` removed it |
| MoE expert DRAM cache `#37` | **Needs verify** | Draft `opengfx1030/vllm-rdna#37`; `#vllm-rdna` Oct 4; no gfx1030 tok/s |
| v0.31.0 extras release | **Fork-source** | `#announcements` 11 Oct + Hub `v0.31.0-extras`. Three PLE modes tested. Author Flash-Next benches above. |
| PP3 Flash-Next `#96` / `#95` | **Fork-source / Community** | `#96` merged 13 Oct; `#95` int8 row-chunk shadows. Author-host 16k/1k Community |
| Prefix-cache off `#97` | **Fork-source** | `#97` merged 14 Oct — `ENABLE_PREFIX_CACHING=0` now `--no-enable-prefix-caching` |
| Asymmetric W4A16 MoE `#98` | **Fork-source** | `#98` merged 14 Oct |
| Flash-Next TP4 HW queues `#107` | **Fork-source** | `#107` merged 16 Oct — `GPU_MAX_HW_QUEUES=4`; launcher default 2 |
| rocprofiler register `#108` | **Fork-source / Community** | `#108` merged 16 Oct; `#vllm-rdna` idle ≥1 core/GPU. Distinct from ROCR TheRock#7051 |
| Flash-Next MonoKernel `#94` | **Fork-source** | `#94` merged 16 Oct; `--monokernel` / `VLLM_ROCM_MONO_DECODE=1`; off by default; not Hub; recipes do not enable yet |
| `#94` same-session ITL table (4× TP4) | **Fork-source** | PR body 16 Oct — ITL −6% to −13%; MTP-2 decode tok/s follows acceptance. Use ITL |
| MonoKernel second-host PP cliff / 100% VRAM | **Community / Needs verify** | `#vllm-rdna` 16 Oct — TunableOp suspected; author-host PP stayed >2.1k |
| Flash-Next vLLM 2-card still does not fit | **Community** | `#vllm-rdna` 16 Oct — MonoKernel does not change that |
| Triton 3.9 drops gfx10 (`gfx101x`, `gfx103x`); 3.8 still has them | **Solid** | [Triton 3.9.0 release notes](https://github.com/triton-lang/triton/releases/tag/v3.9.0) (2026-10-27) + `#12042`. Live bake pin stays **3.7.1** / 7.2 pin **3.5.1**. `#vllm-rdna` 17 Oct is the earlier community warning |
| `HSA_KERNARG_POOL_SIZE=262144` ~14 GB host RAM | **Community / Needs verify** | `#vllm-rdna` 17 Oct — TP=8; c=8 16k under 1%. Prefer `HIP_FORCE_DEV_KERNARG=1` |
| PP3 13 Oct table not re-benched after later HEAD | **Community** | `#vllm-rdna` 17 Oct — snapshot, not a current-HEAD guarantee |
| MonoKernel QSA HIP `#126` | **Fork-source** | `#126` merged 18 Oct; `--monokernel` indexer in HIP; default path unchanged |
| Dynamic MTP opt-in `#127` | **Fork-source / Community** | `#127` merged 18 Oct; `#vllm-rdna` 22 Oct leave `num_speculative_tokens_per_batch_size` unset (repeat loops) |
| `rdna_ar` sticky abort `#128` | **Fork-source** | `#128` merged 19 Oct — WEDGED instead of silent RPC timeout |
| HIP set default-on `#130` (closes `#99`) | **Fork-source** | `#130` merged 19 Oct; Flash-Next recipes HIP on; ITL −6 to −8% without `--monokernel`. Not Hub |
| Non-mono graph hang `#131` | **Fork-source** | `#131` merged 19 Oct — no aux-stream SharedExperts in CUDA graphs on gfx10x |
| Flash-Next DFlash2 `#132` | **Fork-source** | `#132` merged 21 Oct; `RECIPE=flashnext-dflash2`; MTP-2 faster in PR A/B. Not Hub |
| DFlash2 vs MTP-2 agentic | **Community / Needs verify** | `#vllm-rdna` 22 Oct — maintainer MTP-2 still ahead; DFlash2 can win short / single-user |
| EXL3 Flash-Next `#117` | **Fork-source** | `#117` merged 17 Oct; `RECIPE=flashnext-exl3` / `PLE=exl3`; MTP=0. Not Hub |
| MTP-2 MonoKernel `#137` | **Fork-source** | `#137` merged 24 Oct — sticky-fault containment; still opt-in `--monokernel`. Not Hub |
| INT4 KV `int4_fp16_block` `#138` | **Fork-source** | `#138` merged 25 Oct — opt-in; native QSA path; other backends refuse. Not Hub |
| INT4 KV QSA stride gate `#226` | **Fork-source** | Merged 27 Nov 09:48 UTC. Accepts QSA `BLNHC` / `slot_outer`. Author-host 4× `flashnext-mtp0` 297,756→864,517 tokens (2.90×), PPL +0.396%, passkey 3/3. Community 3× PP3 ~399k→1.25M / PPL +0.2% / decode ~−8% is **Needs verify**. Not Hub |
| INT4 KV v2 + INT8 KV `#238` | **Fork-source** | Merged 29 Nov 08:25 UTC. `int4_fp16_block` v2 RHT + `int8_fp16_block`. Author-host 4× `flashnext-w8a8-mtp2` INT8 KV 426,661 vs 266,945 FP16 tokens (1.60×). Concurrent INT4 `MAXBAT=4096`. Not Hub |
| INT8-ONLY HIP dequant `#236` | **Fork-source** | Merged 29 Nov 23:20 UTC. `VLLM_RDNA_DENSE_INT8_DEQUANT_HIP` default 1. Author-host PP3 +1.3–2.9% PP. Not a new recipe |
| HI2 Inkling `#240`/`#242` | **Fork-source** | Merged 29 Nov. `inkling2-hi2-tp1` / `-tp2` + Rust siblings. `#vllm-rdna` / `#hi2`. Not Hub |
| HI2 Inkling TP=8 `#248`/`#249` | **Fork-source** | Merged 30 Nov. `inkling2-hi2-tp8-rust`. Author-host Launch80 vs TP=2: 167.3 tok/s decode / 412.6 c=8 / 4437 8k PP. `VLLM_RDNA_AR_HIER=auto`. Not Hub |
| Flash-Next Rust / 2× offload-rust `#239`/`#244`/`#247` | **Fork-source / Needs verify** | Merged 29–30 Nov. `flashnext-tp4-w8a8-rust` / `flashnext-tp2-w8a8-offload-rust`. `#247` W4A8 ping-pong, keep `MAXBAT=4096`. Docker `vllm-rs` is `#245` |
| MoE EP / sqrtsoftplus `#232`/`#234` | **Fork-source** | Merged 30 Nov. Helps DeepSeek-class EP. `dsv4-flash` still Needs verify |
| Opt-in bf16 GEMV `#233` | **Fork-source** | Merged 30 Nov. `VLLM_RDNA2_GEMV_BF16` / `VLLM_RDNA2_ROUTER_GEMV` default 0 |
| W8A8 rotation + MTP4 `#243` | **Fork-source** | Merged 30 Nov 11:45 UTC. `VLLM_RDNA_W8A8_ROT=full`, `VLLM_RDNA_W8A8_EXCLUDE=lm_head`, recipe `flashnext-w8a8-mtp4`. Author-host KL 0.05686→0.03730. Not Hub |
| Prefill TP DBO `#251` | **Fork-source / Needs verify** | Merged 30 Nov 21:37 UTC. `VLLM_RDNA_TP_DBO=1` default off. Long-ctx TP4 +12–13% PP; short 1k c=4/c=8 can lose. `1f74ef02f3` was a 30 Nov tip, not HEAD. As of 2026-12-04 `rdna_extras` is [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123) (`#256`) |
| Flash-Next prefill kernels `#267` (was `#250`) | **Fork-source / Needs verify** | `#250` closed unmerged. Landed as `#267` (6 Dec, `12e29405`). `#262` closed unmerged; mixed-step landed as `#269` (7 Dec). Not a new recipe file |
| Custom IQ2 DeepSeek V4.1 4× / 8× | **Community / Needs verify** | `#vllm-rdna` 30 Nov — custom stack, not `dsv4-flash`. 4× decode 31–43 tok/s, 30k PP ~466; 8× full-weight ~470 PP / ~30 decode |
| ROMED8 P2P + `hipIpcOpenMemHandle` | **Community / Needs verify** | `#motherboard` 30 Nov–2 Dec. 6.8 + ROCm 10.1.0: 12/12 tests pass, then invalid device pointer after DeepSeek V4.1. 7.0.0-42 BadTLP / hang. 1 Dec: Rome 1P multi-root-complex; same-RC ~25.5 GB/s both ways; cross-root reads ~7.5 GB/s |
| Hy4-flash HI2 `#253`/`#258` | **Fork-source / Needs verify** | Merged 2–3 Dec. `#vllm-rdna` 3 Dec community TP=4 serve runs. Recipe `hy4-flash-hi2-tp4-rust`. Author-host 1k PP ~1373–1562 then `#258` +34.9–59.5% PP. Not Hub. Not wiki-tested |
| QSA KV host streaming `#254` | **Fork-source / Needs verify** | Merged 2 Dec. Opt-in `qsa_kv_resident_tokens` default 0. Author-host ~3.93× KV at 262k. Not a recipe default |
| Dense INT8 scratch `#259` | **Fork-source** | Merged 2 Dec. Required after `#252` for `flashnext-w8a8-*` (`ONLY=1`). Not Hub |
| ACS/SR-IOV after CPU/BIOS reset | **Community / Needs verify** | `#vllm-rdna` 2 Dec — hairpinned P2P; Flash-Next TP4 prefill ~2000 tok/s @16k until restored |
| INT4 KV + MonoKernel | **Needs verify** | `#138` documents non-mono QSA; mono combo not claimed |
| INT8 KV restore `#71` | **Needs verify** | Draft; different track from merged `#238` `int8_fp16_block` |
| 27B AWQ W8A8 + Rust recipes `#231` | **Fork-source / Needs verify** | Merged 28 Nov 22:29 UTC. `VLLM_RDNA2_AWQ_W8A8`, `27b-awq-tp2-w8a8` / `27b-*-rust`. Author-host 2× 1k c=1 PP 748.7→1444.6. Not Hub |
| W8A8 asymmetric scale `#237` | **Fork-source** | Merged 29 Nov 02:29 UTC (`#230` closed into it). `VLLM_RDNA_W8A8_ASYM=1` on `flashnext-w8a8-mtp2`. KL vs FP16 0.089→0.061. Not Hub |
| fp16 SSM + W4A8 default `#140` | **Fork-source** | `#140` merged 26 Oct; `27b-awq` `W4A8=1`; author-host 860→1075 PP / 42.5→52.3 agg. Not Hub |
| HP Z6 G4 slot-5 PSP / fan PWM | **Community / Needs verify** | `#motherboard` 18–23 Oct — BIOS factory reset unstuck blowers; slot 5 `PSP load kdb failed!` unresolved |
| DeepSeek-V4 correctness write-up | **Community / Needs verify** | `#vllm-rdna` 21 Oct — community fork of `rdna_extras`; in-tree `dsv4-flash` still Needs verify |

### `fork-progress.md`

| Statement | Status | Verify how |
|---|---|---|
| Kernel pin 4 Dec 2026; progress note 11 Dec 2026 | **Fork-source** | Pin `32d4cd85`. Later merges `#264`–`#270` and `#267`/`#269` are listed and not kernel-re-audited. Branch tip 10 Dec `151e579b` is CI |
| LeapQuant `#168` / `#170` / `#172` on HEAD | **Fork-source** | `#168` 14 Nov recipe; `#170` 15 Nov flag rename; `#172` 16 Nov GDN boot fix. Not Hub |
| HI2 `#171` 27B TP=2 recipes | **Fork-source** | Merged 15 Nov; `27b-hi2-tp2` / `27b-hi2-tp2-mtp2`. 2× only. Not Hub |
| HI2 2× X99 second-host bench | **Community / Needs verify** | `#benchmarks` 20 Nov — `RECIPE=27b-hi2-tp2`, ROCm 7.2.4, MAXBAT=256, PCIe 3.0 x8+x16. Decode ~44 t/s at 1k c=1 vs `#171` ~45; PP/TTFT slower. Not a retraction of the 7.14 scoreboard |
| Hub `v0.31.0-extras` feature set | **Fork-source** | `#announcements` 11 Oct |
| HEAD table (`#94`–`#140`) | **Fork-source** | Merged PR dates on `opengfx1030/vllm-rdna` |
| Open backlog rows | **Needs verify** | Draft/open PRs — not recipes |
| Inkling-2-Mini `#195`–`#216` | **Fork-source** | Merged 22–25 Nov; five recipes after `#208`/`#211`; `#213`–`#216` follow-ups. Not Hub |
| 27B AWQ RDNA2 switches `#217` | **Fork-source** | Merged 25 Nov; `27b-awq` + HI2 MoE dispatch. `RDNA_AR=1`, `AR_MAX_KB` / `ONESHOT_KB` **256**. Author-host 2× c=8 147→190 tok/s. Not Hub. Caps unchanged after `#222` |
| Token-loss contract `#224` | **Fork-source** | Merged 26 Nov 22:16 UTC. Parent `93c59de2`. CI/docs. `#vllm-rdna` same hour. ROCm 7.14.0, torch 2.12.0+rocm7.14.0, Triton 3.7.1 unchanged |
| HIP W8A8 prefill `#221` | **Fork-source / Needs verify** | Merged 27 Nov 05:41 UTC. Opt-in flags default 0. Author 4× 16k PP 2552→3627 and +32.1% c=8 (before `#222` in-tree). Post-rebase +27–35% agg prefill. Recipe `flashnext-w8a8-mtp2` is `#228`. Not Hub |
| Wave-7 BAR1 AR `#222` | **Fork-source** | Merged 27 Nov 00:15 UTC. Does not replace `#217` 256 KiB AR on `27b-awq`. Draft `#223` holds the monokernel split |
| PP3 MTP 0.34 restore `#225` | **Fork-source** | Merged 27 Nov 06:59 UTC. `#vllm-rdna` same window. Pull after this for `flashnext-pp3-mtp2` |
| `flashnext-w8a8-mtp2` + long-ctx receipt `#228`/`#229` | **Fork-source** | Merged 27 Nov. Opt-in recipe; CI enforces ≥64k / passkey on Ready runtime PRs. Not a Hub bake |
| HIP decode `#227` | **Fork-source / Needs verify** | Merged 27 Nov 15:59 UTC. Default on (`DECODE_I8_MAX=32`, `HC_I8_MAX=16`). Author-host 4× Flash-Next MTP-2 c=4 38.1→62.2 tok/s/req. Receipt on ROCm 10.0 / torch 2.13; Flash-Next W4A16 TP4, not Inkling (`#vllm-rdna` 27 Nov). Community 4× HEAD >3k PP / 100–170 TG MTP; 2 agents ~80 tok/s with `#36`. Current tip: pull after `#232`. Not Hub |
| INT4 KV `#226` on HEAD | **Fork-source** | Merged 27 Nov 09:48 UTC. QSA overlap warmup is fixed. See `#138`/`#226` rows above |
| HEAD v0.34.0 | **Fork-source** | Public README 25 Nov names v0.34.0. Hub bake still 0.31. GHCR `:v0.34.0` is 19 Nov pre-Inkling |

### `inkling.md`

| Statement | Status | Verify how |
|---|---|---|
| Native HIP Inkling-2-Mini on HEAD | **Fork-source** | [`#195`](https://github.com/opengfx1030/vllm-rdna/pull/195) 22 Nov; recipes `inkling2-mini-tp{1,2,4}` |
| DSpark / pipelined prefill tile | **Fork-source** | [`#196`](https://github.com/opengfx1030/vllm-rdna/pull/196) 23 Nov; folded by `#208` |
| Recipe fold / TP2-4 DSpark default | **Fork-source** | [`#208`](https://github.com/opengfx1030/vllm-rdna/pull/208) 24 Nov |
| TP2/TP4 NVFP4 K-tails | **Fork-source** | [`#205`](https://github.com/opengfx1030/vllm-rdna/pull/205) 24 Nov + same-morning `#general` |
| DSpark TP1/2/4 numbers | **Fork-source / Needs verify** | [`#207`](https://github.com/opengfx1030/vllm-rdna/pull/207) 24 Nov. Not wiki-tested |
| TP=1 decode / KV `MAXLEN=194000` | **Fork-source** | [`#209`](https://github.com/opengfx1030/vllm-rdna/pull/209) 24 Nov |
| LoopCD opt-in | **Fork-source / Needs verify** | [`#210`](https://github.com/opengfx1030/vllm-rdna/pull/210) 25 Nov; default alpha 0. `#general` 24 Nov paper chat |
| `inkling2-mini-tp1-offload` 16 GiB | **Fork-source** | [`#211`](https://github.com/opengfx1030/vllm-rdna/pull/211) 25 Nov; simulated peak 12.94 GiB; TP>1 refused |
| Offload native copy + prefetch defaults | **Fork-source** | [`#214`](https://github.com/opengfx1030/vllm-rdna/pull/214) 25 Nov |
| TP=2 DSpark `MAXLEN=760000` | **Fork-source** | [`#213`](https://github.com/opengfx1030/vllm-rdna/pull/213) 25 Nov; `ADAPTIVE=1` → 720000 |
| RDNA KV-margin floor 1 GiB | **Fork-source** | [`#215`](https://github.com/opengfx1030/vllm-rdna/pull/215) 25 Nov; TP=1 KV 7.08→9.08 GiB, decode ~55.3 unchanged |
| LoopCD `VLLM_INKLING2_LOOPCD_ENABLE` | **Fork-source** | [`#216`](https://github.com/opengfx1030/vllm-rdna/pull/216) 25 Nov; default 1, set 0 to strip graph launches |
| Author-host tok/s tables | **Fork-source / Needs verify** | PR bodies + `docs/rdna2/inkling2-benchmarks.md`. Not wiki-tested |
| llama.cpp GGUF Q4_K_XL ~90 / ~50 / ~2k PP | **Community / Needs verify** | `#general` 21–22 Nov — 1× V620; not the HIP NVFP4 path |
| HEAD is v0.34.0 | **Fork-source** | Public README 25 Nov. `#vllm-rdna` 24 Nov crash host was still on 0.33 |
| GHCR `:v0.34.0` is pre-Inkling | **Fork-source** | `#198` 24 Nov; git tag 19 Nov. Prefer `:nightly` / `:nightly-0.34.0-rocm7.14.0` |
| Not a 4-card Flash-Next replacement | **Community** | `#general` 23–24 Nov — keep QFN as 4× default; W4A16 quality behind QFN / barely 27B band |
| BetterBench weighted decode ~56 TP1 / ~79 TP2 | **Community / Needs verify** | `#general` 23 Nov BetterBench 0.6.1. Ballpark matches author-host short-agent |
| BetterBench ~92 TP1 / ~109 TP2 | **Community / Needs verify** | `#vllm-rdna` 29 Nov public BetterBench 0.6.1 links on the 0.34 fork |
| Second-host NVFP4 GHCR retest | **Community / Needs verify** | `#vllm-rdna` 29 Nov — stock NVFP4, ROCm 7.14, image at `#231` / `506b34698`, DSpark + DRAFT_VOCAB; faster than an earlier ~400–500 PP try |
| Inkling on Strata uses 2 of 4 GPUs | **Community / Needs verify** | `#strata` 23–26 Nov — still 2-GPU locked; `#vllm-rdna` 29 Nov ~300 PP vs vLLM. Use vLLM HEAD recipes; force FP16 prompt GEMMs |
| HI2 3.5 bpw recipes `#240`/`#242` | **Fork-source** | `#vllm-rdna` / `#hi2` 29 Nov + public PRs. Rust recipes language-model-only |
| HI2 vs NVFP4 Launch80 A/B | **Community / Needs verify** | `#vllm-rdna` 29 Nov — chat misread the compare; do not pick a winner |

### `hy4-flash.md`

| Statement | Status | Verify how |
|---|---|---|
| Native HIP Hy4-flash on HEAD | **Fork-source** | [`#252`](https://github.com/opengfx1030/vllm-rdna/pull/252) / [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) 2 Dec; recipe `hy4-flash-hi2-tp4-rust` |
| Prefill follow-up `#258` | **Fork-source / Needs verify** | Merged 3 Dec as `01ff11c860`. Author-host 1k–128k PP +34.9–59.5%. Not HEAD as of 2026-12-04 (`32d4cd85`, `#256`). Not Hub |
| Community TP=4 serve runs | **Community / Needs verify** | `#vllm-rdna` 3 Dec. Tok/s not wiki-tested |
| Pack `BlivionIaG/Hy4-flash-HI2-3.5bpw` | **Solid** | Public Hugging Face repo |
| Rust / `language-model-only` / DFly N=5 / Engram ~60 GiB | **Fork-source** | `tools/rdna/recipes/hy4-flash-hi2-tp4-rust.env` |
| Not a 4-card Flash-Next replacement | **Community** | Same bar as Inkling — keep QFN as 4× default |

### `qwen4.md` {#qwen4md}

| Statement | Status | Verify how |
|---|---|---|
| Qwen4 recipes after the 4 Dec pin | **Fork-source** | `#264`–`#270` on `rdna_extras`. Not in `32d4cd85`. Not Hub. [qwen4.md](../vllm/qwen4.md) |
| `#264` / `#266` / `#270` author tok/s | **Fork-source / Needs verify** | PR bodies. Not wiki-tested |
| v6 PPL 6.85 vs 7.20 | **Fork-source** | `#270` compares to **pre-`#268`** v5 (7.20), not post-`#268` (6.53) |
| Stock llama.cpp Qwen4 tok/s | **Community / Needs verify** | `#general` 4 Dec. Not a vLLM recipe |
| HI2 v6 `lm_head` quant load fail | **Community / Needs verify** | `#hi2` 10 Dec. Not the published v6 pack |
| HI2 v6.1 not supported on vLLM-rdna | **Fork-source / Community** | `hi2.py` `SPEC_VERSIONS` = 4.0/4.1/5.0/6.0. `#hix2` 13 Dec error on a v6.1 pack. hix2 loads v6.1; vLLM does not |
| BetterBench 1×/2×/4× | **Community / Needs verify** | Public report on tree `6f64da6d` (pre-`#268`) |
| `#benchmarks` 24 Dec 2× V620 Qwen4 HI2 v6 4bpw | **Community / Needs verify** | vLLM TP=2 BetterBench 0.6.1: combined decode **114.1** tok/s, prefill ~**3.0–3.3k**. Not author `#270` 2× 154 tok/s |

### `radiance.md` {#radiancemd}

| Statement | Status | Verify how |
|---|---|---|
| gfx1030 fork, branch `gfx1030`, `#2` 2.9.0 then `#38` v2.10.1 | **Fork-source** | [`opengfx1030/radiance`](https://github.com/opengfx1030/radiance). `#38` merged 17 Dec |
| `i4r` / `i6r` bytes/tok | **Fork-source / Needs verify** | `#1` table is **per rank at TP=4**. Not wiki-tested |
| Inkling load `#3` | **Fork-source** | Merged 11 Dec |
| `tp-wire: wht6` | **Fork-source / Community** | GUIDE.md key. `#radiance` 11 Dec PCIe-limited 4× host. Not a recipe |
| DISAGG prefill/decode split | **Fork-source / Needs verify** | [`docs/DISAGG.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DISAGG.md). `#radiance` 11 Dec: same-engine concurrency still WIP |
| Image/video `#9` Qwen-Image 2.1 Turbo IQ8R TP=2 | **Fork-source / Needs verify** | PR body 2× V620 11.122 s T2I / 17.763 s edit. `#radiance` 11 Dec. Not ComfyUI |
| Radiance DiT / conv2d `#32` | **Fork-source / Needs verify** | Merged 16 Dec (`13d5664c`). Author-host 2× V620 TP2 `qwen-image-2.1-turbo-iq8r.rad` 8 steps: 1024 T2I **15.05 → 9.45 s**. Not a ComfyUI recipe |
| Ming-3.0-TTS `#10` | **Fork-source / Needs verify** | PR: ~2.84 GiB, RTF ~0.47 on 1× V620. Pack `gostar77/ming-3.0-tts-0.5b-bf16-radiance` |
| Launch / spill `#12` (`1258aa28`) | **Fork-source** | Merged 12 Dec. Community 13 Dec 1× benches used this tree |
| Gemma 4 ~26B on Radiance 1× | **Community / Needs verify** | `#radiance` / `#general` 12 Dec decode table. `#radiance` 22 Dec public `quark75/gemma-4-26B-A4B-it-iqr-v4`. Still unfinished on vLLM. Not a recipe |
| Qwen4 IQ4R-V4 1× V620 long context | **Community / Needs verify** | `#benchmarks` 13 Dec + public `davetha/Qwen4-35B-A3B-Radiance-IQ4R-V4` (HF card R9700). MTP 2, kv i8, max-model-len 163840, thinking off. ROCm 10.2 lab bucket. Not a vLLM recipe |
| Qwen4 IQ8R-RTN pack on Radiance | **Community** | `#radiance` 16 Dec named public `StillDeadcode/qwen4-35b-a3b-iq8r-rtn`. No V620 recipe. IQ6R vs IQ8R quality talk is speculation |
| Radiance TP8 `#20` / `#21` / `#23` | **Fork-source / Community** | Merged `#20` 14 Dec onto default `gfx1030` (`1bf3e634`): 8-rank AR + `h256_gqa3_bs4`. Folded `#21` phys8 selftests and `#23` TP8 prefill (ring AR). `#radiance` 13–14 Dec: QFN IQR-v4 started at TP8; concurrency lagged vLLM w8a8. Not a recipe |
| Radiance Flash-Next / Qwen4 prefill `#24` | **Fork-source / Needs verify** | Merged 14 Dec. Author-host 4× V620: QFN IQR-v4 TP4 mean 2K–64K **4394 → 5008** tok/s (+14%). Qwen4-35B bf16 TP4 **6854 → 7320** (+6.8%). Decode c=1 slightly down on QFN. Not wiki-tested |
| Radiance Flash-Next decode `#30` | **Fork-source / Needs verify** | Merged 16 Dec (`b36134d2`). Author-host 4× V620 TP4 P2P-on BetterBench MTP spec=7: single-stream **197.2 → 215.4** tok/s (+9.2%). Prefill ±0.4%. Not wiki-tested |
| Radiance `ngram-placement` | **Fork-source / Community** | Engine key (`disk`/`ram`/`vram`). ARCHITECTURES.md: DeepSeek `disk`. `#radiance` 15 Dec: one TP8 host faster after disk→ram. PLE table can be tens of GiB |
| Radiance `draft-depth-load` | **Fork-source / Community** | `core/config.cpp`. `#radiance` 15 Dec community A/B. Not in the GUIDE key table. Not a recipe |
| Radiance DeepSeek `#26` / `#28` / `#34` | **Fork-source / Needs verify** | `#26` merged 15 Dec (`b19df7eb`): gfx1030 DeepSeek-V4.1-Flash kernels. `#28` merged 16 Dec (`c19d01b9`): Wave 4 IQR-V4 loader, `lane1`, compose `deepseek41-tp4-gfx1030.radiance.yaml`, `docs/DEEPSEEK41-GFX1030.md`. `#34` merged 16 Dec (`db918171`): prefill/decode/collectives/Engram; compose now `tp-wire: exact`, `gpu-headroom-mib: 96`, `RADIANCE_PREFILL_RING_SCALE=1.5`. Pack `Pearcenator/DeepSeek-V4.1-Flash-1214-YOCO-RCO-IQR-V4-RAD`. Official weights `deepseek-ai/DeepSeek-V4.1-Flash-1214` (14 Dec). `#28` author-host 4× V620 P2P-off 150 W: ~31.3 / ~60 c=4 / ~860–867 PP. `#34` author-host 180 W: 16K PP **796.5 → 1334** / c=4 **50.56 → 70.32**. `#radiance` 16 Dec: ~180 GiB DRAM, ~22 s cold load. Not wiki-tested. `#hi2` HI2 2.5–3.0 bpw still unpublished |
| Radiance `#29` W5NL down-proj | **Needs verify** | Merged 16 Dec. PR title: AI-generated, not human-verified. No config change |
| Radiance `#35` Qwen4 16/20-expert routing | **Needs verify** | Open **draft** 17 Dec. PR title: AI-generated, not human-verified. Do not treat as guidance |
| Radiance org GHCR `ghcr.io/opengfx1030/radiance:nightly` | **Fork-source / Needs verify** | `#radiance` 17 Dec + `.github/workflows/docker-image.yml` (`ROCM_VERSION` 10.2.0, `Dockerfile.rdna`). Aliases `:gfx1030`, `:nightly-rocm10.2.0`, `:nightly-2.10.1-rocm10.2.0`. Hub `stilldeadcode/radiance` is not this fork. Anonymous pull not confirmed |
| Radiance Docker `#36` | **Fork-source** | Merged 17 Dec: FFmpeg 9.1, default `WITH_HFGET=1`. Host `amdgpu` only |
| Radiance v2.10.1 `#38` | **Fork-source / Needs verify** | Merged 17 Dec (`12a59566`). Author-host 4× V620 Flash-Next TP4 16K PP **4749.8 → 5252.7** tok/s after `g.chain` IQR prefill fix. ABI 51 |
| Radiance HWS queues `#37` | **Fork-source / Needs verify** | Merged 17 Dec. gfx1030 `num_cp_queues=8`; 8th AQL queue → ~99% idle busy. `queue-reserve: 0` allowed. `RADIANCE_AQL_HIGH_PRIORITY`. Author-host 3-model fleet T2I **9.53 → 7.90 s**. `#144` / `#145` (31 Dec–1 Jan) spare-pool reuse and `queue-reserve: 0` Fleet fix |
| Radiance exact TP4 `#43` / `#44` | **Fork-source / Needs verify** | Merged 18 Dec. `#43` coded-coarse exact AR −68% 16K AR time; `#44` M=9..64 cliffs + wider MTP table. Author-host 4× V620 `tp-wire: exact` i8 KV. Not wiki-tested |
| bakon3 DeepSeek-1214 uncensored `.rad` | **Community / Needs verify** | `#radiance` 17 Dec named `bakon3/DeepSeek-V4.1-Flash-1214-Uncensored-Radiance`. HF card is **R9700**, not V620. Do not copy those tok/s |
| Radiance DeepSeek concurrent-agent stall | **Community / Needs verify** | `#radiance` 17 Dec after `#34`. Multi-agent prefill+decode. Not a recipe |
| Radiance DeepSeek without `spechub` | **Community / Needs verify** | `#radiance` 15–16 Dec: `dflash_couple_propose` `invalid argument` when `spechub` missing. Sample compose includes it. Workaround: rebuild with `spechub`, or `num-speculative-tokens: 0` |
| Radiance `rocprofv3 --kernel-trace` deadlock | **Community / Needs verify** | `#radiance` 14 Dec. Use `rad-kbench` |
| No PP; GLM / ERNIE load gap | **Community / Needs verify** | `#radiance` / `#general` 10 Dec; `#radiance` 14 Dec: never expected. DeepSeek kernel track is merged `#26`/`#28` |
| Community tok/s | **Community / Needs verify** | `#radiance` 9–25 Dec. Not a serve recipe |
| Codeberg `StillDeadcode/radiance` 404 | **Community** | `#radiance` 24 Dec; fetch 25 Dec returned 404. Clone `opengfx1030/radiance` |
| Radiance NemoChonk `#48` | **Fork-source / Needs verify** | Merged 23 Dec. Pack `Crispyginger/NemoChonk-Nano-95B-A7B-Preview-RAD`. Discord tok/s not a recipe |
| Radiance Muse Glimmer `#55` / `#60` | **Fork-source / Needs verify** | `#55` merged 20 Dec TP4 prefill; `#60` merged 21 Dec channel-header leak. Packs `freqmodn/Muse-Glimmer-1.5-30B-iq4r-v4-df2`, `Danielkgr/Muse-Glimmer-1.5-30B-Uncensored-IQ4R-Radiance`. IQ4R vs IQ8R quality is Opinion |
| Radiance vision cache `#41`/`#42`/`#47`/`#50`/`#62` | **Fork-source** | Merged 18–23 Dec. `--vision-cache-mib`; `#62` coalesces duplicate cold encodes |
| Radiance DeepSeek `#53` / `#61` | **Fork-source / Needs verify** | Both **merged** 25 Dec. `#53` BF16 compressor GEMM; `#61` exact IQR MoE prefill. Discord 32K/128K/200K tok/s not a recipe. Follow-ups `#64`/`#65`/`#66`/`#78`/`#83` same window |
| Radiance QFN `#73` | **Fork-source / Needs verify** | Merged 25 Dec (`6b7e23ab`). Author-host 4× V620 200 W P2P-on: 64K prefill **7509.5** tok/s at `4096/2048`, **8347.1** at `16384/8192`; decode greedy **261.1**. `#radiance` 25 Dec one 180 W host ~6.6k PP / ~163–287 TG. Not wiki-tested |
| Radiance Hy4.1-flash `#76` | **Fork-source / Needs verify** | Merged 25 Dec (`1d58ba64`). DFly2.1. Packs `Crispyginger/Hy4.1-flash-INT4-RAD` / `-IQ8R-RAD`. Official `tencent/Hy4.1-flash`. Author-host 4× V620 180 W P2P-off INT4: 4K PP ~2008, c=1 code **74** greedy. Discord ~2k/~100 on 4 cards is Community |
| Radiance v2.13.0 `#79` | **Fork-source** | Merged 25 Dec (`75d3f7ee`). ABI **53**. Keeps `arch/nemochonk`. `#73` opts intended intact |
| Radiance DeepSeek `#81` / `RADIANCE_AQL_CHAIN=0` | **Fork-source / Needs verify** | `#81` merged 25 Dec (`19566f61`): 1214 loads again after `#79`. 8K+ prefill hang **not** fixed; set `RADIANCE_AQL_CHAIN=0`. `#radiance` 25 Dec same hang |
| Radiance HEAD | **Fork-source / Needs verify** | Tip [`696e6c85`](https://github.com/opengfx1030/radiance/commit/696e6c85a4fc011a5bcfa985041fa83c6c4f81f8) (PR `#142`, 2 Jan 2027; includes `#151`). Earlier tip `581a9c1c` (`#146`, 1 Jan). Issue [`#95`](https://github.com/opengfx1030/radiance/issues/95) closed 27 Dec. Silicon locks: rdna-hip-wiki PR `#95` / `#96` / `#97` / `#98`. Not a wiki-tested serve pin |
| Radiance `#144` / `#145` / `#146` | **Fork-source** | `#radiance` 31 Dec–1 Jan + public merges. Spare AQL pool, `queue-reserve: 0` Fleet fix, `qsa_norm_work_pool_tail_{fp8,i8}`. Not a new serve recipe |
| Radiance `#151` i6r/i4r KV | **Fork-source / Needs verify** | `#radiance` 1 Jan + merged [`#151`](https://github.com/opengfx1030/radiance/pull/151). `kv-cache-dtype: i6r` / `i4r` on `mistrallarge5`. PR tok/s/KLD not wiki-tested |
| Radiance `#149` M5N TP4 | **Needs verify** | `#radiance` 1–2 Jan. Open PR. Not the tip |
| Radiance Qwen4 ~300k loops | **Community / Needs verify** | `#radiance` 2 Jan — one host looped ~300k ctx on Radiance Qwen4; vLLM ~400k then compact. Not a pin |
| Radiance weightless `#49` / CAST `#59` | **Needs verify** | Still **open** 27 Dec. `#radiance` / `#general` 26–27 Dec. Not a recipe |
| vLLM Flash-Next PP3 after `#267` | **Community / Needs verify** | `#vllm-rdna` 27 Dec — PP=3 reported broken on `12e29405` (`#267`). No in-tree `VLLM_RDNA_QSA_DENSE_CAUSAL` match. Not a recipe |

### `host-venv.md`

| Statement | Status | Verify how |
|---|---|---|
| 7.2.0 index `download.pytorch.org/whl/rocm7.2`, torch 2.12.0, triton 3.5.1 | **Solid** | `vllm-rdna-docker` `base-rocm720` |
| 7.2.0 host paste also had `triton-rocm==3.7.1` | **Community** | `#general` 1 Aug 2026 |
| 7.14.0 index `repo.amd.com/rocm/whl-multi-arch/`, torch `2.12.0+rocm7.14.0`, triton 3.7.1 | **Solid** | Fork README @ [`4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/README.md). Live `docker-bake.hcl` no longer has `base-rocm714` |
| Published `7.14.0` tag described as PyTorch 2.13.0 | **stale historical README** | Current rocm-base README lists the 7.14.0 tag as legacy torch 2.12.0 / Triton 3.7.1. Live bake is 10.2.0 / torch 2.14.0 / Triton 3.9.0 |
| `pytorch.org/whl/rocm7.14` has no cp312 x86_64 torchaudio | **Community** | `#vllm-rdna` 21 Sep 2026 |
| Device wheels `rocm-sdk-device-gfx1030` + `amd-torch-device-gfx1030` | **Solid** | `Dockerfile.base` `INSTALL_ROCM_SDK_DEVICE=1` |
| Missing device wheels → `hipErrorInvalidImage` on index torch | **Fork-source** | `Dockerfile.base` comment |
| `[device-gfx1030]` is only an extra on multi-arch index wheels | **Solid** | TheRock device extras; source wheels have no such extra |
| From-source gfx1030 wheels: install the `.whl`, no device extra | **Community** | `uv` warning on `~/wheels/rdna2/` (`torch==2.12.0+git6bbd260`) |
| FA allowlist drops gfx1030; Triton FA at runtime | **Solid** | `Dockerfile.base` |
| causal-conv1d pin `4f6ae4e` + `HIP_ARCHITECTURES` | **Solid** | `Dockerfile.vllm` |
| Do not pass `--torch-backend=rocm7.14` | **Community** | That flag selects the PyTorch index that failed on 21 Sep |
| `_rocm_sdk_*` `LD_LIBRARY_PATH` | **Community** | `#vllm-rdna` serve blocks; same dirs as the image `ldconfig` |
| Triton 3.9 drops gfx1030; 3.8 does not | **Solid** | Same release notes as the fork row. Bake pin stays 3.7.1 (7.14) and 3.5.1 (7.2) |

### `serve-scripts.md`

| Statement | Status | Verify how |
|---|---|---|
| `tools/rdna/serve_rdna.sh` is the single entry point; old `serve_gfx1030_*.sh` names are aliases | **Fork-source** | `tools/rdna/` on `rdna_extras` and `rdna_extra/v0.31.0` (moved from `scripts/`) |
| Recipe deltas (`flashnext-mtp2` / `mtp0` / `flashnext` / `flashnext-dflash2` / `flashnext-leapquant-mtp2` / `flashnext-w8a8-mtp2` / `flashnext-w8a8-mtp4` / `flashnext-tp4-w8a8-rust` / `flashnext-tp2-w8a8-offload-rust` / `flashnext-tp4pp2-mtp2` / `flashnext-tp8-mtp2` / `27b-awq` / `27b-awq-tp2-*` / `27b-awq-tp1-rust` / `27b-hi2-tp2*` / `27b-hi2-tp1-rust` / `27b-exl3` / `dsv4-flash` / `inkling2-mini-tp*` / `inkling2-hi2-tp*` / `hy4-flash-hi2-tp4-rust` / `full`) | **Fork-source** | `tools/rdna/recipes/*.env`. `flashnext-dflash2` is `#132` (21 Oct); `flashnext-leapquant-mtp2` is `#168`/`#170` (14–15 Nov); HI2 `#171` (15 Nov); Inkling `#195`–`#216` (22–25 Nov); `#217` 27B AWQ switches; `flashnext-w8a8-mtp2` is `#228`/`#237`/`#243`; `flashnext-w8a8-mtp4` is `#243`; `#231` 27B rust/W8A8 TP=1/2 files; `#239`/`#244`/`#247` Flash-Next rust/offload; `#240`/`#242`/`#248` Inkling HI2; Hy4-flash `#253`/`#258`; 8× files need host `PCI_BUSES`. Hub lags |
| MTP=2 wins at 8×16k/1k c=8; MTP=0 wins at 8×1k/512 c=8 | **Fork-source** | Recipe file comments dated 2026-09-27. Tok/s tables stay on [Flash-Next serve lines](../vllm/flash-next-serve.md) |
| Flash-Next PLE `bf16` / `int4` / `int4-disk` | **Fork-source** | `#announcements` 11 Oct + `serve_rdna.sh` `PLE=`. INT4 table ~30 GB; `#vllm-rdna` Oct 11 corrected inflated ~90 GB host-RAM figure (~35 GB working set). Disk mmap via `VLLM_PLE_CPU_OFFLOAD=1`. Speed at parity on author 4× V620. `#vllm-rdna` 5 Nov: 8× / ~128 GB needed `int4-disk` for TP8 / TP=4,PP=2 — **Community / Needs verify** |
| Drop `VLLM_USE_BREAKABLE_CUDAGRAPH=1` / do not force `VLLM_RDNA_FUSED_HC=0` on Flash-Next | **Community** | `#vllm-rdna` Oct 10 (agent pastes). `dsv4-flash` still sets breakable graphs. |
| `PRINT=1` prints env, command, and TunableOp profile and does not launch | **Fork-source** | `serve_rdna.sh` header; `RECIPE` is an argument, `MODEL` and `VENV` stay required |
| TunableOp auto-select by `librocblas.so.5` hash; `TUNABLEOP_PROFILE` mismatch aborts | **Fork-source** | `tunableop/README.md` + `profiles.json` + `tools/rdna2_028/tunableop_env.sh`: `rocm7.14-rocblas5.5` (783 rows, `f30bb442e9b5`), `rocm10-rocblas5.6` (70, `c27e2252cc7a`) |
| ROCm 10 / rocBLAS 5.6 needs no launcher change; 70-row profile is thin | **Fork-source** | Same helper. Untuned GEMMs use the rocBLAS heuristic. Validated serve numbers are gfx1030 + ROCm 7.14. Extend rows with `tunableop_rows_pipeline.sh` + `verify_tunableop_lookup.py` |
| 27B EXL3 recipe defaults `EAGER=1` and `HIP_VISIBLE_DEVICES=4,5,6,7` | **Fork-source** | `tools/rdna/recipes/27b-exl3.env` (bring-up; second PLX on an 8-GPU chassis) |
| Launcher is foreground (`exec`); stale kill is scoped to `VLLM_CACHE_ROOT` | **Fork-source** | `serve_rdna.sh` + `rdna_kill_stale` in `tools/rdna/rdna_launcher_common.sh` |
| `flashnext-pp3` / `flashnext-pp3-mtp2` | **Fork-source** | `#96` 13 Oct; partition 16,16,16 / 17,17,14. Not Hub. MTP2 needs HEAD after `#225` (27 Nov) |
| `flashnext-w8a8-mtp2` | **Fork-source / Needs verify** | `#228` 27 Nov + `#237` 29 Nov `VLLM_RDNA_W8A8_ASYM=1` + `#243` 30 Nov rotation / `lm_head` exempt. Sources `flashnext-mtp2` + `#221` W8A8 flags. Lossy. Not Hub |
| `flashnext-w8a8-mtp4` | **Fork-source** | `#243` 30 Nov. MTP=4, KV 4 GiB. After `#269`: `DECODE_STALL_MS=285`, `DECODE_SHARE=0.20`, `MTP_DYNAMIC_MODE=adaptive`. Not Hub |
| `inkling2-hi2-tp8-rust` | **Fork-source** | `#248`/`#249` 30 Nov. 8× HI2. Not Hub |
| `ENABLE_PREFIX_CACHING=0` → `--no-enable-prefix-caching` | **Fork-source** | `#97` 14 Oct |
| Flash-Next TP4 `GPU_MAX_HW_QUEUES=4` | **Fork-source** | `#107` 16 Oct; launcher default stays 2 |
| `ROCPROFILER_REGISTER_ENABLED=0` | **Fork-source** | `#108` 16 Oct; `rdna_launcher_common.sh` |
| `EXTRA_ARGS="--monokernel"` / `VLLM_ROCM_MONO_DECODE` | **Fork-source** | `#94` 16 Oct; off by default |

---

## llama.cpp (`llama-cpp/`)

### `building.md`

| Statement | Status | Verify how |
|---|---|---|
| Fedora + ROCm 7.2.0 build | **Solid** | Standard recipe |
| Ubuntu + ROCm 7.14 stock HIP cmake (`GGML_HIP_RCCL` / `GRAPHS` / `NO_VMM`) | **Community** | `#llamacpp` / `#general` Oct 13 — 2× V620 Precision 5820; ~3–6% vs default mainline |
| `--spec-draft-device` on TP2+ | **Community** | Discord pattern |

### `rdna2-benchmarks.md`

| Statement | Status | Verify how |
|---|---|---|
| All benchmark tables | **Community** | Author-reported; run your own before/after |
| Stock vs fork +56.8% (Qwen3.8-27B Q6_K MTP) | **Community** | `#llamacpp` matched A/B, byte-identical outputs |
| Q4_0 / Q8_0 fastest on fork | **Community** | `#harnesses` / `#llamacpp` |
| Long-context quant sweep (Q8 wins) | **Community** | `#benchmarks` Aug 30 — single host |
| Inkling-2-Mini GGUF Q4_K_XL 1× | **Community / Needs verify** | `#general` 21–22 Nov — ~90 t/s @ 4k, ~50 @ 230k, later ~2k PP. Not HIP NVFP4 |
| ROCm 7.1 vs 10.0 Ice Lake sweep | **Community** | Close numbers; prefer 7.14 for RCCL day-to-day |
| Flash-Next ~28 t/s llama.cpp vs ~60 t/s vLLM | **Community** | `#llamacpp` 4× V620 comparison |
| Flash-Next APEX GGUF ~370 PP / ~26 t/s (2× V620) | **Community** | `#llamacpp` Sep 11 — `mudler/Qwen3.8-Flash-Next-APEX-GGUF` |
| Flash-Next Q4 ~6 t/s on 2× V620 (LocalAI) | **Community** | `#llamacpp` Sep 10 — n-gram on NVMe |
| Flash-Next IQ4_XS ~150–200 PP / ~25 t/s (2× V620) | **Community** | `#llamacpp` / `#vllm-rdna` Sep 14–15 — layer split + `--n-cpu-moe` |
| Flash-Next llama.cpp ~300 PP / ~25 t/s “normal” (2×) | **Community** | `#llamacpp` Sep 16 — drops ~200/15 on long ctx |
| Flash-Next MTP needs PR / Unsloth desktop | **Community** | `#llamacpp` Sep 17 — stock / Studio bundled llama.cpp refused MTP |
| Unsloth Studio bundled llama.cpp loads Flash-Next MTP | **Needs verify** | `#llamacpp` Sep 20 — one host; called a same-day bundle fix |
| Flash-Next 4× patched MTP ~400 PP / ~27–45 t/s | **Needs verify** | `#llamacpp` Sep 17 — others call 400 PP low |
| Flash-Next 3× + 32 GB RAM does not load | **Community** | `#llamacpp` Sep 17 — n-gram / host RAM bound |
| Flash-Next 3× + MTP needs ~64 GB RAM | **Community** | `#llamacpp` Sep 17 — later report; SSD offload untested |
| Flash-Next MTP: stock llama.cpp can load when forks refuse | **Needs verify** | `#llamacpp` Sep 18 — single-thread |
| Flash-Next MTP on `markldn` / `okigan` trees, no TP | **Needs verify** | `#llamacpp` Sep 19 — MTP loaded; tensor parallel did not |
| DeepSeek-V4 llama.cpp TP4 ~22 t/s | **Needs verify** | `#llamacpp` Sep 17 — kernel unpublished |
| Flash-Next UD-IQ3_XXS ~530 PP / ~30 t/s (2× V620, stock ROCm) | **Community** | `#general` / `#forum` Sep 15 — official llama.cpp ROCm; ~10 t/s at 80k+; Vulkan ~25% slower |
| Flash-Next AD-4.27 GGUF ~550 PP / ~29–30 t/s (2× V620, no MTP) | **Community** | `#llamacpp` Sep 28–29 — `Navin-Models/Qwen3.8-Flash-Next-Uncensored-AD-4.27-GGUF`; 262k q8 KV; MTP headers failed; PCIe 3.0 host. Sep 30 LocalAI YAML + ISTA-DASLab GSQ-RCO-Coder used on another 2× host |
| Swift 1.5 Flash-Next GSQ-RCO GGUF ~400 PP / ~40 TG (2×, MTP) | **Community** | `#llamacpp` Sep 30 — `ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF`; IQ3_xs + q4_0 ngrams; ~48 GB RAM; batch/ubatch 4k/1k |
| Swift GSQ-RCO IQ3_XXS ~800→650 PP / ~35→20 TG (2×, MTP) | **Community** | `#llamacpp` Oct 2 — same pack IQ3_XXS; `-ot per_layer_token_embd=CPU`; `-c 71680`; 2k/1k; VRAM-bound |
| Flash-Next n-gram table ~50 GB RAM | **Community** | `#llamacpp` Sep 10 — 4× V620 to avoid storage offload |
| PR #10 / #12 status | **Solid** | Both **merged** on `edwinbrowwn/llama.cpp-rdna2` (#10 13 Aug 2026; #12 17 Aug 2026) |
| `stew675/llama-cpp-rdna-boosts` on V620 | **Needs verify** | `#llamacpp` 29 Nov named the repo. README: gfx1030 best-effort. `#llamacpp` 3 Dec: 2× W6800 Pro, Flash-Next slower than vanilla. Not a replacement for `llama.cpp-rdna2` |

### `rdna2-speculative.md`

| Statement | Status | Verify how |
|---|---|---|
| DFlash2 draft Q4_K_M not Q8_0 | **Community** | Discord consensus |
| DFlash2 vs MTP bench (~30 vs ~40) | **Community** | Synthetic bench caveat documented |
| DFlash hurts PP more than MTP | **Community** | `#llamacpp` Aug 28 |
| MTP n=3 often beats n=4 (27B Q8 TP4) | **Community** | Real-prompt A/B; acceptance dropped at n=4 |
| Flash-Next TP experimental / deferred | **Community** | Fork update + forum benches; layer-split only |
| Flash-Next llama.cpp << vLLM | **Community** | `#llamacpp` / forum Sep 2026 — except 2-card / RAM-offload |
| 2× V620 IQ4_XS layer-split + ngram-mod | **Community** | `#llamacpp` / `#vllm-rdna` Sep 14–15 — host-specific `-t` |
| 2× V620 AD-4.27 GGUF ~550 PP / ~29–30 t/s | **Community** | `#llamacpp` Sep 28–29 — no MTP; 262k q8; ISTA-DASLab GSQ pack mentioned, no tok/s |
| `SPEC_SIDECAR=1` MTP path | **Community** | Fork maintainer tip; pull latest |
| Sidecar GGUF identity / Unsloth vs other Q8 | **Community** | `#llamacpp` Sep 2026 — match publisher families |
| DFlash2 aperture violation crash | **Community** | `#llamacpp` Sep 2026 — pull latest / A/B MTP |
| `--spec-draft-p-min` ≠ 0 disarms MTP | **Community** | `#benchmarks` Sep 2026 tip |
| Full DFlash2 TP4 command | **Community** | Author production recipe |
| MTP + LCP prompt-cache position desync | **Community** | `#llamacpp` Sep 10 — HTTP 200 / no tokens; `--ctx-checkpoints 0` does not fix |
| `markldn` / `okigan` MTP trees, no tensor parallel | **Needs verify** | `#llamacpp` Sep 19 — one host |
| Unsloth Studio bundled llama.cpp loads Flash-Next MTP | **Needs verify** | `#llamacpp` Sep 20 — one host; re-try bundled binary first |

### `rdna2-serving.md`

| Statement | Status | Verify how |
|---|---|---|
| Short env stack preferred | **Community** | `#llamacpp` — long `GFX1030_*` lists can clash with RCCL |
| `GGML_HIP_SAFE_STATE_IO=1` FA workaround | **Community** | Fork maintainer note |
| ubatch ~1024 per GPU | **Community** | `#llamacpp` PP tuning tip |
| Docker compose TP2 MTP4 | **Community** | `#llamacpp` example |
| KV checkpoint workaround | **Community** | `--ctx-checkpoints 0` |
| Multi-socket hurts TP | **Community** | Topology advice |
| 160 W / 140 W PSU workaround | **Community** | Transients on TP prefill; miner PSU / P620 cables |
| TP3 driver crash | **Community** | Prefer 2 or 4 GPUs |
| `hipcub-devel` for GPU sampling | **Community** | Forum / `#llamacpp` build note |
| Single V620 Q4_0 ~39–49 t/s (27B) | **Community** | `#llamacpp` Sep 2026 |
| Embedder idle +~40 W/GPU | **Community** | `#llamacpp` — nomic/etc. alongside chat |
| Fork day-to-day on ROCm 7.14 | **Community** | `#llamacpp` Sep 2026 — not mid-7.2.x |
| Concurrent `--parallel` crush (~5–9 t/s) | **Community** | `#llamacpp` Sep 2026 V620 multi-agent |
| Upstream PR #22466 fast tensor loads | **Needs verify** | Community <35 s on 122B-Q4; watch merge |
| Long-ctx prefer Q6+/Q8 | **Opinion** | `#llamacpp` Sep 2026 quality reports |

---

## Reference & troubleshooting

| Area | Status | Notes |
|---|---|---|
| `reference/env-vars.md` tables | **Community** | Cheat-sheet; not exhaustive upstream API |
| `VLLM_PLE_QUANT_DIR` INT4 (`#49` / older mmap) | **Fork-source / Community** | `#49` (11 Oct) on `rdna_extras`: INT4 into upstream pinned storage. Older `700753d9` `mmap`s shards. `#vllm-rdna` Oct 11: on-disk load still WIP |
| `troubleshooting/vllm.md` graph fix | **Fork-source** | Same image-lag caveat |
| `troubleshooting/vllm.md` AMDSMI / missing `render` | **Community** | `#vllm-rdna` Docker compose |
| `tuning/power.md` Fedora path | **Solid** | From `v620_toolbox` powertuning |
| `tuning/power.md` Ubuntu 26.04 path | **Community** | `ubuntu_powertuning/` — validated kernel `7.0.0-30-generic`; re-verify after kernel upgrades |
| `tuning/power.md` Fedora Server 44 / kernel 6.19 | **Community** | Ice Lake 4× V620 host — power floor + 180 W + ~7 W idle |
| `tuning/power.md` / `tuning/p2p.md` idle 8–10 W/GPU; PLX ~75–100 W | **Community / Needs verify** | `#tools` 13 Dec — nvtop/amdtop and wall. 8× + dual PLX idle ~250–300 W excluding the rest of the system |
| `tuning/power.md` V620 slot-power / `setperflevel` | **Community** | `#llamacpp` — TDP from slot, not 8-pin |
| `tuning/power.md` soft unlock (`amd-v620-soft-unlock`) | **Community** | Upstream README + `#general`. OD range **232–275 W**. `--power-floor` accepts **125–232 W**; only **170 W** is tested. Wiki-unverified TFLOPS |
| `setup/hardware.md` prefer soft unlock over W6800 flash | **Community** | Soft unlock keeps 72 CUs; W6800 flash → 54 CU |
| `tuning/ecc.md` two-reboot `ras_enable=0` | **Community** | lunnova on W6800; Discord reports V620 ECC-on (~30 GB). Confirm `rocm-smi` after two reboots |
| `tuning/ecc.md` Vulkan memtest before ECC-off | **Community** | `#general` Sep 23 — quiet dmesg ≠ clean card; leave ECC on if errors |
| `tuning/ecc.md` Flash-Next can trip ECC that 27B misses | **Community** | `#general` Sep 26 — dmesg only on Flash-Next; 5–8 min Vulkan memtest; replacement OK |
| `tuning/ecc.md` extra VRAM holds more MoE experts | **Community / Needs verify** | `#strata` 7 Nov — ECC-off ~2 GB used for resident experts; decode bump unconfirmed |
| `tuning/p2p.md` validation | **Solid** | From `v620_toolbox` on Fedora + AMD CPU |
| `tuning/p2p.md` Ubuntu 26 / 7.0 kernel gap | **Community** | `#vllm-rdna` Sep 24 — validated Pre-7 ≤6.19 or Post-7 ≥7.1; 7.0 not the Fedora recipe |
| `tuning/p2p.md` ~25 GB/s bandwidth | **Community** | Bandwidth ≠ inference speed |
| `tuning/p2p.md` host topology table | **Community** | Dual-socket, gen3 x4, PLX, TP3 — `#general` / `#llamacpp` |
| `tuning/p2p.md` Ice Lake P2P no-op / ~4% regression | **Community** | Ice Lake 4× V620 host — llama.cpp + vLLM |
| `tuning/p2p.md` Intel IOMMU-off breaks P2P | **Community** | Ice Lake host; opposite of some generic docs |
| `tuning/p2p.md` ACS bits / `ACSCtl=0x0019` | **Community / Needs verify** | `#general` 25 Oct — all-off vs leave bits 0/3/4; toolbox “ACS off” can still show `0x0019`. Clearing remaining bits broke V620↔V620 on one host. 31 Oct: adding GPUs in a passthrough VM flipped Request Redirect + Relaxed Ordering; restore stopped IOMMU / card-drop; TP8 still failed. 2 Nov: llama.cpp TP8 held ~99% power without a drop; vLLM TP8 still IOMMU-faulted. 3–4 Nov: Request Redirect hairpins via the root complex (slower P2P, not no P2P); one host reports working VM P2P |
| `tuning/p2p.md` PLX daisy-chain / heatsink fan | **Community** | `#general` PLX 88096 |
| `tuning/p2p.md` PEX88096 8-riser / Huananzhi H12D-8D | **Community** | `#general` Sep 19 + correction 2 Dec — H12D-8D is Huananzhi single-socket 4× x16, not Super Micro dual-SP3 x8x8 |
| `tuning/p2p.md` X570 x8x8 gen4 + single x16 PEX88096 uplink | **Community** | `#general` Sep 21 — cards talk on the switch bus |
| `troubleshooting/llama-cpp.md` RADV crash / AMDVLK slow | **Community** | `#llamacpp` — prefer ROCm for TP |
| `troubleshooting/llama-cpp.md` Windows Unsloth Vulkan | **Needs verify** | `#general` Oct 10 — 2× V620 Q8 ~12–13 t/s |
| `troubleshooting/llama-cpp.md` FA `max_blocks_per_sm` abort | **Community** | head-256 occupancy 0 on gfx1030; q8 KV needs FA |
| `troubleshooting/llama-cpp.md` DAX mmap SVM oops | **Community** | `--no-mmap` mandatory on `dax=always` |
| `troubleshooting/general.md` CPU governor / unsupported AMDGPU punt | **Community** | Flash-Next PP; Polaris/WX4100-in-box ROCm skip; unbind > ROCR_VISIBLE alone |
| `troubleshooting/vllm.md` leftover EngineCore / PleOffloadWorker | **Community** | `#vllm-rdna` Sep 18 |
| `troubleshooting/vllm.md` TunableOp rocBLAS hash lock | **Fork-source** | `#vllm-rdna` Sep 23–24 + `tunableop/` README (named profiles; canonical `f30bb442e9b5`) |
| `troubleshooting/vllm.md` Flash-Next vision pixel-cap / runtime OOM | **Fork-source / Community** | Launcher `max_pixels`; `#vllm-rdna` Sep 21 ~15–20 s/image |
| `troubleshooting/vllm.md` FP8 KV rejected on QSA | **Community** | `#vllm-rdna` Sep 22 — unquantized-only backends + AITER/CDNA |
| `troubleshooting/vllm.md` no-P2P PYNCCL / MTP vs PLE | **Community** | `#vllm-rdna` Sep 18 |
| `troubleshooting/vllm.md` MTP concurrency / PLE stall | **Community** | `#vllm-rdna` — recipe PRs + P2P A/B |
| `troubleshooting/vllm.md` ROCR idle CPU spin | **Community** | TheRock 7.14 / ROCR 1.21 — Flash-Next fork patch |
| `troubleshooting/vllm.md` rocprofiler register idle CPU `#108` | **Fork-source / Community** | `#vllm-rdna` 16 Oct — distinct from ROCR busy-spin; launchers default `ROCPROFILER_REGISTER_ENABLED=0`. Not Hub |
| `troubleshooting/vllm-flash-next.md` PP3 HEAD recipes `#96` | **Fork-source / Needs verify** | `#96` 13 Oct supersedes leapdragon-only “what to do”. 16 Nov: not recently re-tested; 10.1 PP3 gibberish |
| `reference/env-vars.md` `GPU_MAX_HW_QUEUES=4` on Flash-Next TP4 | **Fork-source** | `#107` 16 Oct |
| `reference/env-vars.md` `ROCPROFILER_REGISTER_ENABLED` | **Fork-source / Community** | `#108` 16 Oct |
| `reference/env-vars.md` `VLLM_ROCM_MONO_DECODE` | **Fork-source** | `#94` 16 Oct |
| `reference/env-vars.md` `VLLM_INKLING2_*` | **Fork-source** | `#195`/`#196` recipe defaults; `PREFILL_INT8` changes quality; LoopCD `#210`/`#216`; offload slots `#211`/`#214`; KV floor `#215`; 27B switches `#217` |
| `reference/env-vars.md` `HSA_KERNARG_POOL_SIZE` | **Community / Needs verify** | `#vllm-rdna` 17 Oct — TP=8 ~14 GB; not a 4× recipe |
| `vllm/flash-next-serve.md` MonoKernel `#94` ITL table | **Fork-source** | PR `#94` 16 Oct; Hub lags |
| `vllm/flash-next-serve.md` MonoKernel second-host PP | **Community / Needs verify** | `#vllm-rdna` 16 Oct |
| `vllm/host-venv.md` / `images.md` Triton 3.9 drop | **Solid** (release) | [Triton 3.9.0 notes](https://github.com/triton-lang/triton/releases/tag/v3.9.0): use 3.8 for gfx10. Pin stays 3.7.1. `#vllm-rdna` 15 Dec: newer Triton in a CI base image failed `causal_conv1d` (`unsupported target: 'gfx1030'`) |
| `reference/env-vars.md` `VLLM_FA_RDNA2_GQA_DECODE` | **Fork-source** | launcher `ATTN=fa` sets `1`; not a Flash-Next QSA lever |
| `vllm/quantization.md` asymmetric W4A16 MoE `#98` | **Fork-source** | `#98` 14 Oct; not Hub |
| `vllm/flash-next-serve.md` PP3 HEAD 16k/1k table | **Community** | `#general` 13 Oct author-host; not wiki-tested |
| `troubleshooting/vllm.md` Flash-Next V2=0 long prompts | **Community** | `#vllm-rdna` Sep 2026; Sep 15 100%/~40 W stall |
| `troubleshooting/vllm.md` Flash-Next PP3 `rdna_extras` corruption | **Needs verify** | `#vllm-rdna` Sep 15–16 — leapdragon OK; fresh pull still bad |
| `troubleshooting/vllm.md` PP3 `b33f9b6` graph KeyError | **Needs verify** | `#vllm-rdna` Sep 19 — `[1,2,4,8]` capture; 1.5e9 KV cap; 0% hit-rate log unreliable |
| `troubleshooting/vllm.md` Flash-Next FULL-graph corruption | **Needs verify** | `#vllm-rdna` Sep 16–17 — PIECEWISE workaround |
| `troubleshooting/vllm.md` wvSplitK / `VLLM_RDNA_DENSE_GEMV` | **Community** | `#vllm-rdna` Sep 17 fault + Oct 6 4× W6800X concurrency contrast |
| `troubleshooting/vllm.md` hybrid KV overstated / livelock | **Needs verify** | `#vllm-rdna` Sep 17 |
| `troubleshooting/vllm.md` prefix cache 0% / `e45dd5cb` | **Fork-source** | `#vllm-rdna` Sep 17 + org extras commit |
| `troubleshooting/vllm-flash-next.md` `--enable-prompt-tokens-details` | **Community** | `#vllm-rdna` Oct 7 — DeepSeek / Pi harness 0% is missing metadata, not a dead cache |
| `troubleshooting/vllm-flash-next.md` AutoRound `INCConfig` PLE reject | **Needs verify** | `#vllm-rdna` Oct 12 — latest `rdna_extras`; upstream vLLM #59990 merged; fork cherry-pick queued |
| `troubleshooting/vllm-flash-next.md` FA-RDNA2 partial on QSA | **Community / Fork-source** | `#vllm-rdna` Oct 13 — QSA Triton owner ignores `--attention-backend` |
| `troubleshooting/vllm.md` `--kv-offloading-size` | **Community / Needs verify** | `#vllm-rdna` Oct 7 — 64 GiB total RAM parking; SSD untested |
| `troubleshooting/vllm.md` / Flash-Next KV-restore loops | **Community / Needs verify** | `#vllm-rdna` 25–26 Oct — token-repeat after MTP off; 26 Oct: CPU-RAM KV + prefix cache OK when **disk** KV offload is off |
| `troubleshooting/vllm.md` repeating `!!!!` tokens | **Community / Needs verify** | `#vllm-rdna` 27 Oct — UV >~20 mV or core >~2479 MHz; memtest_vulkan + dmesg ECC. 1–2 Nov: also PLE CUDA-graph freeze on early 0.33 nightly — **Fork-source** |
| `vllm/quantization.md` EXL3 vs AWQ / hi2 | **Community / Fork-source** | `#vllm-rdna` / `#hi2` 27 Oct — EXL3 size/quality, AWQ speed; hi2 `rdna_hint_flex` public. 30 Oct + public README: Hadamard + QAD, quality target, 3 bpw compact maybe aggressive. 1 Nov: public `Qwen3.8-27B-HI2-3.0bpw` (~15 GiB); tool-call weaker than AWQ INT4. 12 Nov: TP4/TP8 hi2 export ranks not shipped. 15 Nov: `#171` merged `27b-hi2-tp2` / `27b-hi2-tp2-mtp2` (2× HEAD; **not** Hub). 20 Nov `#benchmarks`: second 2× host booted the recipe (ROCm 7.2.4; decode ~matched, PP slower) |
| `setup/hardware.md` / `meta/resources.md` YuE2 ROCm V620 | **Community / Needs verify** | `#general` 20 Nov + public `franktheglock/yue2-rocm-v620`. Community ~4× realtime on 1× V620; README 120 s song in ~25 s. 21–22 Nov: early clone `hipErrorIllegalAddress`; public HIP fixes followed — pull latest. `#music-generation` 23 Nov: From Audio analysis + instrumental LoRA on public HEAD. Not an LLM recipe |
| `vllm/quantization.md` oQ6e Flash-Next | **Needs verify** | `#vllm-rdna` 12–15 Nov — public HF `Qwen3.8-Flash-Next-oQ6e*` packs; gfx1030 first inference ~10 tok/s PP; later MLX-side tinkering. 16 Nov: draft `#178` still open; one-host TP8/MTP2 ~680–708 PP / ~68–69 TG — **not** a HIP recipe |
| `vllm/quantization.md` / `flash-next-serve.md` LeapQuant `#168` / `#170` | **Fork-source** | `#168` merged 14 Nov; `#170` 15 Nov replaces env with `--replayssm-state-dtype leapquant` (no alias; launcher exits on old env). Recipe `flashnext-leapquant-mtp2`; packing no-op at block 512. Author-host 1k c=1 −6.6%; 32k c=8 +20% confounded with admission. Not Hub. `#vllm-rdna` 14 Nov: not a portable CUDA/MI300 port |
| `vllm/quantization.md` LeapQuant RFC vs HIP | **Community / Fork-source** | `#general` 12–13 Nov RFC [vLLM #64725](https://github.com/vllm-project/vllm/issues/64725) / [arXiv 2609.38166](https://arxiv.org/abs/2609.38166) is NVIDIA / MI355X. Pre-merge TP4 host: no low-concurrency gain. Retracted “not in `rdna_extras`” after `#168` |
| LeapQuant follow-up `#170` / boot fix `#172` | **Fork-source** | `#170` merged 15 Nov (GPU-validated on Flash-Next TP4). `#172` merged 16 Nov: `#170`+`#171` broke `gdn_attn` import until the fix |
| Flash-Next GGUF `#169`/`#174`/`#177`/`#189` | **Fork-source** | Merged 16 Nov. `RECIPE=flashnext-gguf-mtp0`; Unsloth UD-Q4_K_XL; plugin fork required. Author-host 4× PPL 4.80, 16k TTFT 8.2 s. Not Hub |
| TunableOp rank agreement `#173` | **Fork-source** | `#173` 16 Nov — per-rank CSVs agree; 531 keys used to disagree. Data-only |
| Lean EPLB `#175`/`#176` | **Fork-source** | `#175` TP4/EP4 decode EPLB no-go (0.02–0.19% ITL). `#176` opt-in `VLLM_RDNA_EPLB_STATS_DIR`. Still skip `--enable-eplb` |
| GHCR nightly anonymous pull | **Needs verify** | `#vllm-rdna` 16 Nov maintainer said packages were public; this digest run’s anonymous manifest HEAD still 401 |
| `vllm/host-venv.md` / `setup/installing-rocm.md` ROCm 10 on Ubuntu 26.04 | **Community / Needs verify** | `#vllm-rdna` 29 Oct — `core-10` / `core-10.1` (no `core-7.14`); Triton pin unconfirmed. 30 Oct: 10 ≈ 7.14 for serving; one 10.1 host-venv fail **Needs verify**. 16 Nov: maintainer still not switching vLLM to 10 (no gain); 10.1 from-source PP3 **gibberish**; llama.cpp community **did** see a 10.x bump |
| `setup/host-firmware.md` HP Z6 G4 slot map | **Community / Needs verify** | `#motherboard` 26–29 Oct — slots 2+5 x16, slot 4 x8; hidden BIOS guess for 2nd V620. 7 Nov: same dual-V620 kit POSTed on Z4 G4 with the same BIOS/boot; Z6 G4 still failed |
| `setup/hardware.md` / `host-firmware.md` MZ32-AR0 LRDIMM SKUs | **Community / Needs verify** | `#general` 2 Nov — Gigabyte MZ32-AR0; Samsung `M386A4G40DM0-CPB0Q` (IDT) trains, `…-CPB2Q` (Montage) does not; BIOS rev bumps no help. Community: EPYC wants 3DS/TSV from 128 GB up |
| `setup/host-firmware.md` / `hardware.md` R730 vs SYS-2028GR | **Community / Needs verify** | `#general` 3 Nov — Dell PowerEdge R730 stuck at Enumerating PCIe devices with a V620; BIOS A/B no help. SuperMicro SYS-2028GR then POSTed (Intel GPU tray; 4 dual-slot / 6 with switches; 3D-printed bezels). Dual-socket: keep GPUs on one CPU. 5 Nov: SYS-2028GR cannot boot OS from NVMe — SATA `/boot` |
| `tuning/power.md` V620 dual 8-pin enumeration | **Community** | `#general` 29 Oct — one aux cable can light LEDs without `lspci` |
| `vllm/fork.md` v0.31.0 release | **Fork-source** | `#announcements` 11 Oct + Hub `v0.31.0-extras` + closed `#47`. Author 4× V620 Flash-Next benches. PP3 recipes (`#96`) are HEAD-only |
| `vllm/fork.md` MonoKernel `#94` | **Fork-source** | `#94` merged 16 Oct; not Hub; recipes do not enable |
| `vllm/fork.md` `#126` / `#127` / `#128` / `#130` / `#131` / `#132` | **Fork-source** | Merged 18–21 Oct; Hub `v0.31.0-extras` lags |
| `vllm/fork.md` `#117` / `#137` / `#138` / `#140` | **Fork-source** | Merged 17–26 Oct; EXL3 Flash-Next, MTP mono, INT4 KV, W4A8 default. Not Hub |
| `vllm/fork.md` / `flash-next-serve.md` `#146` TP2 MoE offload | **Fork-source** | `#146` merged 28 Oct; `serve_offload.sh`; author-host 2× V620 16k/1024 ~19.8 / ~26.7 agg. Not Hub. **Needs verify** on a second host |
| `vllm/fork.md` / `flash-next-serve.md` `#168`/`#170`/`#172` LeapQuant | **Fork-source** | `#168` 14 Nov; `#170` 15 Nov flag; `#172` 16 Nov boot fix. Recipe `flashnext-leapquant-mtp2`. Not Hub |
| `vllm/fork.md` / `serve-scripts.md` `#171` HI2 | **Fork-source** | `#171` 15 Nov; `27b-hi2-tp2*`; 2× V620. Not Hub. 20 Nov `#benchmarks` second-host boot is **Community / Needs verify** |
| `vllm/fork.md` / `flash-next-serve.md` GGUF `#169`/`#189` | **Fork-source** | 16 Nov; `flashnext-gguf-mtp0`; plugin fork. Not Hub |
| `vllm/fork.md` / `inkling.md` / `serve-scripts.md` Inkling `#195`–`#216` | **Fork-source** | 22–25 Nov; five recipes after `#208`/`#211`; `#213`–`#216` KV/offload/LoopCD. Not Hub. README 25 Nov v0.34.0. `#general` 23–24 Nov: not a 4-card Flash-Next replacement |
| `vllm/fork.md` / `serve-scripts.md` / `quantization.md` `#217` 27B AWQ | **Fork-source** | 25 Nov; unfused FA prefill / in-place GDN / LM-head GEMV on `27b-awq`. `RDNA_AR=1` and both AR caps 256. Author-host 2× c=8 147→190 tok/s. Not Hub. Caps unchanged after `#222` |
| `vllm/fork.md` / `fork-progress.md` `#224` token-loss contract | **Fork-source** | 26 Nov 22:16 UTC. Parent `93c59de2`. `.github/` + `tools/rdna/check_pr_contract.py`. `#vllm-rdna` same hour. Follow-ups `#228`/`#229` 27 Nov |
| `vllm/fork.md` / `fork-progress.md` / `quantization.md` `#221` / `#222` | **Fork-source / Needs verify** | Merged 27 Nov. `#221` opt-in HIP W8A8 prefill (author 2552→3627 tok/s at 16k, before `#222` in-tree). `#222` Wave-7 BAR1 AR, not the live 256 KiB caps. Recipe `flashnext-w8a8-mtp2` is `#228`. Draft `#223` is the monokernel split. `#vllm-rdna` 27 Nov: W8A8 vs W4A16 felt similar (no bench) |
| `vllm/fork.md` / `fork-progress.md` HIP decode `#227` | **Fork-source / Needs verify** | Merged 27 Nov 15:59 UTC. Default on. Author-host 4× c=4 decode +63%. Community HEAD >3k PP / 100–170 TG. Not Hub |
| `troubleshooting/vllm-flash-next.md` PP3 MTP 0.34 `#225` | **Fork-source** | `#vllm-rdna` 26–27 Nov + merged `#225`. Last-stage embedding missing until HEAD after that PR |
| `troubleshooting/vllm-flash-next.md` INT4 KV overlap `#226` | **Fork-source** | Merged 27 Nov. QSA `slot_outer` accepted. Concurrent INT4 KV on HEAD after `#238` wants `MAXBAT=4096`. Community 3× PP3 numbers **Needs verify** |
| `vllm/fork.md` / `fork-progress.md` / `quantization.md` `#231` / `#237` / `#238` | **Fork-source** | 28–29 Nov. `#231` 27B W8A8 + rust recipes; `#237` W8A8 asym (`#230` closed); `#238` INT4 v2 + `int8_fp16_block`. `#vllm-rdna` same window |
| `vllm/fork.md` / `fork-progress.md` / `inkling.md` `#240`/`#242`/`#236`/`#232` | **Fork-source** | 29–30 Nov. HI2 Inkling recipes; `#236` merged; `#232`/`#234` EP |
| `vllm/fork.md` / `fork-progress.md` / `inkling.md` `#243`/`#247`–`#249`/`#251` | **Fork-source** | 30 Nov. W8A8 MTP4; 2× offload ping-pong; TP=8 HI2; hier AR auto; TP DBO. Open `#250` is not a recipe |
| `tuning/p2p.md` / `troubleshooting/vllm.md` ROMED8 `hipIpc` | **Community / Needs verify** | `#motherboard` 30 Nov–2 Dec |
| `tuning/p2p.md` Rome 1P multi-root-complex | **Community / Needs verify** | `#motherboard` 1 Dec — EPYC 7402 / ROMED8-2T; same-RC ~25.5 GB/s; cross-root reads ~7.5 GB/s. No PCI BDFs |
| `troubleshooting/general.md` single-card PCI drop | **Community / Needs verify** | `#vllm-rdna` 1–2 Dec — PCI lock / “dead” card may be PSU or overheat; isolate one card. `#radiance` 15 Dec: one host recovered after SCLK cap ~2200 MHz even at 150 W |
| `troubleshooting/general.md` Navi 21 GPU reset | **Community / Needs verify** | `#welp` 16–17 Dec — W6800 LXC passthrough: qcm fence / KFD quiesce fail, then KIQ/KCQ fail after warm reboot. Cold PSU cycle 30–60 s. 17 Dec still unresolved; reseat can restore `renderD*` briefly; community prefers VM passthrough + containers inside vs LXC |
| `vllm/hy4-flash.md` / `fork-progress.md` Hy4-flash `#253`/`#258` | **Fork-source / Needs verify** | Merged 2–3 Dec. Recipe `hy4-flash-hi2-tp4-rust`. `#vllm-rdna` 3 Dec. Not Hub |
| `vllm/quantization.md` QSA KV `#254` | **Fork-source / Needs verify** | Merged 2 Dec. Default off |
| `vllm/fork-progress.md` dense INT8 `#259` | **Fork-source** | Merged 2 Dec. W8A8 `ONLY` path |
| `tuning/p2p.md` / `troubleshooting/vllm.md` ACS after BIOS reset | **Community / Needs verify** | `#vllm-rdna` 2 Dec |
| `tuning/p2p.md` / `setup/host-firmware.md` Huananzhi H12D-8D | **Community** | `#general` 2 Dec — not Super Micro dual-SP3 |
| `vllm/fork-progress.md` snapshot | **Fork-source / Community** | 3 Dec Hub vs 0.34 HEAD vs GHCR `#198` vs Inkling `#205`–`#216`/`#240`/`#248` vs `#217` 27B vs `#221`/`#222`/`#227` kernels vs `#226`/`#238` KV vs `#225` PP3 vs `#228`/`#237`/`#243` W8A8 vs `#231`/`#239`/`#244`/`#247` rust vs `#245` Docker vs `#236` dequant vs `#232` EP vs `#251` DBO vs `#252`–`#254`/`#258`/`#259` Hy4/QSA/scratch vs `#224`/`#229` CI vs GGUF `#189` vs EPLB `#175` vs TunableOp `#173` vs drafts `#223`/`#250`/`#262`/`#255`–`#257` |
| `vllm/running.md` / `images.md` GHCR nightly | **Fork-source / Needs verify** | `#vllm-rdna` 1 Nov + CI `#151`/`#154`; `#198` 24 Nov `:nightly-0.34.0-rocm7.14.0`; git-tag `:v0.34.0` is 19 Nov pre-Inkling. Anonymous GHCR pull not confirmed |
| `troubleshooting/vllm.md` 0.33 PLE CUDA graphs | **Fork-source** | `#vllm-rdna` 1–2 Nov + public PLE FULL/PIECEWISE fix |
| `troubleshooting/vllm.md` 0.33 long-run crash | **Community / Needs verify** | `#vllm-rdna` 24 Nov — one ~18 h crash on 0.33 Qwen3.8-27B; HEAD is now 0.34 |
| `vllm/fork-progress.md` draft `#148` | **Fork-source** | `#vllm-rdna` 30 Oct + public draft — tiered KV paging; live paging stalls; not a recipe |
| `troubleshooting/vllm.md` disk KV write-amp / Optane | **Community / Needs verify** | `#vllm-rdna` 30 Oct — terabytes/day NVMe at huge context; prefer U.2/PCIe/DIMM Optane over M10; LMCache NVMe still unused |
| `troubleshooting/general.md` / `tuning/power.md` IOMMU + PSU-group drop | **Community / Needs verify** | `#general` 31 Oct — 8× V620 TP8/load; 6 cards on 1500 W breakout vanished; 2 on workstation PSU stayed. Same day: ACS Request Redirect + Relaxed Ordering flipped on after adding GPUs to a passthrough VM; restore stopped the drop; PP2/TP4 OK, TP8 still broken. 2 Nov: llama.cpp TP8 ~99% power, no drop; vLLM TP8 still faults (load or mid-decode). 4–5 Nov: second dual-PLX host — MTP=2 instant reset vs MTP=0 sustained ~951 W; `pix` is intra-switch; vision-on crashed TP8; `PLE=int4-disk` on ~128 GB. 6–7 Nov `#vllm-rdna`: two Seasonic PX1600 (one per switch, 175 W); BMC silent on hangs; PEX88096 counters not saturating. 7–8 Nov: kernel 7.3.1→7.3.2 reduced load/prefill crashes on one 7.x host; two hosts then held TP8 and TP=4,PP=2 at ~120 W / ~1900 MHz. 15 Nov `#vllm-rdna`: 7.3.3/7.3.4 current (P2P OK, occasional faults); 7.3.2 still had problems |
| `vllm/flash-next-serve.md` HIP defaults `#130` | **Fork-source** | 19 Oct — Flash-Next HEAD recipes HIP on |
| `vllm/flash-next-serve.md` DFlash2 `#132` | **Fork-source** | 21 Oct — MTP-2 still faster in PR A/B |
| `troubleshooting/vllm.md` `rdna_ar` silent hang `#128` | **Fork-source** | 19 Oct |
| `troubleshooting/vllm.md` non-mono graph hang `#131` | **Fork-source** | 19 Oct |
| `troubleshooting/vllm-flash-next.md` dynamic MTP `#127` | **Fork-source / Community** | `#vllm-rdna` 22 Oct — leave schedule off. 25–26 Oct: loops can continue with MTP off if KV offload restore is on |
| `setup/host-firmware.md` HP Z6 G4 PSP / fans | **Community / Needs verify** | `#motherboard` 18–23 Oct |
| `vllm/fork.md` PLE three modes | **Fork-source** | `#announcements` 11 Oct + launcher `PLE=` + `#vllm-rdna` Oct 11 RAM correction |
| `troubleshooting/vllm.md` W6800X Duo ALU 0.9.4 MTP-2 | **Community** | `#benchmarks` Oct 10 — 4× W6800X Duo, vLLM 0.30.0 TP4, Qwen3.8-27B fp16, 512 gen |
| `troubleshooting/vllm.md` dual W6800X Duo 16 Nov | **Community / Needs verify** | `#vllm-rdna` 16 Nov — peak ~72 tok/s, ~40 avg at c=4, PP ~1500 short / ~2330 at 200k ingest. Quant unstated. Not a V620 recipe |
| `vllm/quantization.md` W4A8 somewhat competitive | **Needs verify** | `#vllm-rdna` Oct 9 — 0.31 test line |
| `vllm/quantization.md` W4A8 `#140` author-host table | **Fork-source** | `#140` 26 Oct — 27B 860→1075 PP / 42.5→52.3 agg; Hub may lag |
| `vllm/quantization.md` INT4 KV `#138` / `#226` / `#238` | **Fork-source** | `#138` 25 Oct — `int4_fp16_block`; native QSA; not Hub. `#226` 27 Nov accepts QSA `slot_outer`; 4× 2.90× KV. `#238` 29 Nov v2 RHT + `int8_fp16_block`; concurrent `MAXBAT=4096` |
| `troubleshooting/vllm.md` mixed stall / CUDA-graph range | **Needs verify** | `#vllm-rdna` Oct 9–10 — no public flag; DSV4 expected after |
| `vllm/flash-next-serve.md` DSV4 on extras WIP | **Needs verify** | `#vllm-rdna` Oct 10 — will work after stall fix; stay on yiminyuan tree |
| `vllm/flash-next-serve.md` / `fork.md` DeepSeek V4.1-Flash-1214 + `7mxy/vllm-rdna` | **Community / Needs verify** | Official HF repo Dec 2026. `#vllm-rdna` 14 Dec personal fork of org extras; README 4× V620 IQ2 C1 31.7 / C2 45.8 / 8K PP 525 on ROCm 10.1. Not Hub. `#hi2` 15 Dec HI2 2.5–3.0 bpw unpublished. Radiance `#26`/`#28`/`#34` merged 15–16 Dec — [radiance.md](../radiance.md#deepseek) |
| `llama-cpp/rdna2-serving.md` froggeric tool calls | **Needs verify** | `#general` Oct 9 — OG Qwen3.8 + Open WebUI |
| `troubleshooting/llama-cpp.md` Windows Unsloth Vulkan | **Needs verify** | `#general` Oct 10 — 2× V620 Q8 ~12–13 t/s; check both GPUs / Q4_0 |
| `troubleshooting/llama-cpp.md` V620 not in WSL / Windows P2P CPU fallback | **Needs verify** | `#general` Oct 11 — silent CPU path for GPU↔GPU; install Linux |
| `vllm/serve-scripts.md` launcher `P2P=0` | **Fork-source** | `serve_rdna.sh` on `rdna_extras` + `#vllm-rdna` Oct 11 |
| `vllm/flash-next-serve.md` cyankiwi Flash-Next AWQ incoherent | **Community** | `#vllm-rdna` Oct 11 — prefer `wtdcode` AWQ-W4A16 + primitive-ai PLE |
| `vllm/recipes.md` TP vs PP llama.cpp mapping | **Community** | `#vllm-rdna` Oct 8 — PP≈layer split, TP≈tensor split; can combine |
| `troubleshooting/general.md` unused V620 fan pads | **Community** | `#general` Oct 7 — 4-pad footprint; do not use as PWM (100% / no curve) |
| `vllm/quantization.md` MTP `draft_sample_method` | **Community** | `#vllm-rdna` Oct 8 — `probabilistic` when temperature > 0 |
| `reference/env-vars.md` `PLE_OFFLOAD_PREFAULT` | **Community / Needs verify** | `#vllm-rdna` Oct 8 — overlay/sidecar name; ~25% slower off; not org extras HEAD |
| `choose-a-stack.md` / `meta/resources.md` Strata HIP | **Community / Needs verify** | `#general` Oct 7–8 + public `Niko1221/Strata`. 2× V620 0.1.39+#835/#849 PP jump; 3-card behind vLLM. No serve recipe |
| `choose-a-stack.md` GLM-5.3-Flash not 1-card | **Community / Needs verify** | `#general` Oct 25 — 1× V620 + RAM offload poor fit; Maya ~200/13 stale; public 320B/18B active. 8× recipe already on `recipes.md` |
| `choose-a-stack.md` / `meta/resources.md` Strata 0.1.49.2 DeepSeek engine | **Community** | `#strata` Oct 25 — signed feed has no gfx1030 HIP DeepSeek engine (gfx1200/gfx1201 + CUDA). 10 Nov: stock Strata DeepSeek still “doesn't work on AMD”; V620 path is Maya/Cilla |
| `choose-a-stack.md` / `meta/resources.md` Strata `--calibrate` / Avalon | **Community / Needs verify** | `#strata` 31 Oct–1 Nov — `--calibrate` is the A/B knob; one 4× V620 host used `--prefill-pipe 3072` + `STRATA_SH_STREAM=1`. Avalon is RDNA3-only |
| `choose-a-stack.md` / `meta/resources.md` Strata 2× concurrency | **Community / Needs verify** | `#strata` 3 Nov — 2× V620 extra streams little/no total TG; two streams slower. Second host also a miss |
| `choose-a-stack.md` / `meta/resources.md` Strata `--tune thorough` / Q8 vs Q4 | **Community / Needs verify** | `#strata` 5 Nov — `STRATA_HIP_PROMPT_F16=1` still first (~500→~1000 PP on one host); `--tune thorough` after. 4× Q8 prefill faster than Q4. Older community fork `andrewprock/Strata` `v620-stack-0210-f2-mmq` |
| `choose-a-stack.md` / `meta/resources.md` Strata `v620-gfx1030-tuned` | **Community / Needs verify** | `#strata` 18 Nov + public `andrewprock/Strata` `v620-gfx1030-tuned` / `README-gfx1030.md`. 18 Nov: `STRATA_HC_MIX_H16=1` + `STRATA_PREFILL_MMQ=ON`; author-host 1× V620 IQ3_S Qwen3.8 Flash-Next ~+2% PP vs vanilla 0.2.15-dev. **13 Dec README:** combined daily (upstream `e654c3151` + hix2-based power-strata kernels + F-2) ~**1200–1270** PP / ~**97–103** TG on that 1× IQ3_S host (~**+20%** PP vs previous daily). `#strata` 13 Dec: patch occupancy **72 CU**; earlier kernels targeted **40**. README “V620 40 CU” line is wrong — V620 is 72 CU. `#strata` 22 Dec: ~20% TG from upstream Strata + ~20% PP from the kernel fork on Qwen4-35B-A3B. `#welp` 23–24 Dec: Strata on V620 is mainly Qwen. `#strata` 25 Dec: DeepSeek TP4 IQ2XXS prefill ~470 — **Community**. Not a general gfx1030 port. No wiki serve recipe. Do not copy home paths |
| `choose-a-stack.md` / `meta/resources.md` Strata tool-call recovery | **Community / Needs verify** | `#strata` 7–9 Nov + Strata `docs/DETAILS.md`. `tool_call_recovery` on since 0.2.8. VS Code Copilot + QFN Q8 still dropped calls; pi.dev host had none. No serve recipe |
| `choose-a-stack.md` / `meta/resources.md` Strata 2× QFN ballpark | **Community / Needs verify** | `#strata` 10 Nov — 2× V620 IQ3-class Qwen Flash-Next clustered ~1200–1600 PP / ~40–70 TG with 128 GB DRAM; one Q3 host ~800/40. 11 Nov: OS-level 2 MiB hugepages (`vm.nr_hugepages`) required for stability on one 2× host (Strata 0.2.7 DeepSeek note; not a JSON flag; container untested); that IQ3_S host ~1200–2000 PP / ~50–70 TG. Prefer QFN / q3.8fn over Mix-128G-class DeepSeek packs. 16 Nov: 0.2.14.1 vs 0.2.12 on one 2× V620 POWER8 S822LC IQ4_XS host — 16k PP ~1199→~1286 (2×), ~962→~1043 (1×); decode noise. Not a recipe |
| `choose-a-stack.md` / `meta/resources.md` Strata/Maya Hy4 + Inkling | **Community / Needs verify** | `#strata` 23–26 Nov — Hy4 (quant unspecified) decode ~QFN, prefill ~250 PP 2× / ~525 4×, decode ~45–50 on Maya; hipBLAS ROCm 10 tables no PP gain. 26 Nov: `--layer-split 0` ~350→~475–500 PP on one 4-card host; conversation cache on tmpfs; load stayed on one card. Inkling-2-Mini on Strata still 2-GPU locked |
| `choose-a-stack.md` / `meta/resources.md` Cilla-v620 Maya fork | **Community / Needs verify** | `#general` 9 Nov + public `crispyging/cilla-v620` `release/cilla-v620`. README: DeepSeek-V4.1-Flash-1017, ROCm 7.2.4, Python 3.11, four-V620 opt-in LAUNCHING.md. No wiki serve recipe. Mixed first-tries; 8× untested. `#strata` 10 Nov: 2× V620 + 128 GB DDR4 Maya DeepSeek ~30 t/s / ~200 PP vs ~1.5k Qwen Flash PP on the same host. 11 Nov: Mix-128G-class DeepSeek packs a poor 2× fit; Engram on NVMe can drop decode to single digits |
| hix2 | **Fork-source / Needs verify** | [hix2](../hix2.md). Tag **v0.6.16** (2 Jan 2027, `9d8b03f8`). Inkling HI2 v7 TP>1 refused on **v0.6.11**; boots on **v0.6.13+**. DSpark/MTP on gfx1030 safetensors **Needs verify** (`#hix2` 1 Jan). `#314` closed 26 Dec; current `build.zig` prefers 10.2 then 7.14. Port issues `#302`–`#313`: four still open as of 31 Dec. Not a vLLM recipe |
| `#benchmarks` 24 Dec 2× V620 Mistral-5-Nano HI2 | **Community / Needs verify** | hix2, `BlivionIaG/Mistral-5-Nano-95B-A7B-HI2-v6.2-3.9bpw`. Prefill ~**3991** tok/s at 8k. README has a 2× table — not wiki-tested |
| Strata Qwen4 9–11 Dec | **Community / Needs verify** | `#strata`. Not a recipe. 9 Dec: W6800+V620 Qwen4 Q8 median decode 81.70, 4K prompt 1470.60, 16K 1856.00. 10 Dec: 1× 180 W Qwen4 PP 1487→2485, Flash-Next IQ4_XS 1040→1301, decode ~100. 11 Dec: 2×, 8 concurrent, Mix-33G [`orcarouter/Qwen4-35B-A3B-abliterated-GGUF`](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF), decode ~100–120, prefill up to ~2600 |
| Radiance / Qwen4 / fs KV / host↔switch gen3 | **Community / Needs verify** | [radiance.md](../radiance.md), [qwen4.md](../vllm/qwen4.md). `#vllm-rdna` 4 Dec filesystem KV tier is not a recipe. `#general` 5–7 Dec: Tyan S8030 class uplink pinned to PCIe gen3. `#vllm-rdna` 4 Dec: ROCm **10.2** stays a lab bucket; pin remains 7.14 |
| `vllm/fork.md` / `fork-progress.md` RidgeFill `#155` | **Fork-source** | Public `#155` + `#vllm-rdna` 4–6 Nov. `VLLM_RDNA_RIDGEFILL` defaults off; quality gate not met 6 Nov; not a recipe |
| `troubleshooting/vllm-flash-next.md` 8× PLE disk / vision TP8 | **Community / Needs verify** | `#vllm-rdna` / `#general` 5 Nov — Tyan S8030 ~128 GB needed `PLE=int4-disk`; vision-on crashed TP8. 6 Nov: TP8 expected better decode, TP=4,PP=2 better prefill. HEAD now ships `flashnext-tp8-mtp2` / `flashnext-tp4pp2-mtp2` (replace `PCI_BUSES`). 7–8 Nov: two hosts held both layouts at ~120 W / ~1900 MHz; `--enable-eplb` 64 redundant experts ate ~200–250k KV. 9 Nov: 8 and 32 replicas still not worth the KV loss (~1M tokens; one card ~24% busier). 10 Nov: freeze-after-soak to reclaim KV; linear layout ~20–25% imbalanced. 12 Nov: the "400B activation traces" phrase had no definition and was removed from the troubleshooting page. Local rebalance evened per-card power — local WIP. 22 Nov `#benchmarks` (recorded 13 Nov): community production TP=4×PP=2 (26,22) KV 15 GiB DENSE_INT8 150 W/1900 MHz numbers — **Community / Needs verify** |
| `tuning/p2p.md` dual-PEX88096 counters | **Community / Needs verify** | `#vllm-rdna` 7 Nov — inter-switch uplink not saturating; latency/DMA lead. `#other` 5 Nov — P2P config same as no-switch |
| `tuning/p2p.md` PCIe 10-bit / ARI / `pci=pcie_bus_perf` | **Community / Needs verify** | `#general` 7 Nov — 10-bit+ARI no token gain; one switch drop was loose SlimSAS; `pci=pcie_bus_perf` instead of forced MRRS/MPS |
| `vllm/recipes.md` / `serve-scripts.md` HEAD 8× `flashnext-tp4pp2-mtp2` / `flashnext-tp8-mtp2` | **Fork-source / Community** | In-tree recipes; host-specific `PCI_BUSES`. `#vllm-rdna` 15 Nov community 8× TP=4×PP=2 (26,22) AWQ MTP-2 at 150 W / 1900 MHz — not the `24,24` file. `#benchmarks` 22 Nov (recorded 13 Nov) production table — same host class, DENSE_INT8 on, KV 15 GiB |
| `vllm/recipes.md` / `choose-a-stack.md` 2× 16 GB RAM → 27B | **Community** | `#vllm-rdna` 5 Nov — Flash-Next PLE+experts want tens of GB DRAM |
| `vllm/host-venv.md` Gentoo 4× Flash-Next compile | **Community / Needs verify** | `#general` 9–10 Nov — Gentoo compiled `rdna_extras` and served recommended Qwen3.8-Flash-Next-AWQ-W4A16 on 4× V620 / EPYC 7663 / 128 GB. First-run tok/s not a recipe |
| `tuning/power.md` 8× 2100 MHz / separate 750 W circuit | **Community / Needs verify** | `#general` 9 Nov — third 750 W PSU on another circuit unblocked 2100 MHz burn; Octominer x12 load-share; 15 A / 120 V 80% derate. 10–11 Nov: balance breakout **strips**; same host still wobbled on 750 W load-share, then held on **1200 W HP server PSUs** even at 150 W. Not a wiki default |
| `troubleshooting/vllm-flash-next.md` DENSE_INT8 looping ~70k | **Community / Needs verify** | `#vllm-rdna` 4 Nov — `VLLM_RDNA_DENSE_INT8_ONLY` looping at ~70k on one 4× host |
| `vllm/fork-progress.md` 4× HEAD 1k/512 decode A/B | **Community / Needs verify** | `#vllm-rdna` 4 Nov — one host 122→~150 t/s; author expected ~90–100. Mixed RDNA2+3 not a wiki path |
| `llama-cpp/rdna2-serving.md` froggeric Qwen Jinja | **Needs verify** | `#vllm-rdna` Oct 8 + public `froggeric/Qwen-Fixed-Chat-Templates`; `#general` Oct 9 tool calls |
| `vllm/recipes.md` 3× MoE HIP overlay | **Community** | `#vllm-rdna` Sep 17–18 — public temp repo |
| `vllm/recipes.md` DeepSeek-V4 Flash | **Needs verify** | `#vllm-rdna` Sep 17 — not Hub |
| `setup/hardware.md` no NVIDIA+V620 TP | **Community** | `#general` Sep 17 — mixed prefill collapsed |
| `vllm/recipes.md` 4× PIECEWISE Flash-Next serve | **Community** | `#vllm-rdna` Sep 17 — host venv, not Hub |
| `troubleshooting/vllm.md` native KV RAM offload `#24` | **Fork-source / Needs verify** | `#vllm-rdna` Sep 26–27 + merged `vllm-rdna#24` (27 Sep); Sep 15 ~1 t/s is the broken baseline |
| `troubleshooting/vllm.md` mixed prefill+decode / `#26` / `30632b2` / `#36` | **Community / Fork-source** | `#vllm-rdna` Sep 27–29 static flags; `#36` merged 5 Oct (opt-in dynamic). Sep 29 unset flags for max PP + resident MoE PP drop |
| `tuning/p2p.md` 5-slot PCIe switch ATX Printables | **Community** | `#other` Sep 30 — public model 1860633; mechanical mount only |
| `vllm/recipes.md` GLM-5.3-Flash 8× local 0.30 fork | **Community / Needs verify** | `#vllm-rdna` Sep 30 — `wtdcode` AWQ; org `#2` unverified |
| `vllm/recipes.md` 2× fp16 27B MTP / Swift 1.5 27B | **Community / Needs verify** | `#vllm-rdna` Oct 6 — not Flash-Next Swift |
| `vllm/quantization.md` EXL3 mul1 GPU-run on HEAD | **Fork-source / Needs verify** | `rdna_extras` 30 Sep–1 Oct + `#vllm-rdna` Sep 30 |
| `troubleshooting/vllm.md` TORCHINDUCTOR_CACHE_DIR | **Fork-source** | EXL3 `74315f4` — `VLLM_DISABLE_COMPILE_CACHE` does not clear it |
| `troubleshooting/vllm.md` GLM vision MIOpen per-size compile | **Community** | `#vllm-rdna` Sep 30 — conv-as-matmul workaround |
| `llama-cpp/rdna2-serving.md` LocalAI AD-4.27 YAML | **Community** | `#llamacpp` Sep 30 — 2×; context 229376 |
| `llama-cpp/rdna2-speculative.md` Swift GSQ-RCO GGUF | **Community** | `#llamacpp` Sep 30 — ~400/40 on 2× MTP; Oct 2 IQ3_XXS ~800→650 / ~35→20 |
| `llama-cpp/rdna2-serving.md` Swift IQ3_XXS llama-server | **Community** | `#llamacpp` Oct 2 — 2×; paths generalized |
| `vllm/quantization.md` EXL3 mul1-only + W4A8 in HEAD | **Community / Needs verify** | `#vllm-rdna` Oct 1–2 — 3inst untested; Oct 1 W4A8 not a speed win; Oct 9 0.31-line kernel more competitive (**Needs verify**) |
| `vllm/serve-scripts.md` TunableOp 4-card / 8× local rows | **Community** | `#vllm-rdna` Oct 1 — 783-row set is 4-card 7.14; other rocBLAS needs local tune |
| `setup/hardware.md` ComfyUI / image-video bf16 | **Community** | `#general` Sep 28 — no native BF16; HIP emulates; prefer fp16/int8 |
| `troubleshooting/vllm.md` `vllm#57160` pinned CPU KV | **Needs verify** | `#vllm-rdna` Sep 20 — mainline; `#24` is the fork follow-through |
| `troubleshooting/general.md` 120 mm Makerworld ducts / 80 mm 7k | **Community** | `#general` / `#other` Sep 27–28 |
| `vllm/recipes.md` 3× PP3 + MTP VRAM squeeze | **Needs verify** | `#vllm-rdna` Sep 15 — local patches |
| `setup/hardware.md` V620 vs 32 GB MI50 more PP less TG | **Community** | `#general` Sep 15 — first-pass A/B |
| `setup/hardware.md` 16 GB MI50 PP slow | **Community / Needs verify** | `#general` 24–25 Nov — not a gfx1030 recipe |
| `setup/host-firmware.md` GpuMMIOFix every-boot remap | **Needs verify** | `#motherboard` Sep 15–16 — suggested for WS-Z270 ReBAR |
| `troubleshooting/vllm.md` 128k PP cliff / batched-tokens 4096 | **Community** | `#vllm-rdna` Sep 11 — Intel AutoRound draft |
| `troubleshooting/vllm.md` shm_broadcast / Triton vs RCCL | **Community** | `#vllm-rdna` Sep 7 — wait + cache; stay on 7.14 |
| `troubleshooting/llama-cpp.md` DFlash2 / sidecar / concurrent | **Community** | `#llamacpp` Sep 2026 |
| `troubleshooting/llama-cpp.md` MTP LCP position desync | **Community** | `#llamacpp` Sep 10 — `ctx_dft` / M-RoPE `X < Y` |
| `troubleshooting/general.md` V620 thermals / graphene pads | **Community** | `#general` Sep 2026 — mixed repaste reports |
| `vllm/overview.md` MoE sweet spot / Flash-Next needs 4 cards | **Opinion** | `#general` Sep 2026 workload consensus |
| `tuning/power.md` 8× @ 180 W ≈ 1440 W + HELA 2050 | **Community** | `#forum` Sep 2026 build notes |
| `tuning/power.md` 1600 W for 5× stock 250 W; 1200 W tight for 4× | **Community** | `#general` Sep 22–23 — 0.7 A blowers OK at 180 W; ~86 °C at 250 W |
| `vllm/recipes.md` 3× overlay unmaintained / KV dump loops | **Community** | `#general` Sep 23 — cap ~3 agents on long ctx; ~45 t/s / ~1100 PP on one 3-card host |
| `tuning/power.md` 180 W token-cost economics | **Community / Needs verify** | `#llamacpp` vs stock 250 W. `#general` 19 Dec + public `quark-stack/amd-v620-power-limit-llm`: 1× V620 Radiance sweep still picks **180 W** (Qwen4 decode −1.3%, Gemma 4 −3.6%; prefill ~−12%). amdgpu-dkms 7.2.3 patch is not the toolbox in-tree path |
| `tuning/power.md` 4× MoE TP4 wattage sweep | **Community / Needs verify** | `#vllm-rdna` 18 Nov — c1 decode ~30–42 W, flat ~131 tok/s from 125 W; prefill ~1724→~2495 tok/s to 250 W. Efficiency peaks at 120 W floor. Not a tok/s recipe |
| `tuning/power.md` 6.1 `power1_cap` write without toolbox | **Community / Needs verify** | `#general` 17 Oct — Debian 12.12 / kernel 6.1 accepted 180 W; `power1_cap_min` stayed 0; temps down. Not a 120 W floor unlock |
| `tuning/power.md` 6.7+ sysfs power-limit ignore | **Community** | `#general` 17 Oct + r/linux_gaming share; maintainer toolbox still works on 7.x |
| `tuning/p2p.md` SlimSAS / passive riser notes | **Community** | `#general` cabling |
| `tuning/p2p.md` external Xpander / narrow uplink | **Community** | `#general` Sep 2026 — long-ctx collapse |
| `tuning/p2p.md` layer vs tensor split explainer | **Community** | `#benchmarks` Sep 2026 |
| `setup/installing-rocm.md` avoid mid-7.2.x (e.g. 7.2.4) | **Community** | Same RCCL pin as 7.2.1+; prefer 7.2.0 or 7.14.0 |
| `setup/installing-rocm.md` / `troubleshooting/general.md` hipBLASLt gfx1030-unified | **Community / Needs verify** | `#general` / `#strata` 24–26 Nov — rocBLAS workaround still stands; public `BlivionIaG/rocm-libraries` `gfx1030-unified` (Tensile) exists. Not a Hub bake. vLLM Inkling recipes skip rocBLAS |
| `setup/hardware.md` W6800 BIOS on V620 → 54 CU | **Community** | `#general` Sep 2026 PSA — stay on stock V620 VBIOS |
| `setup/hardware.md` stock V620 VBIOS 500 vs 600 | **Community** | `#vllm-rdna` 9 Nov — `113-D6030500-100` (Apr) vs `113-D6030600-100` (Jun); mixed OK; perf tables identical; `rocm-smi --showvbios` / `amdvbflash -s` dump only. Public D60306 archive `baldpope/uncategorized` `amd_v620/` |
| `setup/host-firmware.md` Dell Precision MMIO High / `mmiohsize` | **Community** | `#motherboard` / `#general` Sep 12–14 2026 — dump your own UEFI; 0x03 vs 0x04 |
| `setup/host-firmware.md` T7820 4× V620 + PEX880xx POSTed after SR-IOV off | **Needs verify** | Single-host `#motherboard` Sep 14 2026 — board-specific hidden vars |
| `setup/host-firmware.md` CMOS loss re-enables SR-IOV / disables ReBAR | **Community** | `#general` Sep 23 — MMIO / missing GPUs until BIOS restored |
| `setup/host-firmware.md` / `tuning/p2p.md` CMOS VT-d off halves Strata PP | **Community / Needs verify** | `#bios` 27 Nov — Z4 G4 CMOS reset disabled Intel VT-d and dropped `STRATA_HIP_PROMPT_F16=1`; Strata prefill halved until both restored |
| `setup/host-firmware.md` 256 GB MMIO window for 4× V620 | **Community** | `#motherboard` — 64 GB too small; no known 128 GB option |
| `tuning/p2p.md` 4-slot vs 5-slot PLX card width | **Community** | `#general` Sep 12 2026 |
| `tuning/p2p.md` 5 GPUs → TP=4 + 1 standalone | **Community** | `#general` Sep 11 2026 |
| `troubleshooting/llama-cpp.md` lemonade-sdk M-RoPE A/B | **Needs verify** | `#llamacpp` Sep 13 — one host; not the RDNA2 fork |
| `troubleshooting/general.md` blower vs unducted 120 mm | **Community** | `#general` Sep 13 2026 |
| `troubleshooting/general.md` 9733 / Thingiverse 7296707 + PWM hub | **Community** | `#general` Oct 4–6 — 9733 loud with pulse PWM or Molex-at-100%; EFH-08E12W-JP01 + Arctic ACFAN00351A + CoolerControl; SUNON PF97331B1 + SilverStone CPF04 quieter path; Molex-for-four **Needs verify**. `#motherboard` 30 Nov — HP Z4 G4 9733 lower card high 80s; curve above 70 °C; EFH-08E12W-JP01 86 °C at 250 W / ~10 °C cooler at 180 W |
| `setup/host-firmware.md` H12D POST loop / SR-IOV + ReBAR + CSM | **Needs verify** | `#general` Oct 6 — codes `95, DE, AD, DF, 36, 05, 37`; then POSTed. Single-host. 8 Nov: Huananzhi H12D-8D standoffs under upper DIMMs; EPYC socket retorque restored a dead channel. 2 Dec: H12D-8D is not a Super Micro dual-socket SKU |
| `setup/host-firmware.md` ASUS Pro WS X299 SAGE II 4× V620 | **Needs verify** | `#general` 15 Nov — would not POST; community A/B CSM off / SR-IOV off / MMIO |
| `setup/host-firmware.md` Dell PowerEdge R540 + PEX88096 | **Community / retracted** | `#general` 31 Dec 2026 POSTed 2×; **2 Jan 2027** same reporter: root-port MMIO window still too small, VFs still mapped, Precision 7920 dump edits no help. Not a recipe |
| `troubleshooting/general.md` `HSA_ENABLE_SDMA=0` gfx1030 queue stall | **Community / Needs verify** | `#strata` 31 Dec + [TheRock#9306](https://github.com/ROCm/TheRock/issues/9306). 2× V620 pipelined decode. Not a vLLM/Radiance recipe |
| `troubleshooting/general.md` Printables 1907717 / Thingiverse 7395267 | **Community** | `#general` 28–29 Dec — BFB0712HF blower; 80 mm dual-V620 shroud |
| `troubleshooting/general.md` IO-bracket vents starve PLX | **Community / Needs verify** | `#homelab` 30 Dec — sealing V620 bracket holes (not heatsink intake) thermal-cycled a PEX88096 |
| `hix2.md` Inkling-2-Mini HI2 v7 TP | **Fork-source / Community** | `#hix2` 1 Jan 2027. `v0.6.11` 2× V620: `UnsupportedHi2V7TpSharding` at TP>1. `v0.6.13`: Inkling boots TP=2; DSpark/MTP logged `speculator=none`. `v0.6.16` implements v7 TP in `decode.zig`. gfx1030 DSpark **Needs verify**. TP=1 `ShapeMismatch` on v0.6.11 Needs verify |
| `choose-a-stack.md` 2× / 4× first models | **Community / Needs verify** | `#general` 1 Jan 2027 — 4× Radiance QFN or Mistral-5-Nano; Qwen4 for TP2 |
| `troubleshooting/general.md` SUNON 1.6 A / back-of-die | **Community** | `#general` / `#motherboard` 1–2 Jan 2027 — do not power SUNON PF97331B1 from a 1 A mobo header; V620 heat from back of die |
| `meta/resources.md` TensorFold ROCm `#389` | **Needs verify** | `#tensorfold` Oct 4–6 + public `ashhart/TensorFold#389` (draft `--backend rocm`). RDNA2 is FP16 `v_dot2`, not WMMA. Community: not faster than vLLM. Oct 6: Python engine frozen; ROCm path moving to Zig. No wiki serve recipe |

### `setup/host-firmware.md`

| Statement | Status | Verify how |
|---|---|---|
| Dell Precision MMIO High / `mmiohsize` 0x03 or 0x04 | **Community** | `#motherboard` / `#general` Sep 12–14 — dump your own UEFI |
| T7820 4× V620 + PEX880xx POSTed after SR-IOV off | **Needs verify** | Single-host `#motherboard` Sep 14 — board-specific |
| CMOS / BIOS loss re-enables SR-IOV / disables ReBAR | **Community** | `#general` Sep 23 — fewer GPUs / MMIO errors until settings restored |
| 256 GB MMIO window for 4× V620 | **Community** | `#motherboard` — 64 GB too small |
| GpuMMIOFix OS BAR remap | **Needs verify** | `#motherboard` Sep 15–16 — typically every boot |
| HP Z4 G4 32-bit MIMO + ReBAR + `pci=realloc=off` | **Needs verify** | `#motherboard` Sep 16 — Xeon W-2133; Linux reallocates 64 GB VRAM. 7 Nov: dual V620 kit that failed Z6 G4 POSTed on Z4 G4 with the same BIOS/boot. 10 Nov: W-2133 → W-2235 unlocked 2933 MHz DDR4 (same DIMMs); informal Maya DeepSeek A/B prefill low 200s→~300, decode low 20s→~30–40 |
| HP Z6 G4 blower PWM + slot-5 PSP kdb | **Needs verify** | `#motherboard` 18–23 Oct — factory reset unstuck fans; second V620 in slot 5 unresolved. 29 Oct: slots 2+5 x16 / slot 4 x8; hidden BIOS guess. 7 Nov: still not a dual-V620 Z6 path |
| H12D V620 POST loop; SR-IOV off + Above 4G + CSM off + ReBAR on | **Needs verify** | `#general` Oct 6 — one host; menu-level, not Dell hidden vars |
| Dell PowerEdge R540 2× V620 + PEX88096 | **Community / retracted** | `#general` 31 Dec POSTed 2×; 2 Jan same reporter: MMIO window too small, 12 VFs still mapped. Not a recipe |

---

## Checklist before production

1. `docker pull` latest `-extras` image; confirm fork commit in build metadata.
2. Grep logs for `Using RDNA2W4A16LinearKernel`.
3. Try CUDA graphs before `--enforce-eager`.
4. One matched A/B on your hardware.
5. Update this page when you confirm or refute a claim.

See [Contributing](../meta/contributing.md) and [Wiki structure](../meta/structure.md).
