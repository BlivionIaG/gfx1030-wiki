# vLLM forks (RDNA2 / gfx1030)

> **WIP:** Kernel behavior below is traced to **fork source commits**; published `-extras` Docker images
> may lag HEAD until rebuilt. See [Verification status](../reference/verification.md#vllm-forkmd).

## Fork landscape {#fork-landscape}

`#vllm-rdna` (Sep 2026): the **official** gfx1030 vLLM source is the shared-org repo. File new PRs and
issues there. Flash-Next work lives on `rdna_extras`. Published
Docker Hub **`v0.31.0-extras`** landed 11 Oct 2026 and is still the **day-to-day** extras bake.
`#vllm-rdna` (1 Nov 2026): `rdna_extras` HEAD rebased through **v0.32.0** then **v0.33.0**
(Qwen4 readiness). Public README (25 Nov) now names upstream **v0.34.0**. Clone HEAD or
pull the org GHCR nightly — do **not** treat Hub 0.31 as 0.33/0.34.

| # | Repo / branch | Role | Use it when… |
|---|---|---|---|
| **Official** | [`opengfx1030/vllm-rdna` @ `rdna_extras`](https://github.com/opengfx1030/vllm-rdna) (default) | Hand-written **RDNA HIP kernels** + dispatch. Moved from the old personal `blivioniag/vllm` `rdna2_extras` line (repo **404** today). **HEAD is vLLM 0.34.0** as of 25 Nov 2026; Hub bake is still **0.31.0**. Old 0.28 line is `rdna_extra/v0.28.0` | Clone, contribute, track HEAD |
| **Flash-Next (older container)** | [`leapdragon/vllm-rdna2-qwen`](https://github.com/leapdragon/vllm-rdna2-qwen) (e.g. `rdna2/qwen38-flash-next`) | Older Flash-Next **container** + [docs/rdna2](https://github.com/leapdragon/vllm-rdna2-qwen/tree/rdna2/qwen38-flash-next/docs/rdna2). Day-to-day kernels / Hub bake live on org `rdna_extras` / **`v0.31.0-extras`**; this tree still receives occasional commits (last push 11 Oct 2026) | Existing GHCR / compose that still points here; `docs/rdna2` references |
| **Historical** | `blivioniag/vllm` @ `rdna2_extras` (public repo **gone**) | Predecessor of the official repo. Do **not** file new PRs here | Comparing old commit SHAs only; current Hub extras bakes clone the org repo |

**Day-to-day serving:** pull [`blivioniag/vllm-rdna`](https://hub.docker.com/r/blivioniag/vllm-rdna)
**`v0.31.0-extras`** (`#announcements` 11 Oct 2026). **Source of truth** for new kernel work is
[`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras` (**v0.34.0**
as of 25 Nov). Older Hub tags stay for A/B. Org GHCR now exists:
`ghcr.io/opengfx1030/vllm-rdna:nightly` (and `:nightly-0.34.0-rocm7.14.0`) — [Running](running.md#ghcr-nightly).

Companion (not an engine fork): [`leapdragon/vllm-rdna2-recipe`](https://github.com/leapdragon/vllm-rdna2-recipe)
(mirror [`opengfx1030/vllm-rdna2-recipe`](https://github.com/opengfx1030/vllm-rdna2-recipe))
collects compose/env recipes and open PRs (concurrent MTP, etc.). Wiki entry point:
[Recipes](recipes.md). `#vllm-rdna` (Sep 2026): the Flash-Next author treats the **recipes**
repo as a **parts pile** (less active new work). Day-to-day Flash-Next optimization lives on
org **`rdna_extras`** (Hub **`v0.31.0-extras`**); Concurrent-MTP PRs on the recipes repo are
still worth cherry-picking into that stack.

### Progress snapshot {#progress-snapshot}

For a dated **Hub vs HEAD vs backlog** table (MonoKernel, HIP defaults, PP3,
INT4 KV, W4A8, 0.33/0.34 rebase, GGUF, Inkling-2-Mini, open drafts), see
**[Fork progress](fork-progress.md)** (25 Nov 2026). The chronicle below keeps
per-PR detail.

### Consolidation status (Sep 3–26 2026) {#consolidation-status}

`#vllm-rdna` / public merges chronicle — expect this to move quickly:

| Track | Status |
|---|---|
| **0.28 rebase** on `opengfx1030/vllm-rdna` | **Historical** (Sep 2026). Shipped as Hub `v0.28.0-extras`; day-to-day is now **0.31** (`rdna_extras`). Old line kept at [`rdna_extra/v0.28.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.28.0). |
| **Flash-Next → org cherry-picks** | `#vllm-rdna` Sep 14–15: leapdragon Flash-Next work landed in `rdna_extras`. `#announcements` (11 Oct 2026): Hub **`v0.31.0-extras`** serves Flash-Next MTP-2. Prefer org HEAD / that Hub tag over older leapdragon GHCR. Earlier review-only PR [`#1`](https://github.com/opengfx1030/vllm-rdna/pull/1) was the first `rdna_ar` pass. |
| **Intel AutoRound / FP16 Flash-Next** | [`opengfx1030/vllm-rdna#5`](https://github.com/opengfx1030/vllm-rdna/pull/5) — **closed** (still draft, **not merged**, 14 Sep 2026). Validated short-run on 4× V620 (see [overview](flash-next.md#intel-autoround-flash-next)). Not a Hub image; do not treat as open backlog. |
| **QSA live-context prefill** | **Merged** [`opengfx1030/vllm-rdna#15`](https://github.com/opengfx1030/vllm-rdna/pull/15) (20 Sep 2026) into `rdna_extras`. Bounds AMD QSA prefill scoring to the live prompt (decode / missing metadata stay capacity-wide). Folds superseded PR `#12` V620 startup fixes. Combined-stack benches: [overview](flash-next.md#qwen38-flash-next-on-vllm). **INT8 shadows and fused MTP-3 draft decode are not in the merge.** Present in Hub **`v0.31.0-extras`** (11 Oct bake). `#vllm-rdna` (Sep 21–22): the `#15` **~2k** PP table did **not** reproduce on other 4× public-merge hosts (**~1.1–1.45k**). The unpublished recovery landed as **`#17`** (next row). |
| **Recipe ports + Hybrid W4A16 gfx10** | Draft [`opengfx1030/vllm-rdna#6`](https://github.com/opengfx1030/vllm-rdna/pull/6) — in-tree Apache ports from the recipe book (Triton LDS/softmax, skinny MoE GEMV, MTP `SupportsPP`). **RDNA2 HIP stays the auto default**; Hybrid is opt-in (`--linear-backend rdna_hybrid`). Needs gfx1030 A/B. |
| **Kernel gap audit after `RDNA_ATTN` port** | Community audit list (fix only): missing/partial `layernorm` bindings, FA int8/fp8 variants, some W8A8 / MLA / int8 cache bindings, `VLLM_FORCE_CUSTOM_ALL_REDUCE` wiring, MXFP4 oracle backend, stricter custom-paged-attention gate. Already clean on that pass: W4A16 dense+MoE, MLA sparse file, dynamo `_SimpleCData` fix, EXL3, arch helpers |
| **V620 fast stack (`#17`)** | **Merged** [`opengfx1030/vllm-rdna#17`](https://github.com/opengfx1030/vllm-rdna/pull/17) (23 Sep 2026) into `rdna_extras`. Ports the measured 4× TP4 serving stack: **resident W4A16 MoE** (pack INT4 into the RDNA2 layout once at load; skip per-chunk repack), Mamba **state retirement across null gaps** (backport [`vllm#55450`](https://github.com/vllm-project/vllm/pull/55450) — previously a long-prompt preemption loop that halved usable context), and **`FULL_DECODE_ONLY`** graphs. PR-head 16k: **~1958 / ~1983 tok/s** PP. `#vllm-rdna` (Sep 23): a second 4× host **confirmed** those 16k cells after regenerating TunableOp for its rocBLAS. Present in Hub **`v0.31.0-extras`**. Details: [overview](flash-next.md#qwen38-flash-next-on-vllm), [TunableOp](../troubleshooting/vllm.md#tunableop-rocblas-mismatch). |
| **Flash-Next production** | **4× V620** still the vLLM path; prefer **latest `rdna_extras`** (includes `#17`, `#20`, and the keep-FULL decode fix) over a stale leapdragon checkout. Published containers may lag. **3× PP3:** current HEAD ships `flashnext-pp3` / `flashnext-pp3-mtp2` ([`#96`](https://github.com/opengfx1030/vllm-rdna/pull/96), 13 Oct; [`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225), 27 Nov) — [PP3 recipes](flash-next-serve.md#flash-next-3x-pp3). Sep 15–16 `rdna_extras` pins still **garbage** — [troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-pp3-output-corruption). Community Sep 17–18 overlay [`alanoo81/flashnext-v620-pp3`](https://github.com/alanoo81/flashnext-v620-pp3) is a **snapshot** — [recipe](flash-next-serve.md#flash-next-3x-moe-hip-overlay); `#general` (Sep 23): overlay unmaintained. **Graphs on HEAD:** **`FULL_AND_PIECEWISE`** — uniform decode replays the **FULL** CUDA graph (same path as `#17` `FULL_DECODE_ONLY`); mixed/prefill use piecewise. [`#20`](https://github.com/opengfx1030/vllm-rdna/pull/20) (merged 24 Sep) made piecewise capture work but still redirected FULL→piecewise (~26–34 t/s decode). Follow-up commit [`6c26c78d`](https://github.com/opengfx1030/vllm-rdna/commit/6c26c78d54) (`#21` work; `#vllm-rdna` Sep 24 “fixed full and piecewise”) sets `rocm_full_executes_as_piecewise → False`. In-tree: [`docs/rdna2/V620-FULL-AND-PIECEWISE.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/rdna2/V620-FULL-AND-PIECEWISE.md). |
| **vllm-rdna-qa** | [`BlivionIaG/vllm-rdna-qa`](https://github.com/BlivionIaG/vllm-rdna-qa) (`#vllm-rdna` Sep 17): maintainer QA / landing playbook for `opengfx1030/vllm-rdna`. **Not** a second kernel wiki. |
| **Docker bake** | Source moved to [`opengfx1030/vllm-rdna-docker`](https://github.com/opengfx1030/vllm-rdna-docker). `#announcements` (11 Oct 2026): Hub **`blivioniag/vllm-rdna:v0.31.0-extras`** (same digest as `v0.31.0-extras-rocm7.14.0`; ROCm 7.14, torch 2.12, Triton 3.7.1) is the current extras bake and **served Flash-Next MTP-2**. Older `v0.27.1-extras*` / `v0.28.0-extras*` stay on Hub for A/B. Plain **`v0.27.1-rocm7.14.0`** (non-extras) was called **removable**; keep **`rocm-rdna:7.14.0`** as a packaging base. Kernels newer than the bake still want **clone + [host venv](host-venv.md)** + [`tools/rdna/serve_rdna.sh`](serve-scripts.md). |
| **0.28 MTP / 0.29 rebase** | `#vllm-rdna` Sep 18: **no MTP support on the 0.28.0 extras line** — rebase continues on [`rdna_extra/v0.29.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.29.0) to pick up upstream **Qwen4Exp**. Flash-Next long-prompt hosts that needed `VLLM_USE_V2_MODEL_RUNNER=0` should re-A/B before bumping (V2 becomes the default on 0.29). |
| **Upstream vLLM 0.30 / Qwen4 rebase** | `#general` (Sep 22): **v0.30** released; official images cite **ROCm 10.0**. gfx1030 is still **not** in mainline. Side branch [`rdna_extra/v0.30.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.30.0) exists. **Superseded** as the day-to-day rebase by **v0.31.0** (next rows). |
| **GLM-5.3-Flash / Glm5Next (`#2`)** | Open [`#2`](https://github.com/opengfx1030/vllm-rdna/pull/2) on side branch `later/glm53-flash-awq` — **runtime-unverified** (no GPU at author time); HIP gates default **off**. `#vllm-rdna` (Sep 30): a **local 0.30 fork** (not this PR) served [`wtdcode/GLM-5.3-Flash-AWQ-W4A16`](https://huggingface.co/wtdcode/GLM-5.3-Flash-AWQ-W4A16) on **8×** TP=8 — [recipes](recipes.md#glm-53-flash). |
| **MTP unquantized drafter (`#19`)** | **Merged** [`opengfx1030/vllm-rdna#19`](https://github.com/opengfx1030/vllm-rdna/pull/19) (24 Sep): detect MTP tensors that exporters left **unquantized** (missing `quantization_config.dynamic` exclusions) so the drafter loads instead of `AttributeError` on `w2_weight`. Hub `-extras` lags. |
| **MTP draft unbreak (`700753d9`)** | `rdna_extras` HEAD (25 Sep): swallow failing `amdsmi_shut_down()` so MoE config lookup can fall back; Qwen4Exp MTP **local-argmax** draft sampling. Author-host MTP-2 **boots** but stays **~0.73–0.85×** vs MTP-0. `#vllm-rdna` Sep 25 confirmed “closer, still a loss”. MTP=2 path is in Hub **`v0.31.0-extras`** — acceptance still **Needs verify**. [Quantization](quantization.md#mtp-speculative-decoding). |
| **GPTQ `BLOCK_KN_SIZE` (`#18`)** | Open [`#18`](https://github.com/opengfx1030/vllm-rdna/pull/18): bump GPTQ `BLOCK_KN_SIZE` **128 → 256** on gfx1030. `#vllm-rdna` (Sep 24): hold merge until an **M > 32** sweep through at least **2048**. |
| **MTP under pipeline parallel** | Upstream [`vllm#46994`](https://github.com/vllm-project/vllm/pull/46994) merged (`#vllm-rdna` Sep 15). Needed for **PP3 + MTP** on 3× V620. In-tree recipes [`#96`](https://github.com/opengfx1030/vllm-rdna/pull/96) (13 Oct): `flashnext-pp3` / `flashnext-pp3-mtp2`. After v0.34, pull [`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225) (27 Nov) or MTP2 does not boot — [PP3 0.34](../troubleshooting/vllm-flash-next.md#flash-next-pp3-mtp-034). Hub **`v0.31.0-extras`** (11 Oct bake) still **lags**. |
| **`rdna_ar` / custom all-reduce (`#22`)** | **Merged** [`#22`](https://github.com/opengfx1030/vllm-rdna/pull/22) (27 Sep): two-shot `rdna_ar` so serve scripts can leave `VLLM_FORCE_CUSTOM_ALL_REDUCE=0`. Library default for `VLLM_RDNA_AR` stays **off** (failed self-test falls back to RCCL). `#vllm-rdna` Sep 15–24: force-custom crashed one host. **A/B on your topology** before making it a default. |
| **Disagg prefill/decode (`#23`)** | Open [`#23`](https://github.com/opengfx1030/vllm-rdna/pull/23): local **PCIe P2P KV bridge** so prefill and decode can sit on **different PLX switches** (TP stays inside a switch; KV handoff is SDMA). `#vllm-rdna` (Sep 24): stated as a multi-system objective. **Needs verify** — not a recipe yet. |
| **hippihx** | [`BlivionIaG/hippihx`](https://github.com/BlivionIaG/hippihx) (`#hippihx` Sep 16): HIP kernel op zoo meant to keep `rdna_extras` thin. **Not** wired into a published image yet. |
| **Prefix cache on Flash-Next** | `#vllm-rdna` Sep 17: pre-fix `rdna_extras` reported **0%** hits. Fix: [`e45dd5cb`](https://github.com/opengfx1030/vllm-rdna/commit/e45dd5cb2de8218defe19878fd75e39528f0acbc) (QSA ring / hybrid min). Port of [`vllm#55506`](https://github.com/vllm-project/vllm/pull/55506) is [`741e5bc3`](https://github.com/opengfx1030/vllm-rdna/commit/741e5bc31ae5a14ab8926e2defaa616fdd87408a) (V2 mamba spec-decode tables) — did **not** replace the 0% fix. — [troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-prefix-cache-zero). |
| **DeepSeek-V4 Flash** | Community INT4 + gfx1030 tree (`yiminyuan`, `#vllm-rdna` Sep 17) — [recipes](flash-next-serve.md#deepseek-v4-flash). In-tree launcher recipe `RECIPE=dsv4-flash` under `tools/rdna/recipes/` (fp8 dense + MXFP4 experts, breakable graphs on). **Needs verify**. |
| **LMCache** | Still **no published gfx1030 recipe**. Do **not** remake the standalone image — run official [`lmcache/standalone`](https://hub.docker.com/r/lmcache/standalone) in **CPU** mode and add a **vLLM connector** (`LMCacheConnectorV1` / `LMCacheMPConnector`) to a **bare-metal / venv** `rdna_extras` serve. Official CUDA image `lmcache/vllm-openai` is **not** the RDNA path. `#lmcache` (Sep 23–24): a community **0.5.6.dev** wheel built against gfx1030; official kernels are **CDNA-only** (generic fallback + **Mamba align** issues). Hybrid Qwen (MambaSpec + QSA FullAttentionSpec) needs **HMA**; `LMCacheConnectorV1` is **not HMA-capable** and dies at startup (`Failed to promote local KV cache specs`). — [troubleshooting](../troubleshooting/vllm.md#upstream-kv-offload-tanks-decode). |
| **Upstream CPU KV offload (ROCm)** | `#vllm-rdna` Sep 20: [`vllm#57160`](https://github.com/vllm-project/vllm/pull/57160) (mainline, not 0.29) uses private pinned tensors for CPU KV offload after `cudaHostRegister` failures on large TP. Tracking note only — the gfx1030-facing fix is the next row. |
| **RAM KV offload (`#24`)** | **Merged** [`opengfx1030/vllm-rdna#24`](https://github.com/opengfx1030/vllm-rdna/pull/24) (27 Sep 2026) into `rdna_extras`. Fixes ROCm RAM-tier corruption (per-rank pinned buffers, hybrid group indices, MTP/EAGLE trailing block, scratch-group filter). `#vllm-rdna` Sep 26–27: **~190k** RAM→VRAM in **~0.4 s**; three **~150k** sessions while VRAM held **~270k**. PR swap: **~2.1 s** reload of ~200k, decode **~112 t/s** (no 1 t/s collapse). SSD tier untested. In Hub **`v0.31.0-extras`**. — [troubleshooting](../troubleshooting/vllm.md#upstream-kv-offload-tanks-decode). |
| **Skinny HIP MoE 9–16 rows (`#26`)** | **Merged** [`#26`](https://github.com/opengfx1030/vllm-rdna/pull/26) (27 Sep). Opt-in `VLLM_ROCM_MOE_SKINNY_MAX_M=16` so concurrent MTP-2 batches (9–16 token rows) stay on native HIP instead of tile Triton. Default cap remains **8**. PR regular-text c=3: **+11%** aggregate gen. No single-chat claim; coding-suite `dominant_repeated_token` failures retained. |
| **MTP draft graph (`30632b2`)** | `rdna_extras` (27 Sep): capture the speculator draft graph at `max_num_reqs` so MTP-2 **c=8** is not eager. Author-host **+18%** (8×1k) / **+5%** (8×16k). Still **~0.87× vs MTP-0** at 16k. `#vllm-rdna`: better, not great. |
| **FA-RDNA2 kernel pass (`#28`)** | **Merged** [`#28`](https://github.com/opengfx1030/vllm-rdna/pull/28) (28 Sep). Causal tile skip / in-place FA output / GQA softmax. **Not GPU-validated** on gfx1030 at merge (offline / CPU emulation only). Draft [`#29`](https://github.com/opengfx1030/vllm-rdna/pull/29) (split decode for MTP verify) is stacked on it and also **untested on device**. Do not claim tok/s from either. |
| **Adaptive prefill (`#36`)** | **Merged** [`#36`](https://github.com/opengfx1030/vllm-rdna/pull/36) (5 Oct 2026) into Hub **`v0.31.0-extras`** (opt-in `VLLM_RDNA_DYNAMIC_PREFILL=1`). **HEAD after [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (7 Dec) removed** that controller (`dynamic_prefill.py` and the env). Mixed-load on `flashnext-w8a8-mtp4` now uses `DECODE_STALL_MS` / MixedStepController. Hub bake still has `#36`. — [troubleshooting](../troubleshooting/vllm.md#prefill-blocks-decode). |
| **MoE expert DRAM cache (`#37`)** | Draft [`#37`](https://github.com/opengfx1030/vllm-rdna/pull/37): earlier opt-in hot-expert VRAM / host-RAM cache. **Superseded** by merged [`#146`](https://github.com/opengfx1030/vllm-rdna/pull/146) (28 Oct) — [2× serve](flash-next-serve.md#flash-next-2x-moe-offload). Do not treat `#37` as a recipe. |
| **INT4 PLE (`#49`) + disk sidecar** | **Merged** [`#49`](https://github.com/opengfx1030/vllm-rdna/pull/49) (11 Oct 2026) into `rdna_extras`, then shipped in the **v0.31.0** release. Launcher `PLE=bf16\|int4\|int4-disk` + `PLE_QUANT_DIR=…/ples_int4` (`primitive-ai/Qwen3.8-Flash-Next-PLE-quant`). `#announcements` (11 Oct): all **three** modes tested on 4× V620; speed at parity. `#vllm-rdna` (Oct 11): INT4 host-RAM working set is ~**35 GB**, not the earlier inflated ~90 GB figure. Docker: `-v …/ples_int4:/ples_int4 -e VLLM_PLE_QUANT_DIR=/ples_int4` (`-e VLLM_PLE_CPU_OFFLOAD=1` for disk). |
| **v0.31.0 release (`#47`)** | [`#47`](https://github.com/opengfx1030/vllm-rdna/pull/47) **closed**; `#announcements` (11 Oct 2026): **`rdna_extras` = upstream vLLM v0.31.0 + RDNA port**. Old 0.28 line: [`rdna_extra/v0.28.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.28.0). Hub **`blivioniag/vllm-rdna:v0.31.0-extras`**. One launcher: `bash tools/rdna/serve_rdna.sh RECIPE=…` (`flashnext-mtp2`, `flashnext-mtp0`, `flashnext`, `27b-awq`, `27b-exl3`, `dsv4-flash`, `full`). Author-host 4× V620 TP=4 (probes, PPL, prefix cache, concurrency, 0 GPU faults): Flash-Next AWQ ~**2000** tok/s prefill, **45** (MTP-0) / **69** (MTP-2) tok/s decode, ~**205** tok/s aggregate at 8 users — **Fork-source**. Also tested 27B AWQ (+W4A8, +TP=2), Qwen3.6-35B-A3B GPTQ MTP-0/2, DeepSeek-V4-Flash MXFP4. `#vllm-rdna` (Oct 11): `P2P=0` for hosts without PCIe P2P. **PP3 recipes are HEAD-only** (next rows) — not in the 11 Oct Hub bake. |
| **PP3 Flash-Next (`#96` / `#95` / `#225`)** | **Merged** [`#96`](https://github.com/opengfx1030/vllm-rdna/pull/96) (13 Oct): `RECIPE=flashnext-pp3` / `flashnext-pp3-mtp2`. Under PP the MTP drafter no longer keeps a second GPU embedding/lm_head; it shares the target’s on that stage. [`#95`](https://github.com/opengfx1030/vllm-rdna/pull/95): int8 dense shadows in **row chunks** (load used to OOM a ~2.4 GiB fp32 temporary). `#general` (13 Oct) author-host 16k/1k: MTP-0 **1848/38** c=1, **771/7.7** c=8; MTP-2 **1866/70.9** c=1, **1071/10.1** c=4 — **Community**. After the **v0.34** rebase, `flashnext-pp3-mtp2` died on the last PP stage (`Qwen4ExpMTP needs the target input embedding`) until **merged** [`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225) (27 Nov). Pull HEAD **after `#225`**. `#217` (`93c59de2`) still fails that boot. — [PP3](flash-next-serve.md#flash-next-3x-pp3), [troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-pp3-mtp-034). |
| **Prefix-cache off (`#97`)** | **Merged** [`#97`](https://github.com/opengfx1030/vllm-rdna/pull/97) (14 Oct): `ENABLE_PREFIX_CACHING=0` now passes `--no-enable-prefix-caching`. Omitting the enable flag left vLLM’s default **on**. |
| **Asymmetric W4A16 MoE (`#98`)** | **Merged** [`#98`](https://github.com/opengfx1030/vllm-rdna/pull/98) (14 Oct): RDNA2 W4A16 MoE no longer synthesizes symmetric zero points. Asymmetric compressed-tensors checkpoints (e.g. `cyankiwi/*-AWQ-INT4`, group 32, int8 zeros) used to fall back to generic Triton WNA16 MoE. Asymmetric **8-bit** checkpoints still fall back. — [quantization](quantization.md). |
| **Flash-Next TP4 HW queues (`#107`)** | **Merged** [`#107`](https://github.com/opengfx1030/vllm-rdna/pull/107) (16 Oct): `GPU_MAX_HW_QUEUES=4` on Flash-Next **TP4** recipes. Launcher default stays **2**. Neutral with fork kernels off; removes per-rank skew when `rdna_mono_*` kernels are in the graph. |
| **rocprofiler register (`#108`)** | **Merged** [`#108`](https://github.com/opengfx1030/vllm-rdna/pull/108) (16 Oct): launchers default `ROCPROFILER_REGISTER_ENABLED=0`. `#vllm-rdna` (16 Oct): rocprofiler registration spun **≥1 core per GPU** and kept the host out of idle. Distinct from [ROCR busy-spin](../troubleshooting/vllm.md#rocr-idle-cpu-spin-therock-714). Profiling: set `=1`. |
| **Flash-Next MonoKernel (`#94`)** | **Merged** [`#94`](https://github.com/opengfx1030/vllm-rdna/pull/94) (16 Oct) into `rdna_extras`. Opt-in persistent decode kernel for **Qwen3.8-Flash-Next** (`qwen4_exp`) on gfx1030 TP4: `--monokernel` or `VLLM_ROCM_MONO_DECODE=1` (off by default; backport of [`vllm#61082`](https://github.com/vllm-project/vllm/pull/61082)). Prefill, mixed batches, the MTP drafter, and TP all-reduce stay on the current path. **Not** in Hub `v0.31.0-extras`. Recipes do **not** turn it on yet. Serve: [MonoKernel](flash-next-serve.md#flash-next-monokernel). Follow-up docs PR [`#120`](https://github.com/opengfx1030/vllm-rdna/pull/120) (open). |
| **Triton 3.9 drops gfx1030** | `#vllm-rdna` (17 Oct): RDNA1/RDNA2 are **removed from Triton 3.9+**. Hub extras and the [host venv](host-venv.md) pin **3.7.1** (ROCm 7.14) / **3.5.1** (ROCm 7.2). Do not bump Triton “to latest” on a gfx1030 venv. The fork’s HIP path is the long-term escape; stay on the pinned wheel until then. |
| **MonoKernel QSA HIP (`#126`)** | **Merged** [`#126`](https://github.com/opengfx1030/vllm-rdna/pull/126) (18 Oct). Under `--monokernel`, QSA indexer store / one-launch epilogue / scoring move to HIP. Default path unchanged. Opt-in `VLLM_RDNA_QSA_HIP=1` without `--monokernel` also uses the HIP indexer. **Not** Hub. |
| **Dynamic MTP opt-in (`#127`)** | **Merged** [`#127`](https://github.com/opengfx1030/vllm-rdna/pull/127) (18 Oct): `#119` dynamic MTP graph shapes, **opt-in**. Fixed MTP-2 is unchanged unless `num_speculative_tokens_per_batch_size` is set. `#vllm-rdna` (22 Oct): leave the schedule **off** — community A/B blamed it for token-repeat loops. Proper dynamic drafting is still open [`#125`](https://github.com/opengfx1030/vllm-rdna/pull/125). |
| **`rdna_ar` sticky abort (`#128`)** | **Merged** [`#128`](https://github.com/opengfx1030/vllm-rdna/pull/128) (19 Oct). Rare silent decode hang: GPUs at 99% util / 0% memory, host idle, `RPC call … timed out`, no WEDGED. After one lost peer flag the one-shot re-waited 120 s per collective. Now fails fast as WEDGED and the next boot falls back to RCCL. — [hang](../troubleshooting/vllm.md#rdna-ar-silent-hang). |
| **HIP set default-on (`#130`, closes `#99`)** | **Merged** [`#130`](https://github.com/opengfx1030/vllm-rdna/pull/130) (19 Oct). Ports `#99` QSA/GDN/HC HIP kernels **with** MonoKernel `#126`. Flash-Next recipes now default `VLLM_RDNA_ALL_HIP`, `VLLM_RDNA_QSA_HIP`, `VLLM_RDNA_HC_PREFILL_HIP`, and `VLLM_GDN_HIP_PREFILL=1` (EXL3 unchanged). Set those to **0** to get Triton back. Author-host ITL **−6 to −8%** without `--monokernel`. Hub **`v0.31.0-extras` lags**. Vectorized one-shot (`#129`) stayed out. |
| **Non-mono graph hang (`#131`)** | **Merged** [`#131`](https://github.com/opengfx1030/vllm-rdna/pull/131) (19 Oct). Intermittent hang **without** `--monokernel`: workers silent, ~300 s RPC timeout. gfx10x `SharedExperts` no longer forks to an aux HIP stream inside CUDA-graph capture (ROCm 7.14 signal-reuse). Eager overlap stays. — [hang](../troubleshooting/vllm.md#non-mono-graph-hang). |
| **Flash-Next DFlash2 (`#132`)** | **Merged** [`#132`](https://github.com/opengfx1030/vllm-rdna/pull/132) (21 Oct): `RECIPE=flashnext-dflash2` — `wtdcode` AWQ target + [`incoai/Qwen3.8-Flash-Next-DFlash2`](https://huggingface.co/incoai/Qwen3.8-Flash-Next-DFlash2) BF16 drafter, FA-RDNA2 `BLHNC` draft attention. Default **3** draft tokens; `DFLASH_TOKENS=2` is the measured 16k c=8 ladder. Paired A/B: **native MTP-2 still faster** in all four cells. `#vllm-rdna` (22 Oct): maintainer same for agentic; DFlash2 can win short / single-user. **Not** Hub. — [DFlash2](flash-next-serve.md#flash-next-dflash2). |
| **EXL3 Flash-Next (`#117`)** | **Merged** [`#117`](https://github.com/opengfx1030/vllm-rdna/pull/117) (17 Oct): `RECIPE=flashnext-exl3` for [`turboderp/Qwen3.8-Flash-Next-exl3`](https://huggingface.co/turboderp/Qwen3.8-Flash-Next-exl3) (3.05bpw). `PLE=exl3` mmaps `ngram_embedding.safetensors` via the CPU sidecar; MTP=0; expert-parallel on (EXL3 128-wide blocks do not split under TP=4 alone). Drafts `#122`/`#123`/`#124` cover MTP / vision / MoE cut. **Not** Hub. — [Serve scripts](serve-scripts.md). |
| **MTP-2 MonoKernel (`#137`)** | **Merged** [`#137`](https://github.com/opengfx1030/vllm-rdna/pull/137) (24 Oct): MTP Mono K1/K2 sticky-fault containment + opt-in post-proposal TP status reduce before tokens return. Ordinary native MTP-2 skips that collective. Graph / eager fault qualification noted in the PR. Still opt-in via `--monokernel`. **Not** Hub. |
| **INT4 KV `int4_fp16_block` (`#138` / `#226` / `#238`)** | **Merged** [`#138`](https://github.com/opengfx1030/vllm-rdna/pull/138) (25 Oct): packed INT4 + FP16 per-32-channel block scales as a real `CacheDType`. Native **write/read on the non-MonoKernel QSA path**; other backends refuse the dtype (silent corruption risk). Opt-in `--kv-cache-dtype int4_fp16_block`. Default FP16 KV unchanged. **Merged** [`#226`](https://github.com/opengfx1030/vllm-rdna/pull/226) (27 Nov): accept QSA `BLNHC` / `slot_outer` (fixes `cache records must not overlap`). Author-host 4× `flashnext-mtp0`: **2.90×** KV (**297k → 865k**), PPL **+0.396%**. **Merged** [`#238`](https://github.com/opengfx1030/vllm-rdna/pull/238) (29 Nov): INT4 **v2** (RHT + `half2` scales) and new `int8_fp16_block`. Concurrent INT4 wants **`MAXBAT=4096`**. Draft `#71` is a different INT8 restore track. **Not** Hub. |
| **fp16 SSM + W4A8 default (`#140`)** | **Merged** [`#140`](https://github.com/opengfx1030/vllm-rdna/pull/140) (26 Oct): GDN prefill can keep mamba state in **fp16** (page ~half → denser KV); launcher derives prefill budget from the mamba block; `27b-awq` recipe defaults **`W4A8=1`** (int8-activation prefill GEMMs for M≥33; decode stays W4A16). Author-host 4× TP4 27B: 16k c=1 PP **860 → 1075** tok/s; c=8 agg out **42.5 → 52.3**; paired PPL ~4.94 → 4.91. **Not** Hub. |
| **TP2 AWQ MoE expert offload (`#146`)** | **Merged** [`#146`](https://github.com/opengfx1030/vllm-rdna/pull/146) (28 Oct): Flash-Next **TP=2 / EP=2** expert-weight spill to pinned host RAM with a bounded GPU slot cache (default **96** slots/layer, `lfu_lru` or `lru`). `#vllm-rdna` (28 Oct): **V1 landed**. In-tree launcher is [`tools/rdna/mono/serve_offload.sh`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/mono/serve_offload.sh) — **not** a `serve_rdna.sh` `RECIPE=` yet. Design notes: [`docs/rdna2/moe-offloading-target.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/rdna2/moe-offloading-target.md). Author-host **2× V620**, `wtdcode` AWQ-W4A16, MTP-2, 16 GiB native CPU KV: 16k/1024 **c=1** ~**19.8** tok/s aggregate (TTFT ~17 s, ~**30** decode); **c=8** ~**26.7** agg; 32k/256 c=1 ~**30** decode / TTFT ~34 s — **Fork-source**, no controlled resident-vs-offload speedup claimed. Offload launcher defaults `VLLM_RDNA2_W4A16_DETERMINISTIC_DENSE=1` (resident recipes stay as they were). **Not** Hub. — [2× serve](flash-next-serve.md#flash-next-2x-moe-offload). |
| **v0.32 / v0.33 rebase + GHCR nightly** | `#vllm-rdna` (1 Nov 2026): `rdna_extras` became **0.32.0**-based, then the same day **0.33.0**-based (“to be ready for Qwen4”). Author: prefill looked **better on 0.32**, mixed on 0.33 — **Community**, not a Hub bump. CI [`#151`](https://github.com/opengfx1030/vllm-rdna/pull/151) / [`#154`](https://github.com/opengfx1030/vllm-rdna/pull/154): source-owned images `ghcr.io/opengfx1030/vllm-rdna:nightly` (and `:nightly-rocm7.14.0`; per-commit `:sha-<commit>`). Day-to-day Docker stays Hub **`v0.31.0-extras`**. `#vllm-rdna` / `#general` (21 Nov) said “**0.34.0** based now”; the public README on **25 Nov** names **v0.34.0**. Hub bake is still 0.31. |
| **0.33 PLE CUDA-graph break / fix** | `#vllm-rdna` (1–2 Nov): first nightly was announced with **CUDA graphs broken**. Public HEAD (2 Nov): PLE custom ops froze the first request’s layout under breakable `FULL_AND_PIECEWISE` — second request **NaN logits** / Flash-Next **`!!!!`**, PIECEWISE-only boot faulted in `_ple_conv_kernel`. Follow-up: break PLE only on **PIECEWISE** segments; **FULL** decode keeps them inline. Pull HEAD **after** that fix (or stay on Hub 0.31). — [graphs](../troubleshooting/vllm.md#033-nightly-ple-cuda-graphs). |
| **RidgeFill explore (`#155`)** | Open [`#155`](https://github.com/opengfx1030/vllm-rdna/pull/155) (2–6 Nov): late-layer cache fill for Flash-Next. Opt-in `VLLM_RDNA_RIDGEFILL` **defaults off** (flag-off path unchanged). PR verdict **6 Nov**: fill path is exact, but **no map set met the quality gate** (long-window PPL within +0.03 and 16k TTFT ≥3% faster). `#vllm-rdna` (4 Nov) placeholder-map A/B was **+0.72 PPL**. **Not** a recipe — [progress](fork-progress.md). |
| **LeapQuant GDN state (`#168` / `#170` / `#172`)** | **Merged** [`#168`](https://github.com/opengfx1030/vllm-rdna/pull/168) (14 Nov): opt-in **lossy** INT8 GDN recurrent state, gfx10x HIP, 512-token pages. Recipe `flashnext-leapquant-mtp2` (MTP2 + MonoKernel + `FULL_AND_PIECEWISE`). Default `flashnext-mtp2` stays FP32 / block 1024. Author-host TP4: **1k c=1 −6.6%** TG agg; **32k c=8 +20%** confounded with new admission; KV **+2.44%**. Owner accepted the 1k c=1 loss. `#vllm-rdna` (14 Nov): not a portable CUDA/MI300 port; `vllm#62004` GDN decode kernel **not** in tree. **Merged** [`#170`](https://github.com/opengfx1030/vllm-rdna/pull/170) (15 Nov): `--replayssm-state-dtype leapquant` **replaces** `VLLM_RDNA_GDN_LEAPQUANT` (launcher **exits** if the old env is set); packing is a **no-op** at block 512. **Merged** [`#172`](https://github.com/opengfx1030/vllm-rdna/pull/172) (16 Nov): `#170`+`#171` merge broke `gdn_attn` import — **no GDN model booted** until this fix. **Not** Hub. — [LeapQuant](flash-next-serve.md#flash-next-leapquant). |
| **HI2 27B TP=2 recipes (`#171`)** | **Merged** [`#171`](https://github.com/opengfx1030/vllm-rdna/pull/171) (15 Nov): `RECIPE=27b-hi2-tp2` / `27b-hi2-tp2-mtp2` for [`BlivionIaG/Qwen3.8-27B-HI2-3.0bpw`](https://huggingface.co/BlivionIaG/Qwen3.8-27B-HI2-3.0bpw) on **2× V620**. Speed switches **off in code**, **on in those recipes**. Author-host 2× scoreboard (MTP=0 vs flags-off): 1k/512 c=1 **33.0 → 40.3** tok/s, c=8 **92.5 → 135.4**; 16k/1k c=1 **15.7 → 19.7**. MTP=2 wins **c=1** decode, not c=8. `#benchmarks` (20 Nov): a second 2× host booted `27b-hi2-tp2` — decode ~matched, prefill slower (**Community / Needs verify**). **Not** Hub. Pull after `#172`. — [Quantization](quantization.md) / [serve scripts](serve-scripts.md). |
| **TunableOp rank agreement (`#173`)** | **Merged** [`#173`](https://github.com/opengfx1030/vllm-rdna/pull/173) (16 Nov): shipped per-rank CSVs now name **one** rocBLAS solution per key. Pre-fix, 531 of 3,330 `rocm7.14-rocblas5.5` keys disagreed across ranks, so a 1023-row router GEMM could flip top-k. Data-only; `rocm10-rocblas5.6` already agreed. — [rank agreement](../troubleshooting/vllm.md#tunableop-rank-agreement). |
| **Lean EPLB (`#175` / `#176`)** | **Merged** [`#175`](https://github.com/opengfx1030/vllm-rdna/pull/175) (study/docs) + [`#176`](https://github.com/opengfx1030/vllm-rdna/pull/176) (opt-in counters) (16 Nov). Measured TP4/EP4 Flash-Next: decode EPLB / placement gain **0.02–0.19%** ITL — **no-go**. Counters `VLLM_RDNA_EPLB_STATS_DIR` (unset = off). Still skip upstream `--enable-eplb` (KV tax). `#vllm-rdna` (16 Nov): a “base primitive” EPLB path was still waiting on a community PR. **Not** a recipe. |
| **Flash-Next GGUF (`#169` / `#174` / `#177` / `#189`)** | **Merged** 16 Nov. Native `--load-format qwen4exp_gguf` for Unsloth **UD-Q4_K_XL** shards. Recipe `flashnext-gguf-mtp0` (`GGUF_DIR` required, MTP=0, text only). Needs [`opengfx1030/vllm-gguf-plugin`](https://github.com/opengfx1030/vllm-gguf-plugin) `rdna_extras` (PyPI plugin drops experts 256+). `#189` builds that fork into GHCR nightly. Author-host 4×: PPL **4.80**, 16k TTFT **8.2 s**. **Not** Hub. — [GGUF](flash-next-serve.md#flash-next-gguf). |
| **Inkling-2-Mini (`#195`–`#216`)** | **Merged** [`#195`](https://github.com/opengfx1030/vllm-rdna/pull/195) (22 Nov): native HIP serving for [`thinkingmachines/Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini) (NVFP4/MXFP8 experts, vision, prefix cache, `FULL_AND_PIECEWISE`). **Merged** [`#196`](https://github.com/opengfx1030/vllm-rdna/pull/196) (23 Nov): pipelined prefill tile + DSpark. Follow-ups (24–25 Nov): [`#198`](https://github.com/opengfx1030/vllm-rdna/pull/198) GHCR `nightly` / `nightly-0.34.0-rocm7.14.0` (`:v0.34.0` is 19 Nov **pre-Inkling**); [`#205`](https://github.com/opengfx1030/vllm-rdna/pull/205) TP2/TP4 NVFP4 K-tails; [`#207`](https://github.com/opengfx1030/vllm-rdna/pull/207) DSpark TP1/2/4; [`#208`](https://github.com/opengfx1030/vllm-rdna/pull/208) recipe fold (`-dspark-adaptive` / `tp2-dspark` / `tp4-dspark` gone); [`#209`](https://github.com/opengfx1030/vllm-rdna/pull/209) TP=1 decode/KV (`MAXLEN=194000`); [`#210`](https://github.com/opengfx1030/vllm-rdna/pull/210) opt-in LoopCD; [`#211`](https://github.com/opengfx1030/vllm-rdna/pull/211) `inkling2-mini-tp1-offload` (16 GiB); [`#213`](https://github.com/opengfx1030/vllm-rdna/pull/213) TP=2 `MAXLEN=760000`; [`#214`](https://github.com/opengfx1030/vllm-rdna/pull/214) native copy + prefetch defaults; [`#215`](https://github.com/opengfx1030/vllm-rdna/pull/215) RDNA 1 GiB KV floor; [`#216`](https://github.com/opengfx1030/vllm-rdna/pull/216) LoopCD idle skip. **Not** Hub. — [Inkling](inkling.md). |
| **27B AWQ RDNA2 switches (`#217`)** | **Merged** [`#217`](https://github.com/opengfx1030/vllm-rdna/pull/217) (25 Nov): `RECIPE=27b-awq` now ships unfused FA prefill, fused add-norm, in-place GDN decode, and LM-head GEMV (same switch set as the HI2 TP=2 recipes) plus 256 KiB one-shot AR (`RDNA_AR=1`, `VLLM_RDNA_AR_MAX_KB=256`, `VLLM_RDNA_AR_ONESHOT_KB=256`). Author-host **2× V620** Qwen3.8-27B-AWQ-INT4 c=8 **147 → 190** tok/s, bit-identical greedy. **Not** Hub. — [serve scripts](serve-scripts.md). |
| **Token-loss PR contract (`#224`)** | **Merged** [`#224`](https://github.com/opengfx1030/vllm-rdna/pull/224) (26 Nov 22:16 UTC). CI and `.github/CONTRIBUTING.md` only: lossy changes still measure token loss, plus a PR template and `check_pr_contract.py`. Follow-ups [`#228`](https://github.com/opengfx1030/vllm-rdna/pull/228) / [`#229`](https://github.com/opengfx1030/vllm-rdna/pull/229) (27 Nov) add long-context / passkey needle cells to the receipt and enforce them on Ready runtime PRs. ROCm **7.14.0**, torch **2.12.0+rocm7.14.0**, Triton **3.7.1** unchanged. `#vllm-rdna`. — [progress](fork-progress.md). |
| **HIP W8A8 prefill (`#221`) + Wave-7 AR (`#222`)** | **Merged** [`#222`](https://github.com/opengfx1030/vllm-rdna/pull/222) (27 Nov 00:15 UTC) then [`#221`](https://github.com/opengfx1030/vllm-rdna/pull/221) (27 Nov 05:41 UTC, rebased onto `#222`). `#221`: opt-in HIP W8A8 dense/HC prefill (`VLLM_RDNA_DENSE_W8A8_PREFILL`, `VLLM_RDNA_HC_W8A8_DOWN`, `VLLM_RDNA_HC_W8A8_UP`, default **0**), QSA pipe KV `int32` offset fix for **>4.29 GiB** pools, grouped unquantized MTP MoE prefill. Author-host 4× 16k cold PP **2552 → 3627** tok/s and **+32.1%** c=8 — **Fork-source** on that host, taken before `#222` was in the same tree; post-rebase receipt is **+27–35%** agg prefill — **Needs verify**. `#222`: Wave-7 BAR1 P2P `rdna_ar`, `moe_mxfp8` `BK=192`, opt-in Inkling MoE offload flags (default **0**). `27b-awq` still ships the `#217` 256 KiB AR caps. Recipe `flashnext-w8a8-mtp2` ([`#228`](https://github.com/opengfx1030/vllm-rdna/pull/228)) turns the W8A8 flags on; `flashnext-mtp2` does **not**. **Merged** [`#227`](https://github.com/opengfx1030/vllm-rdna/pull/227) (27 Nov 15:59 UTC) is the HIP decode follow-up (INT8 `M=9..32`; default **on**; roll back with `VLLM_RDNA_DECODE_I8_MAX=8` / `VLLM_RDNA_HC_I8_MAX=8`). Author-host 4× Flash-Next MTP-2 c=4 decode **38.1 → 62.2** tok/s/req. Receipt is Flash-Next W4A16 TP4, not Inkling; software on that host was ROCm **10.0** / torch **2.13**. Draft [`#223`](https://github.com/opengfx1030/vllm-rdna/pull/223) is the monokernel split. **Not** Hub. |
| **27B W8A8 + Rust recipes (`#231`) / W8A8 asym (`#237`) / INT4 v2 + INT8 KV (`#238`)** | **Merged** [`#231`](https://github.com/opengfx1030/vllm-rdna/pull/231) (28 Nov 22:29 UTC): hoisted W4A16 group-scale, opt-in `VLLM_RDNA2_AWQ_W8A8`, TP=1 HI2 GEMM slots, recipes `27b-awq-tp2-w8a8` / `27b-*-rust`. Author-host **2×** 1k c=1 PP **748.7 → 1444.6**. **Merged** [`#237`](https://github.com/opengfx1030/vllm-rdna/pull/237) (29 Nov): `VLLM_RDNA_W8A8_ASYM=1` on `flashnext-w8a8-mtp2` (`#230` closed into it). **Merged** [`#238`](https://github.com/opengfx1030/vllm-rdna/pull/238) (29 Nov 08:25 UTC): INT4 KV v2 + `int8_fp16_block` (**1.60×** tokens vs FP16 on the author 4× receipt). `#vllm-rdna` 28–29 Nov. **Not** Hub. — [progress](fork-progress.md). |
| **HI2 Inkling + Rust recipes + INT8 dequant + MoE EP (`#239`–`#245` / `#236` / `#232`–`#234`)** | **Merged** 29–30 Nov. [`#240`](https://github.com/opengfx1030/vllm-rdna/pull/240) / [`#242`](https://github.com/opengfx1030/vllm-rdna/pull/242): Inkling-2-Mini HI2 3.5 bpw recipes (`inkling2-hi2-tp*`). [`#239`](https://github.com/opengfx1030/vllm-rdna/pull/239) / [`#244`](https://github.com/opengfx1030/vllm-rdna/pull/244): Flash-Next Rust + 2× W8A8 offload recipes. [`#245`](https://github.com/opengfx1030/vllm-rdna/pull/245): GHCR `vllm-rs`. [`#236`](https://github.com/opengfx1030/vllm-rdna/pull/236): HIP `ONLY` dequant. [`#232`](https://github.com/opengfx1030/vllm-rdna/pull/232) / [`#234`](https://github.com/opengfx1030/vllm-rdna/pull/234): EP route count + `sqrtsoftplus` fallback. **Not** Hub. — [progress](fork-progress.md). |
| **W8A8 MTP4 + TP=8 HI2 + hier AR auto + TP DBO (`#243` / `#247`–`#249` / `#251`)** | **Merged** 30 Nov. [`#243`](https://github.com/opengfx1030/vllm-rdna/pull/243): `flashnext-w8a8-mtp4` + `VLLM_RDNA_W8A8_ROT` / `_EXCLUDE` / `_SHIFT`. [`#247`](https://github.com/opengfx1030/vllm-rdna/pull/247): 2× offload W4A8 ping-pong (`MAXBAT=4096`). [`#248`](https://github.com/opengfx1030/vllm-rdna/pull/248) / [`#249`](https://github.com/opengfx1030/vllm-rdna/pull/249): `inkling2-hi2-tp8-rust` + `VLLM_RDNA_AR_HIER=auto`. [`#251`](https://github.com/opengfx1030/vllm-rdna/pull/251): opt-in `VLLM_RDNA_TP_DBO=1`. Prefill `#250` later merged as `#267`. `#vllm-rdna` / `#motherboard`. **Not** Hub. — [progress](fork-progress.md). |
| **Hy4-flash + QSA KV resident + W8A8 scratch (`#252`–`#254` / `#258` / `#259`)** | **Merged** 2–3 Dec. [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253): `RECIPE=hy4-flash-hi2-tp4-rust` (after `#252` SwiGLU). [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258): Hy4 prefill + 2-shot AR. [`#254`](https://github.com/opengfx1030/vllm-rdna/pull/254): opt-in QSA KV host streaming. [`#259`](https://github.com/opengfx1030/vllm-rdna/pull/259): dense-INT8 scratch fix — pull this for `flashnext-w8a8-*`. Tip after `#258` was `01ff11c860`. `#vllm-rdna`. **Not** Hub. — [Hy4-flash](hy4-flash.md) / [progress](fork-progress.md). |
| **Flash-Next FITQ v1 (`#261` / `#263`)** | **Merged** [`#261`](https://github.com/opengfx1030/vllm-rdna/pull/261) (3 Dec 11:09 UTC). Native gfx1030 FITQ kernels + `--load-format fitq` + `RECIPE=flashnext-fitq-mtp0`. Pack [`Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake`](https://huggingface.co/Morrowmake/Qwen3.8-Flash-Next-FITQ-3.90bpw-Morrowmake). **MTP=0**. **Merged** [`#263`](https://github.com/opengfx1030/vllm-rdna/pull/263) (3 Dec 16:11 UTC): `RECIPE=flashnext-fitq-dflash2` + dense-packed DFlash2 drafter load. **Merged** [`#256`](https://github.com/opengfx1030/vllm-rdna/pull/256) (4 Dec 06:21 UTC): `fa_rdna2` prefill upgrade. **Merged** [`#257`](https://github.com/opengfx1030/vllm-rdna/pull/257) (4 Dec 11:39 UTC): `fa_rdna2` TU split + zero D=256 spills. `#general` / `#vllm-rdna`. **Not** Hub. — [FITQ](flash-next-serve.md#flash-next-fitq) / [progress](fork-progress.md). |
| **Qwen4-35B-A3B (`#264` / `#265` / `#266` / `#268` / `#270`)** | **Merged** [`#264`](https://github.com/opengfx1030/vllm-rdna/pull/264) (5 Dec 07:31 UTC): stock [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) BF16 as FP16 on 4× V620 (`qwen4-35b-mtp2` / `qwen4-35b-mtp0`). **Merged** [`#265`](https://github.com/opengfx1030/vllm-rdna/pull/265) (5 Dec 16:35 UTC): HI2 v5.0 runtime. **Merged** [`#266`](https://github.com/opengfx1030/vllm-rdna/pull/266) (5 Dec 20:55 UTC): `qwen4-35b-hi2-tp1` / `-tp2` + HIP ViT. Pack [`BlivionIaG/Qwen4-35B-A3B-HI2-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-4bpw). **Merged** [`#268`](https://github.com/opengfx1030/vllm-rdna/pull/268) (6 Dec 14:35 UTC): default `gauss_lm_i8` codebook matches the spec (PPL down, same speed). **Merged** [`#270`](https://github.com/opengfx1030/vllm-rdna/pull/270) (8 Dec 12:49 UTC): HI2 **v6.0** (`u24_trellis`) + pack [`BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v6-4bpw); same `qwen4-35b-hi2-tp*` recipes auto-dispatch. `#general` / `#vllm-rdna`. **Not** Hub. — [Qwen4](qwen4.md) / [progress](fork-progress.md). |
| **Flash-Next prefill + mixed-step (`#267` / `#269`)** | **Merged** [`#267`](https://github.com/opengfx1030/vllm-rdna/pull/267) (6 Dec 20:31 UTC): rebased `#250` prefill kernels onto `rdna_extras`. **Merged** [`#269`](https://github.com/opengfx1030/vllm-rdna/pull/269) (7 Dec 01:07 UTC): rebased `#262` MixedStepController / W8A16 small-M / adaptive MTP. `flashnext-w8a8-mtp4` defaults `MTP_DYNAMIC_MODE=adaptive`, `DECODE_STALL_MS=285`, `DECODE_SHARE=0.20`. HEAD **removes** `#36` dynamic prefill. Tip `e7dce791`. `#vllm-rdna`. **Not** Hub. — [progress](fork-progress.md). |

Official-fork feature set called out in-channel (HIP): **MXFP4**, **AWQ INT4**, **GPTQ INT4**, GDN
prefill/decode linear attention, FA-RDNA2, one-shot all-reduce, FULL_AND_PIECEWISE, EXL3, MTP=2.
Treat Hub **`v0.31.0-extras`** as the current extras bake; clone HEAD (now **0.34**) or pull
org GHCR nightly for work after that tag. Do **not** use GHCR **`:v0.34.0`** for Inkling
(19 Nov snapshot). Prefer `:nightly` / `:nightly-0.34.0-rocm7.14.0`.
Readable snapshot: [Fork progress](fork-progress.md).

---

## The `rdna_extras` fork {#the-rdna_extras-fork}

<a id="the-rdna2_extras-fork-fork-1"></a>

The official extras source is
[`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) on the default **`rdna_extras`**
branch (formerly personal `blivioniag/vllm` `rdna2_extras` — public repo **404** today). It adds
hand-written **RDNA2 HIP kernels** and the vLLM plumbing to dispatch to them.

Current Hub extras bakes (`v0.28.0-extras`, **`v0.31.0-extras`**) clone this org branch via
[`vllm-rdna-docker`](https://github.com/opengfx1030/vllm-rdna-docker) (`VLLM_REPOSITORY=…/opengfx1030/vllm-rdna.git`,
`VLLM_REF=rdna_extras`). Older `v0.26` / `v0.27.1-extras*` bake targets still name the removed
personal `BlivionIaG/vllm` @ `rdna2_extras` clone. Pull Hub **`v0.31.0-extras`** for serving;
clone the org repo to contribute.

Why it exists: RDNA2 (gfx1030) has **no matrix/WMMA cores** — those arrived with RDNA3 (`gfx11xx`). So
quantized GEMM, attention, and MoE have to be implemented efficiently on RDNA2's regular vector ALUs.
This fork does exactly that (with RDNA3 WMMA variants where it makes sense).

**INT4/W4A16 on gfx1030** does not use native int4 compute. The RDNA2 kernels dequant on the fly using
**vdot2 fp16** instructions with int4 packed via `dp4a`. Community testing found no faster INT8-based
HIP kernel vs fp16 for these paths — fp16 dequant is the winning approach on V620.

## Branches

| Branch | Purpose |
|---|---|
| `main` | Fork baseline tracking upstream vLLM. |
| `rdna_extras` | **Default.** Aggregated RDNA extras (HIP kernels, EXL3 WIP, …). File PRs here. |

Historical names on the old personal fork (`feat/enable-gfx1030`, `perf/rdna2_w4a16`, `rdna2_extras`)
are superseded. Only the older `v0.26` / `v0.27.1-extras*` bake targets still name that removed
repo; current extras bakes use `VLLM_REF=rdna_extras` on `opengfx1030/vllm-rdna`.

## What's in it

The custom device code lives under `csrc/rocm/*_rdna2.cu` (with `_rdna3` variants where WMMA applies),
wired into vLLM through Python kernel/layer modules and covered by targeted tests under
`tests/kernels/`.

### Attention

- `fa_rdna2.cu` — a **FlashAttention** kernel tuned for RDNA2, exposed via
  `vllm/v1/attention/ops/fa_rdna2_backend.py` and the `vllm/v1/attention/backends/rdna_attn.py` backend.
  Now supports **`head_size=256`** on gfx10x (needed for Qwen3.8-27B-AWQ-INT4; previously capped at 128
  and caused Triton GDN compile hangs). `#vllm-rdna` (Sep 22–24): when the extras fork went public
  the maintainer **dropped the FP16 FA pieces** to focus on validating **W4A16**. In-tree `fa_rdna2`
  is still the org target, but it is **currently disabled / not working** after the `#17` stack
  changes (prefix-cache + piecewise first). Independent
  [`2kiss/flash-attention-rdna2`](https://github.com/2kiss/flash-attention-rdna2) is **stale** —
  do not treat it as a drop-in. **Needs verify.**
- `sparse_mla_rdna2.cu` + `rocm_rdna2_mla_sparse.py` — **sparse MLA** (multi-head latent attention,
  DeepSeek-style).
- `indexer_paged_mqa_rdna2.cu` — paged **MQA** indexer.

### Quantized GEMM (mixed-precision linear)

- `q_gemm_rdna2.cu` / `q_gemm_rdna2_prefill.cu` (+ `q_gemm_rdna2_common.cuh`) — **W4A16** quantized GEMM
  for decode and prefill.
- `q_gemm_w8a16_fp8_rdna2.cu`, `gemm_w8a8_fp8_dense_rdna2.cu` — **FP8** W8A16 / W8A8 paths.
- `qdq_4_rdna2.cuh`, `qdq_8_rdna2.cuh`, `qdq_fp8_rdna2.cuh` — quant/dequant helpers.
- Python: `model_executor/kernels/linear/mixed_precision/rdna2_w4a16.py`,
  `.../scaled_mm/rdna2_w8a16_fp8*.py`, `rdna2_w8a8_fp8.py`, and the `rdna_hybrid_w4a16.py` selector.
- **EXL3** (in-tree on `rdna_extras`; `#announcements` 11 Oct 2026 lists it on the **v0.31.0**
  extras bake / `RECIPE=27b-exl3`): `exl3_hadamard.cu`, `exl3_dot2_*.cu`, plus
  `vllm/.../quantization/exl3.py`. Still **experimental**. `#vllm-rdna` (Sep 24):
  [`rdna_extra/v0.29.0`](https://github.com/opengfx1030/vllm-rdna/tree/rdna_extra/v0.29.0)
  added **mul1** so existing EXL3 packs can load. `#vllm-rdna` (Sep 29–30) + `rdna_extras`
  commits (30 Sep–1 Oct): mul1 / K=1..8 plus the v0.30 loader rewrite are **on HEAD** and
  **GPU-run on gfx1030** (215/215 tests; 27B 3.00 bpw mul1 TP=4 graphs). `#vllm-rdna`
  (Oct 2): that path is **mul1-tested only** — 3inst packs are untested. Draft
  [`#32`](https://github.com/opengfx1030/vllm-rdna/pull/32) was the earlier kernel-port PR.
  Older Hub `v0.27.1-extras*` tags do **not** have this — [Quantization](quantization.md#experimental-exl3-and-quark-vllm-rdna-sep-2026).

### MoE (mixture of experts)

- `moe_q_gemm_rdna2.cu`, `moe_w8a16_rdna2.cu`, `moe_w8a16_fp8_rdna2.cu` — quantized expert GEMMs.
- Python experts `fused_moe/experts/rdna2_mxfp4_moe.py`, `rdna2_w8a16_fp8_moe.py`, and
  `compressed_tensors` MoE glue (`..._fp8_rdna2`, `..._w4a4_mxfp4_rdna2`, `..._wna16_rdna2`).

`#vllm-rdna` (Sep 19): a quality A/B reported the fused **HIP MoE** kernel is **not deterministic**.
On the same server and the same tokens, about **3.5%** of the most-probable tokens changed between
runs, costing about **+0.2–0.3%** perplexity versus the best reference that host could run. The
**Triton MoE** path was **bit-identical** across repeats. Cause not isolated (fp16 accumulation
order vs a real race). Proposed, **not landed** as of Sep 19: replace the `atomic_add_pk4_f16`
CAS loop with `global_atomic_add_f32` (fewer atomics, possibly worse bandwidth). `#vllm-rdna`
(Sep 30): an **fp32 deterministic** MoE mode was described as **opt-in** because it **cuts
throughput** — flag name was **not** posted; do not invent an env var. Default stays the
faster path. **Needs verify** — do not switch kernels on this note alone.

### GDN (gated delta-net / linear attention)

Kernels for gated-delta-net models (e.g. Qwen3.8-27B hybrid linear attention). As of Aug 2026 the
full GDN chain is **hand-ported to HIP** — no Triton JIT on the hot path:

| Kernel | File | Role |
|---|---|---|
| Decode | `gdn_decode_rdna2.cu` | Packed decode; fork microbench reports ~9.3× vs Triton at B=1 (**community**) |
| Prefill prep | `gdn_prefill_prep_rdna2.cu` | Q/K/V staging |
| Prefill KKT | `gdn_prefill_kkt_rdna2.cu` | KKT accumulation |
| Prefill solve WY | `gdn_prefill_solve_wy_rdna2.cu` | WY solve |
| Prefill delta_h | `gdn_prefill_delta_h_rdna2.cu` | Delta-h update |
| Prefill output | `gdn_prefill_o_rdna2.cu` | Output projection |

This replaces the Triton FLA GDN path that previously caused 16k/1k prefill hangs and slow decode on
hybrid models. Recent tuning commits improved delta_h register pressure, o-kernel block-vector width,
and prep-kernel vectorization.

## Using it

The easiest path is a prebuilt **`-extras`** image — no compilation required:

```bash
docker run -it --rm \
  --device /dev/kfd --device /dev/dri --group-add video --group-add render \
  --security-opt seccomp=unconfined --ipc host -p 8000:8000 \
  docker.io/blivioniag/vllm-rdna:v0.31.0-extras \
  vllm serve <model> --dtype float16
```

See [Running (Docker)](running.md) for the full run recipe and [Building images](images.md)
for how the `-extras` variant is produced (`VLLM_VARIANT=extras-fork`, current extras targets
`VLLM_REF=rdna_extras` on `opengfx1030/vllm-rdna`).

## Kernel dispatch on gfx1030

On `-extras` images, vLLM picks kernels based on quantization format:

| Quant method | Kernel selected | How to force |
|---|---|---|
| GPTQ (`AutoGPTQLinearMethod`) | `RDNA2W4A16LinearKernel` | `VLLM_DISABLED_KERNELS=ExllamaLinearKernel,TritonW4A16LinearKernel` |
| AWQ (dense, gfx10x) | `RDNA2W4A16LinearKernel` | Same `VLLM_DISABLED_KERNELS` as GPTQ; AWQ dense now routes through the native W4A16 kernel |
| FP8 W8A16 / W8A8 | `gemm_w8a16_fp8_rdna2` etc. | Automatic on `-extras` when model uses FP8 |

Check startup logs for lines like `Using RDNA2W4A16LinearKernel for AutoGPTQLinearMethod`. If you see
`TritonW4A16LinearKernel` or `ExllamaLinearKernel` instead, the RDNA2 quant path isn't active.

### Attention backends

- `VLLM_USE_RDNA2_FA=1` — enables the custom `fa_rdna2.cu` FlashAttention backend on **Hub `-extras`**.
  `#vllm-rdna` (Sep 15): on current **Flash-Next / `rdna_extras` HEAD**, native FA is still **WIP** —
  community A/B used `VLLM_USE_RDNA2_FA=0` (and sometimes `VLLM_GDN_HIP_PREFILL=0`) when chasing PP3
  correctness. Do not copy that disable onto a working 0.27.1 `-extras` 27B serve.
- `--attention-backend RDNA_ATTN` — alternative RDNA-tuned attention path (useful for Qwen models with
  head size 256 where generic AMD Triton FA is slow or broken).
- `FLASH_ATTENTION_TRITON_AMD_ENABLE=TRUE` — enables AMD Triton FA as a fallback; often slower on gfx1030.
- Optional FA-RDNA2 knobs on `rdna_extras` (`rdna_attn.py`, Oct 2026): `VLLM_FA_RDNA2_GQA_MODE`
  (default `subgroup`), `VLLM_FA_RDNA2_SPLIT_DECODE` (default `1`). A/B only — not a serve recipe.

`#vllm-rdna` (13 Oct): FA-RDNA2 is **general attention**, not “dense models only”. On **Flash-Next**,
full-attention layers are owned by the **QSA** path (`Qwen4ExpQSA*`), which picks its Triton backend
directly and **does not** consult `--attention-backend` / `VLLM_USE_RDNA2_FA`. Seeing Triton in the
stack for those layers is expected. A full switch would need HIP **QSA split-K** attention plus
**INT4 PLE n-gram** lookup — still open work (community cited fork backlog around `#64`). Prefer
not treating FA flags as a Flash-Next speed lever until that lands —
[troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-fa-rdna2-partial).

On v0.27.1, hybrid GDN models may still auto-select `ROCM_ATTN` even with `VLLM_USE_RDNA2_FA=1` for the
attention layers — that's expected. The GDN linear-attention layers now use the native HIP kernels above
(not Triton FLA). For graph capture issues, see
[CUDA graphs](configuration.md#cuda-graphs-preferred-over---enforce-eager) and
[vLLM troubleshooting](../troubleshooting/vllm.md#cuda-graph-capture-crashes).

### CUDA graph capture (TP comm fix)

A common `_SimpleCData.__new__` crash during V2 cudagraph capture on multi-GPU TP setups was fixed by
marking TP communication wrappers with `allow_in_graph`. With current `-extras` images, CUDA graphs
are the preferred fast path — you should not need `--enforce-eager` for this class of failure anymore.
On multi-GPU, if AOT compile cache replay misbehaves, try
`VLLM_USE_AOT_COMPILE=0 VLLM_DISABLE_COMPILE_CACHE=1`.

### Disabling fallback kernels

```bash
export VLLM_DISABLED_KERNELS=ExllamaLinearKernel,TritonW4A16LinearKernel
```

This is the main lever for forcing GPTQ onto the native RDNA2 W4A16 path. The variable accepts a
comma-separated list of kernel class names registered in vLLM's linear-kernel registry.

To test Exllama instead (still relevant on some quants per `#general`):

```bash
--linear-backend exllama
```

Omit `VLLM_DISABLED_KERNELS` when testing Exllama — it competes with the RDNA2 kernel for dispatch.

## Building from source (advanced)

Create the venv and install torch first — the ROCm 7.2.0 and 7.14.0 commands are on
[Host venv](host-venv.md). `Dockerfile.vllm` then does an editable install (not
`requirements/dev.txt`):

```bash
git clone -b rdna_extras https://github.com/opengfx1030/vllm-rdna.git
cd vllm-rdna
export PYTORCH_ROCM_ARCH=gfx1030
export ROCM_HOME="${ROCM_HOME:-/opt/rocm}"
VLLM_USE_PRECOMPILED=0 ENABLE_CK=0 FLASH_ATTENTION_TRITON_AMD_ENABLE=TRUE \
  uv pip install -e . --no-build-isolation
```

On ROCm 7.2.0 only, add `--torch-backend=rocm7.2`. On 7.14.0, leave it off and install the
multi-arch device wheels first. Details: [Host venv](host-venv.md).

The kernels have their own tests, e.g.:

```bash
pytest tests/kernels/quantization/test_rdna2_w4a16.py
pytest tests/kernels/attention/test_fa_rdna2_shape_sweep.py
```

> These kernels are actively evolving. Treat the fork as experimental, pin to a known-good image tag for
> reproducible serving, and file issues on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna/issues) if you hit correctness or
> performance problems.
