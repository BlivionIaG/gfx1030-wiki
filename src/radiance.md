# Radiance (gfx1030 fork)

Main gfx1030 inference engine since **2026-12-24** ([silicon lock @ `b6b265df`](https://github.com/BlivionIaG/rdna-hip-wiki/blob/b6b265dfaec8e34a314e80da94efba4963d712a6/silicon/hip-craft/radiance-libgfx1030.md)). Custom engine: [hix2](./hix2.md). Secondary vLLM path: [vLLM](./vllm/overview.md). Community tok/s are **Needs verify** in [Verification status](./reference/verification.md#radiancemd).

**2027-01-02.** Branch `gfx1030` tip is [`696e6c85`](https://github.com/opengfx1030/radiance/commit/696e6c85a4fc011a5bcfa985041fa83c6c4f81f8) (merge of [`#142`](https://github.com/opengfx1030/radiance/pull/142); includes [`#151`](https://github.com/opengfx1030/radiance/pull/151)). Earlier tips: [`581a9c1c`](https://github.com/opengfx1030/radiance/commit/581a9c1c0f8c48ea599f845569581f79a0c7dbf4) (merge of [`#146`](https://github.com/opengfx1030/radiance/pull/146)), [`f8255c35`](https://github.com/opengfx1030/radiance/commit/f8255c35f421ccabff3495c5b07a484db2c124e3) (merge of [`#136`](https://github.com/opengfx1030/radiance/pull/136)), [`6b7e23ab`](https://github.com/opengfx1030/radiance/commit/6b7e23aba1f1060acafeb0b2e405a270679629d5) (merge of [`#73`](https://github.com/opengfx1030/radiance/pull/73)), [`eff4f5a8`](https://github.com/opengfx1030/radiance/commit/eff4f5a8254144088b8dc09e7aa5e664c522762d) (merge of [`#117`](https://github.com/opengfx1030/radiance/pull/117)), and [`8a2249d1`](https://github.com/opengfx1030/radiance/commit/8a2249d1a401a6bc64e847128a8f99cbce9b789b) (merge of [`#132`](https://github.com/opengfx1030/radiance/pull/132)). HIP/ISA notes live on rdna-hip-wiki, not here: [PR #95 @ `a700c1c2`](https://github.com/BlivionIaG/rdna-hip-wiki/blob/a700c1c2e19bdd3a5eda4463bb0856a0ffd0c93c/silicon/hip-craft/radiance-libgfx1030.md) (`#73`), [PR #96 @ `f3687194`](https://github.com/BlivionIaG/rdna-hip-wiki/blob/f368719409a3c2cd986a0806a0bf5daf102c14be/silicon/hip-craft/radiance-libgfx1030.md) (`eff4f5a8`), [PR #97 @ `59bfcabb`](https://github.com/BlivionIaG/rdna-hip-wiki/blob/59bfcabb3555ae88fb8a8109fab5f59b27db0899/silicon/hip-craft/radiance-libgfx1030.md) (`8a2249d1`), [PR #98 @ `b6b265df`](https://github.com/BlivionIaG/rdna-hip-wiki/blob/b6b265dfaec8e34a314e80da94efba4963d712a6/silicon/hip-craft/radiance-libgfx1030.md) (`f8255c35`).

[`opengfx1030/radiance`](https://github.com/opengfx1030/radiance) is the gfx1030 fork of [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance) (`libgfx1030` for gfx1030–gfx1036 takes priority over upstream `libr2d`). Default branch **`gfx1030`**. C++20 / HIP ([README @ `696e6c85`](https://github.com/opengfx1030/radiance/blob/696e6c85a4fc011a5bcfa985041fa83c6c4f81f8/README.md)). `#radiance` (24 Dec): Codeberg returned **404**. Clone this GitHub fork. Merged [`#2`](https://github.com/opengfx1030/radiance/pull/2) (10 Dec 2026) is the **2.9.0** rebase plus TP8. Merged [`#38`](https://github.com/opengfx1030/radiance/pull/38) (17 Dec) is upstream **v2.10.1**. Merged [`#79`](https://github.com/opengfx1030/radiance/pull/79) (25 Dec) is upstream **v2.13.0** (`RAD_ABI_VERSION` **53**). `#radiance` / `#general` (9–11 Dec); `#radiance` (17–25 Dec).

## Docker {#docker}

Hub [`stilldeadcode/radiance`](https://hub.docker.com/r/stilldeadcode/radiance) bundles RDNA3 / RDNA4 / Halo, **not** this fork’s `libgfx1030`. `#radiance` (17 Dec) pointed at the org package: [`ghcr.io/opengfx1030/radiance`](https://github.com/opengfx1030/radiance/pkgs/container/radiance).

`.github/workflows/docker-image.yml` builds `docker/Dockerfile.rdna` with `GPU_TARGETS=gfx1030` and `ROCM_VERSION: 10.2.0`. A push to `gfx1030` promotes the digest to:

```sh
docker pull ghcr.io/opengfx1030/radiance:nightly
# aliases follow gfx1030; older :nightly-2.10.1-rocm10.2.0 is the #38 tag
```

Merged [`#36`](https://github.com/opengfx1030/radiance/pull/36) (17 Dec): FFmpeg **9.1**; default `WITH_HFGET=1` so `--model org/repo` works (`curl` / `jq` / CA bundle). Host needs Docker plus an `amdgpu` driver that can run **ROCm 10.2** — not a host ROCm SDK. **ROCm 10.2** is a lab bucket here, not the vLLM pin. Flags and compose: fork [`docs/DOCKER.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DOCKER.md). Copy keys, not a home path. **Fork-source / Needs verify** (anonymous GHCR pull not confirmed on this wiki).

## Build

Clone and build when you are not using the org image:

```sh
git clone https://github.com/opengfx1030/radiance.git
cd radiance
./build.sh
```

README: C++20 clang from ROCm **10.1**; **7.2** also supported; set `ROCM_PATH` if not `/opt/rocm`. From a build tree:

```sh
export RADIANCE_HOME=$PWD/build/radiance_home
build/bin/radiance --config /path/to/radiance.yaml --check
build/bin/radiance --config /path/to/radiance.yaml
```

Keys are in [`docs/GUIDE.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/GUIDE.md). Copy keys, not a home path. Enable [PCIe P2P](./tuning/p2p.md) the same way as for vLLM TP.

## Limits

| Constraint | Status |
|---|---|
| Pipeline parallelism | `#general` (10 Dec) / `#radiance` (14 Dec): no PP, and **none expected**. Eight cards use **TP8**, not PP. DISAGG is a prefill/decode split, not PP. **Community.** |
| DeepSeek-V4.1 / GLM-5.3 / ERNIE-5.5 | GLM / ERNIE still did not load on gfx1030 (`#radiance` 10 Dec). DeepSeek-V4.1-Flash kernels **merged** [`#26`](https://github.com/opengfx1030/radiance/pull/26) (15 Dec); 1214 IQR-V4 loader **merged** [`#28`](https://github.com/opengfx1030/radiance/pull/28) (16 Dec); prefill/decode/collectives **merged** [`#34`](https://github.com/opengfx1030/radiance/pull/34) (16 Dec). After **v2.13.0** [`#79`](https://github.com/opengfx1030/radiance/pull/79), 1214 would not load until [`#81`](https://github.com/opengfx1030/radiance/pull/81) (25 Dec). [`#53`](https://github.com/opengfx1030/radiance/pull/53) (BF16 compressor GEMM) and [`#61`](https://github.com/opengfx1030/radiance/pull/61) (exact IQR MoE prefill) **merged** 25 Dec. 8K+ prefill can hang unless `RADIANCE_AQL_CHAIN=0` — [DeepSeek](#deepseek). **Fork-source**, not wiki-tested. [Cilla](https://github.com/crispyging/cilla-v620) is the other HIP path. |
| TP8 | Merged [`#20`](https://github.com/opengfx1030/radiance/pull/20) (14 Dec, `1bf3e634`) onto default `gfx1030`: 8-rank all-reduce (`ar_twoshot_8rank_ti8`) and QSA `h256_gqa3_bs4`. Folded [`#21`](https://github.com/opengfx1030/radiance/pull/21) (physical 8-card selftests) and [`#23`](https://github.com/opengfx1030/radiance/pull/23) (TP8 prefill). [`#2`](https://github.com/opengfx1030/radiance/pull/2) only declared TP8. Community 8-card serving still **Needs verify.** [TP8](#tp8). |
| Flash-Next / Qwen4 prefill | Merged [`#24`](https://github.com/opengfx1030/radiance/pull/24) (14 Dec). **Fork-source** 4× V620 tables — [prefill `#24`](#prefill-24). Not a vLLM recipe. |
| Flash-Next decode `#30` | Merged [`#30`](https://github.com/opengfx1030/radiance/pull/30) (16 Dec). **Fork-source** 4× V620 BetterBench — [decode `#30`](#decode-30). Prefill unchanged. |
| Org GHCR image | [`ghcr.io/opengfx1030/radiance:nightly`](https://github.com/opengfx1030/radiance/pkgs/container/radiance) (`#36`, 17 Dec). Not Hub `stilldeadcode/radiance`. [Docker](#docker). |
| Upstream v2.10.1 | Merged [`#38`](https://github.com/opengfx1030/radiance/pull/38) (17 Dec). `RAD_ABI_VERSION` **51**. [v2.10.1](#v2101). |
| Upstream v2.13.0 | Merged [`#79`](https://github.com/opengfx1030/radiance/pull/79) (25 Dec). `RAD_ABI_VERSION` **53**. Keeps `arch/nemochonk` next to upstream `arch/mistrallarge5`. [v2.13.0](#v2130). |
| gfx1030 HWS queues | Merged [`#37`](https://github.com/opengfx1030/radiance/pull/37) (17 Dec). Eight AQL queues oversubscribe KFD. [`#144`](https://github.com/opengfx1030/radiance/pull/144) / [`#145`](https://github.com/opengfx1030/radiance/pull/145) (31 Dec–1 Jan) fix spare-pool reuse and `queue-reserve: 0`. [HWS](#hws-queues). |
| Exact TP4 `#43` / `#44` | Merged 18 Dec. `tp-wire: exact` AR + decode cliffs. [Exact pass](#exact-pass). |
| Inkling-2-Mini | Merged [`#3`](https://github.com/opengfx1030/radiance/pull/3) (11 Dec): fused q/k/v/r/gate GEMM is optional so gfx1030 can load Inkling 2. Prefill Q/K f16 [`#71`](https://github.com/opengfx1030/radiance/pull/71) (26 Dec); packed-verify f16 scores [`#72`](https://github.com/opengfx1030/radiance/pull/72) (27 Dec). Not a vLLM recipe. |
| TP3 | `#radiance` (26 Dec) asked; 27 Dec merges [`#74`](https://github.com/opengfx1030/radiance/pull/74) / [`#75`](https://github.com/opengfx1030/radiance/pull/75) / [`#88`](https://github.com/opengfx1030/radiance/pull/88) / [`#89`](https://github.com/opengfx1030/radiance/pull/89) / [`#92`](https://github.com/opengfx1030/radiance/pull/92) put three-rank collectives on `gfx1030`. **Fork-source.** Community 3-card serving **Needs verify.** [HEAD 25–27 Dec](#head-25-27-dec). |
| `#93` / [`#95`](https://github.com/opengfx1030/radiance/issues/95) | Merged [`#93`](https://github.com/opengfx1030/radiance/pull/93) (27 Dec) 8K+ prefill / 180 W decode. Issue **#95** (Qwen4 `qwen4exp` repeated ~4K prompt) is **closed** 27 Dec 2026. Tip is now [`696e6c85`](https://github.com/opengfx1030/radiance/commit/696e6c85a4fc011a5bcfa985041fa83c6c4f81f8). [HEAD](#head-25-27-dec). |
| Same-engine concurrency | `#radiance` (11 Dec): still being worked on. Prefill/decode **disaggregation** is the documented split — [DISAGG](#disagg). Load-aware draft depth is an engine knob — [`draft-depth-load`](#draft-depth-load). **Community / Needs verify.** |
| Launch / spill tuning | Merged [`#12`](https://github.com/opengfx1030/radiance/pull/12) (12 Dec, `1258aa28`): libgfx1030 review fixes and gfx1030 launch/spill tuning. **Fork-source.** Community 13 Dec 1× benches used this tree — [1× V620](#community-1x). |
| NemoChonk / Mistral 5 | Merged [`#48`](https://github.com/opengfx1030/radiance/pull/48) (23 Dec): Nano-95B / Flash-422B, native MTP, MXFP4 on gfx1030. Rotated **`i6r` / `i4r`** KV: merged [`#151`](https://github.com/opengfx1030/radiance/pull/151) (1 Jan 2027). Open [`#149`](https://github.com/opengfx1030/radiance/pull/149) is M5N TP4 kernel work — **not** the tip. **Fork-source.** [NemoChonk](#nemochonk). |
| Muse Glimmer 1.5 | Merged [`#55`](https://github.com/opengfx1030/radiance/pull/55) (20 Dec) TP4 prefill; [`#60`](https://github.com/opengfx1030/radiance/pull/60) (21 Dec) stops Muse channel headers leaking into content. **Fork-source.** [Muse](#muse-glimmer). |
| Hy4.1-flash | Merged [`#76`](https://github.com/opengfx1030/radiance/pull/76) (25 Dec): RDNA2 kernels + DFly2.1. Follow-up [`#87`](https://github.com/opengfx1030/radiance/pull/87) (27 Dec) MLA / indexer / junction / decode chaining. **Fork-source.** [Hy4.1](#hy41-flash). |
| Flash-Next `#73` | Merged [`#73`](https://github.com/opengfx1030/radiance/pull/73) (25 Dec) QFN TP4 prefill/decode. **Fork-source.** Discord tok/s stay **Needs verify**. [QFN `#73`](#qfn-73). |
| Qwen4 GQA-8 QSA `#70` | Merged [`#70`](https://github.com/opengfx1030/radiance/pull/70) (27 Dec): QSA union attention for GQA 8 (Qwen4-35B-A3B prefill). PR claims **+31%** prefill. **Fork-source / Needs verify.** |

## TP all-reduce (`tp-wire`) {#tp-wire}

[`docs/GUIDE.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/GUIDE.md): `tp-wire` is `exact` (default) or **`wht6`** (lossy int8 / WHT6 all-reduce above `tp-wire-min-kb`). The same guide: `tp-wire: wht6` reduces all-reduce traffic on PCIe. `#radiance` (11 Dec): a 4× V620 host whose prefill was about half of another 4× **180 W** box was pointed at `tp-wire: wht6`. **Community / Needs verify.** Not a power-cap change — still enable [PCIe P2P](./tuning/p2p.md).

```yaml
models:
  m:
    model: /path/to/model.rad
    tp: 4
    tp-wire: wht6
```

`#radiance` (14 Dec): try **`tp-wire: wht6`** and **`exact`** when A/B-ing TP8. GUIDE documents both. **Needs verify.**

## TP8 (8 cards) {#tp8}

Not a recipe. Merged [`#20`](https://github.com/opengfx1030/radiance/pull/20) (14 Dec, `1bf3e634`) onto default `gfx1030`:

- 8-rank compressed all-reduce for `tp-wire: wht6` (`ar_twoshot_8rank_ti8`); exact oneshot/twoshot fallback below `min_bytes`. `#23` defaults large exact BF16 8-rank two-shot reductions to **ring** peer order (`R2D_AR8_FORM_RING`, ≥1 MiB / ≥524288 elements). Explicit `form` overrides still win.
- TP8 QSA paged attention `h256_gqa3_bs4` (24 Q / 2 KV heads at TP8 = **gqa=3**, `head_dim=256`, `block_size=4`) across `bf16kv` / `fp8kv` / `i8` / `i4r` / `i6r`. Without that kernel, Qwen3.8-Flash-Next TP8 failed startup (`gqa=3` had no `attn_paged` row).
- [`#21`](https://github.com/opengfx1030/radiance/pull/21) adds opt-in physical 8-card `r2d_selftest` (`--phys8`). The `#21` / `#23` PR bodies are labeled AI-generated; `#20` says those commits were reviewed before merge.
- Prefill extras folded from `#23`: 16-byte pinned checkpoint shard stride (disk layout unchanged) and coalesced `ngram_ids` writes.

`#radiance` (14 Dec): one **8× V620** host served `qwen3.8-next-flash-iqr-v4.rad` (~**121.7 GB**, IQR-v4 weights, i8 KV, spechub MTP `num-speculative-tokens: 5`) on the `#20` tree. Aggregate decode at concurrency **c4–c16** lagged vLLM-rdna **w8a8** on the same class of host. Community attributed the Radiance side to TP8 all-reduce plus scheduler knobs `mixed-step-target-ms: 100` / `prefill-span: 2`. **Community / Needs verify.** Copy keys, not host paths. vLLM still reports more KV per GPU on that comparison.

### `rocprofv3` hangs {#rocprofv3}

`#radiance` (14 Dec): `rocprofv3 --kernel-trace` deadlocks in `queue_interposition.cpp:374` on Radiance AQL signals. Use `rad-kbench` or Radiance’s own profiler instead. **Community / Needs verify.**

### n-gram table placement {#ngram-placement}

`ngram-placement` is an engine key (`disk`, `ram`, `vram`, plus `ram=DIR` / `disk=DIR`). [`docs/ARCHITECTURES.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/ARCHITECTURES.md) tells DeepSeek-V4.1 to use `ngram-placement: disk`. Flash-Next’s PLE table is large (compose notes ~**47.7 GiB**); `ram` wants a raised memlock limit — [`docs/DOCKER.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DOCKER.md). `#radiance` (15 Dec): one TP8 host reported higher prefill after switching the table from disk to RAM. **Community / Needs verify.** Not a recipe. Copy the key, not a host path.

```yaml
models:
  m:
    model: /path/to/model.rad
    ngram-placement: ram
```

### Load-aware draft depth {#draft-depth-load}

`draft-depth-load` / `draft-depth-load-from` exist in `core/config.cpp` (NOTICE; example in `deploy/compose/unified-128.radiance.yaml`). A step that drafts for `draft-depth-load-from` or more sequences can drop extra MTP rounds when they do not pay. `#radiance` (15 Dec): community A/B used `draft-depth-load: on` and `draft-depth-load-from: 2`. **Not a recipe.** The GUIDE key table does not list these; they are still real flags.

## Prefill `#24` (4× V620) {#prefill-24}

Merged [`#24`](https://github.com/opengfx1030/radiance/pull/24) (14 Dec). Author-host **4× V620**, HIP 7.15. **Fork-source**, not wiki-tested. Decode c=1 is slightly down on Flash-Next; do not treat the prefill gain as a decode win.

| Model | Topology | Prefill mean (2K–64K, tok/s) | Notes |
|---|---|---:|---|
| Qwen3.8-Flash-Next IQR-v4 | TP4 | **4,394 → 5,008 (+14%)** | Cold `bench_flashnext.py`. 8K+ mean **4,552 → 5,196**. |
| Qwen4-35B-A3B bf16 | TP4 | **6,854 → 7,320 (+6.8%)** | `all_vram`. 64K **+9.2%**. Discord 14 Dec “~7300 tok/s” is this table. |
| Qwen4-35B-A3B bf16 | TP2 / TP1 | **+1.2% / ~flat** | TP1 2K had a cold host-pool outlier. |

Not a vLLM recipe — [Qwen4 on vLLM](./vllm/qwen4.md), [Flash-Next serve](./vllm/flash-next-serve.md).

## Decode `#30` (4× V620) {#decode-30}

Merged [`#30`](https://github.com/opengfx1030/radiance/pull/30) (16 Dec, `b36134d2`): `libgfx1030` Flash-Next / `qwen4exp_fp8` decode and concurrency. Author-host **4× V620** TP4, P2P on, L80 BetterBench 0.6.1, MTP `spec=7`, pack `qwen3.8-next-flash-iqr-v4.rad`. **Fork-source**, not wiki-tested. Prefill 2K–64K stayed within **±0.4%**.

| Metric | Before | After |
|---|---:|---:|
| Single-stream weighted median | 197.2 tok/s | **215.4 tok/s (+9.2%)** |
| Concurrency c=1 / c=4 / c=8 | 186.3 / 335.3 / 406.8 | **199.5 / 351.0 / 424.7** |

Not a vLLM recipe — [Flash-Next serve](./vllm/flash-next-serve.md).

## v2.10.1 {#v2101}

Merged [`#38`](https://github.com/opengfx1030/radiance/pull/38) (17 Dec, `12a59566`): StillDeadcode tag **v2.10.1** into default `gfx1030`, `RAD_ABI_VERSION` **51**. Author-host **4× V620** Flash-Next TP4 `tp-wire: wht6` / `kv-cache-dtype: i8` 16K cold prefill **4,749.8 → 5,252.7** tok/s after the `r2d_moe_iqr` `g.chain` prefill fix. **Fork-source**, not wiki-tested. Nightly GHCR follows `gfx1030` — [Docker](#docker).

## v2.13.0 {#v2130}

Merged [`#79`](https://github.com/opengfx1030/radiance/pull/79) (25 Dec, `75d3f7ee`): StillDeadcode tag **v2.13.0** into default `gfx1030`, `RAD_ABI_VERSION` **53**. Non-rebasing merge so open PRs stay. Keeps fork `arch/nemochonk` (and `libgfx1030/r2d_nemochonk.hip`) next to upstream `arch/mistrallarge5` so existing `arch=nemochonk` `.rad` files still load. `#73` QFN kernel work is supposed to stay intact. **Fork-source.** DeepSeek-V4.1-Flash-1214 did **not** load on this tree until [`#81`](https://github.com/opengfx1030/radiance/pull/81) — [DeepSeek](#deepseek).

## gfx1030 HWS queues {#hws-queues}

Merged [`#37`](https://github.com/opengfx1030/radiance/pull/37) (17 Dec). On gfx1030, KFD exposes **`num_cp_queues = 8`**. ROCr already holds one compute queue, so **seven** Radiance AQL queues fit; an eighth oversubscribes the HWS runlist and CWSR-slices to **~99% idle** `gpu_busy_percent`. Multi-model fleets hit that after `lane1` (high-priority stream) opened.

- Default: if a high-priority spare would exceed the cap, Radiance **downgrades** that stream to normal priority (log at `RAD_INFO`). `RADIANCE_AQL_HIGH_PRIORITY=1` forces the old path; `=0` always downgrades.
- `memory.queue-reserve: 0` is now valid (was rejected). `0` skips idle reserve pre-open.
- Author-host 4× V620 3-model fleet (image + TTS): 1024 T2I **9.53 → 7.90 s** with idle busy **99% → 0%**. **Fork-source / Needs verify.**
- Merged [`#144`](https://github.com/opengfx1030/radiance/pull/144) (31 Dec): high-priority `lane1` reuses the spare AQL pool instead of opening a ninth queue.
- Merged [`#145`](https://github.com/opengfx1030/radiance/pull/145) (1 Jan 2027): `memory.queue-reserve: 0` no longer trips Fleet startup; auto-reserve log is honest. Merged [`#146`](https://github.com/opengfx1030/radiance/pull/146) registers `qsa_norm_work_pool_tail_{fp8,i8}` on `libgfx1030`. **Fork-source.**

This is a **queue-cap** bug, not a [Navi 21 GPU reset](./troubleshooting/general.md#navi21-gpu-reset). The reset thread’s `Runlist is getting oversubscribed` dmesg is the same KFD class of warning.

## Exact TP4 `#43` / `#44` {#exact-pass}

Not a wiki-tested recipe. Author-host **4× V620**, `tp-wire: exact`, `kv-cache-dtype: i8`, Flash-Next (`qwen38-flash-next`), 200 W cap. **Fork-source / Needs verify.**

Merged [`#43`](https://github.com/opengfx1030/radiance/pull/43) (18 Dec, Pass 1): 5-kernel `r2d_ar_twoshot_4rank_exact_coded_coarse` for large exact TP4 all-reduce (`overlap=1`, `c.numel >= 65536`). 16K cold prefill `all_reduce` **2,761 → 872 ms/rank (−68%)**. Same PR: i8 logits GEMM, GQA/QSA, BF16 GEMM. NO-MTP decode c=8 **224 → 287** tok/s; c=16 **315 → 388**. Cold prefill mean 2K–64K **3,831 → 4,472** tok/s.

Merged [`#44`](https://github.com/opengfx1030/radiance/pull/44) (18 Dec, Pass 2, stacked on `#43`): HyperConn / GEMM `M=9..64` cliffs; load-aware MTP table widened (`kLoadSeqs` 8→16, jumps 16..128). MTP c=4 aggregate **254 → 366** tok/s vs Pass 1. `#radiance` (17 Dec) already named the `#43` AR path as `tp-wire: exact` + P1-3 coded coarse.

`#radiance` (17 Dec): DeepSeek **concurrent** prefill + decode under multi-agent load can still stall after `#34` — **Community / Needs verify**, not a `#43` claim.

## DeepSeek-V4.1-Flash-1214 {#deepseek}

Not a wiki-tested recipe. Official weights [`deepseek-ai/DeepSeek-V4.1-Flash-1214`](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) (Dec 2026, MIT). Architecture is the same class as 1017; gfx1030 still has no FP4/FP8 instructions — packs below decode those in software.

Merged [`#26`](https://github.com/opengfx1030/radiance/pull/26) (15 Dec, `b19df7eb`): `libgfx1030` DeepSeek-V4.1-Flash kernels (sparse MLA/indexer, GGML quant GEMM, mHC collectives), DSpark MXFP4 in `arch/deepseek41`, and draft-expert VRAM priority. **Fork-source.** The PR body also smoked a 1017-uncensored `.rad` pack on 4× V620 — **Needs verify**.

Merged [`#28`](https://github.com/opengfx1030/radiance/pull/28) (16 Dec, `c19d01b9`): Wave 4 multi-rate IQR-V4 loader for the public pack [`Pearcenator/DeepSeek-V4.1-Flash-1214-YOCO-RCO-IQR-V4-RAD`](https://huggingface.co/Pearcenator/DeepSeek-V4.1-Flash-1214-YOCO-RCO-IQR-V4-RAD) (`deepseek-v4.1-flash-1214-yoco-rco-u2fast.rad`, ~252 GiB, MIT), high-priority collective stream (`lane1`), sample compose [`deploy/compose/deepseek41-tp4-gfx1030.radiance.yaml`](https://github.com/opengfx1030/radiance/blob/gfx1030/deploy/compose/deepseek41-tp4-gfx1030.radiance.yaml), and [`docs/DEEPSEEK41-GFX1030.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DEEPSEEK41-GFX1030.md). **Fork-source.** Not wiki-tested. Copy keys, not a home path.

The sample compose is **4× 32 GiB**, `p2p: "off"`, `tp: 4`, 768K context, `ngram-placement: disk`. `kernels` includes **`spechub`**. `#28` used `tp-wire: wht6` with **`tp-wire-min-kb: 1024`** — the GUIDE default 128 KiB floor pulled concurrent decode into `ti8` on that host. Sidecars named in the compose comments: Minja chat template and a 43-layer expert profile next to the `.rad`. Env knobs the guide **kept**: `RADIANCE_DS41_DSPARK_CAND=32`, `RADIANCE_DS41_COUPLE_QTEMP=0.95`. `RADIANCE_DS41_CHAIN`, `RADIANCE_DS41_STEP_TRIM`, and `RADIANCE_DS41_DEDUP_Q` were **reverted** in that write-up. Asymmetric PCIe (`x8` + `x16`) may want `expert-split`; symmetric `x16` does not.

Merged [`#34`](https://github.com/opengfx1030/radiance/pull/34) (16 Dec, `db918171`): DeepSeek-V4.1-Flash-1214 prefill, decode, host-staged TP4 collectives (`p2p: "off"`), NUMA/DMA placement, and disk-backed Engram prefetch. The same compose/docs now also set `tp-wire: exact`, `gpu-headroom-mib: 96`, `copyless-residents`, and env **`RADIANCE_PREFILL_RING_SCALE=1.5`** (asymmetric prefill rings). Linux kernels **below KFD 1.17** get a `KFD_IOC_QUEUE_TYPE_SDMA` fallback so hardware SDMA replaces compute blits. **Fork-source.** Copy keys from the current compose file.

```yaml
models:
  deepseek-v4.1-flash:
    model: /path/to/deepseek-v4.1-flash-1214-yoco-rco-u2fast.rad
    tp: 4
    p2p: "off"
    tp-wire: exact
    gpu-headroom-mib: 96
    placement: expert_tiered
    ngram-placement: disk
    kv-cache-dtype: fp8
    max-model-len: 786432
    num-speculative-tokens: 3
```

`#radiance` (15–16 Dec): one host whose build did **not** ship `spechub` hit `invalid argument` on coupled DSpark (`dflash_couple_propose`). Rebuild with `spechub` in `kernels` (the sample compose), or disable coupling (`num-speculative-tokens: 0`). **Community / Needs verify.**

PR `#28` author-host (4× V620, P2P off, 150 W, ROCm 10.2, ~252 GiB DDR4): full 6-category decode ~**31.3** tok/s, c=4 aggregate ~**60** tok/s, 2K–16K cold prefill ~**860–867** tok/s at 768K. **Fork-source / Needs verify.**

PR `#34` author-host (4× V620, P2P off, **180 W**, ROCm 10.2, ~251 GiB DDR4, mixed x16/x8): 16K prefill **796.5 → 1,334.0** tok/s (**+67.5%**), 4-stream concurrent decode **50.56 → 70.32** tok/s (**+39.1%**). **Fork-source / Needs verify.** Discord TP4/TP8 tok/s from 15–17 Dec stay **Community / Needs verify** — [verification](./reference/verification.md#radiancemd). **ROCm 10.2** is a lab bucket here, not the vLLM pin.

`#radiance` (16 Dec): one TP4 1214 host used about **180 GiB** DRAM (64 GiB is not enough). Same window: cold load to listening ~**22 s** vs community vLLM QFN **5–6 min**. **Community / Needs verify.** Not a quality claim.

Merged [`#29`](https://github.com/opengfx1030/radiance/pull/29) (16 Dec): W5NL whole-expert down-projection kernels. The PR title says **AI-generated, not human-verified**. No config change. **Needs verify.** Open draft [`#35`](https://github.com/opengfx1030/radiance/pull/35) (17 Dec, Qwen4 16/20-expert routing) is also labeled **AI-generated, not human-verified** — do not treat it as guidance.

`#radiance` (17 Dec) named public [`bakon3/DeepSeek-V4.1-Flash-1214-Uncensored-Radiance`](https://huggingface.co/bakon3/DeepSeek-V4.1-Flash-1214-Uncensored-Radiance) (~265 GiB). The Hugging Face card is **R9700 (gfx1201)**, not V620. Do not copy that card’s tok/s here. **Community / Needs verify** on gfx1030. The gfx1030 sample pack remains Pearcenator IQR-V4 above.

Merged [`#81`](https://github.com/opengfx1030/radiance/pull/81) (25 Dec, `19566f61`): after the v2.13.0 sync, 1214 IQR trunk + MXFP4 DSpark failed at declare (`rad_arch_declare returned invalid argument`). The PR keeps profile-driven expert dealing, the gfx1030 group-128 MXFP4 DSpark path (no MXFP8 activation kernel on `libgfx1030`), and avoids declaring DSpark expert buffers twice. **Fork-source.** Pull a tree that includes `#81` before serving 1214 on HEAD.

`#81` did **not** fix chained-launch prefill hangs. With the model loaded, prompts of **8K tokens or more** can stall all four cards (`the device has advanced nothing for 60 s`, gather stuck in `r2d_r4dchain_ar_gather_wide<4>`). Workaround: **`RADIANCE_AQL_CHAIN=0`**. The PR body: 8K / 32K / 131K prompts then complete; 131K prefill ~**930** tok/s on that 4× V620 host. `#radiance` (25 Dec) reported the same hang. **Fork-source / Needs verify.** Not a recipe for other models.

Merged [`#53`](https://github.com/opengfx1030/radiance/pull/53) (25 Dec): gfx1030 DeepSeek-1214 compressor GEMM now serves **BF16** weights (the kernel had been f32-only). Merged [`#61`](https://github.com/opengfx1030/radiance/pull/61) (25 Dec): exact complete-run IQR MoE prefill. Discord 32K/128K/200K tok/s attached to `#61` stay **Needs verify**. Same window: [`#64`](https://github.com/opengfx1030/radiance/pull/64) / [`#65`](https://github.com/opengfx1030/radiance/pull/65) shard long-context index work; [`#66`](https://github.com/opengfx1030/radiance/pull/66) reuses exact selected latents in short DSpark verify; [`#78`](https://github.com/opengfx1030/radiance/pull/78) is **opt-in** exact prompt-tail prefill (skip YOCO upper layers far from the prompt end). [`#83`](https://github.com/opengfx1030/radiance/pull/83) (27 Dec) guards `ds41vision::Cache` when `--vision-cache-mib > 0`. **Fork-source.** Not wiki-tested.

`#radiance` (22 Dec): public [`BlivionIaG/DeepSeek-V4.1-Flash-1214-HI2-2.8bpw`](https://huggingface.co/BlivionIaG/DeepSeek-V4.1-Flash-1214-HI2-2.8bpw) is a **hix2** pack, not a Radiance `.rad`. vLLM DeepSeek on gfx1030 stays [community / Needs verify](./vllm/flash-next-serve.md#deepseek-v4-flash) (`RECIPE=dsv4-flash` plus the public [`7mxy/vllm-rdna`](https://github.com/7mxy/vllm-rdna) fork of org extras — not day-to-day Hub).

## Prefill / decode split {#disagg}

[`docs/DISAGG.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DISAGG.md): separate prefill and decode engines in one process on **disjoint** cards (`prefill-model`, `handoff-pool-mib`, optional `handoff-p2p-mib` for GPU-to-GPU KV). Off unless configured. Weights load on both ends. `#radiance` (11 Dec) pointed at that doc for 4+4-style splits; it is **not** a wiki recipe and is **not** pipeline parallelism (still none — table above).

## Image, video, audio {#image-video-audio}

Merged [`#9`](https://github.com/opengfx1030/radiance/pull/9) (11 Dec) adds gfx1030 image/video attention kernels. Fork-source on **2× V620**, Qwen-Image **2.1 Turbo IQ8R**, `tp: 2`, 1024×1024 / 8 steps: text-to-image **11.122 s**, image edit **17.763 s**. `#radiance` (11 Dec): not a ComfyUI replacement — the point is LLM and image on one Radiance port. **Fork-source / Needs verify.** Not a vLLM recipe. GUIDE routes: `POST /v1/images/generations`, `POST /v1/images/edits`, `POST /v1/videos`.

Merged [`#32`](https://github.com/opengfx1030/radiance/pull/32) (16 Dec, `13d5664c`): DiT attention (`r2d_attn_gen.hip`) and NHWC conv2d (`r2d_conv2d_nhwc.hip`) on gfx1030 (full-rate non-DPP `v_dot4` / `v_dot2` instead of DPP16 WMMA). Author-host **2× V620** TP2, `qwen-image-2.1-turbo-iq8r.rad`, 8 steps, `tp-wire: wht6`: 1024×1024 T2I **15.05 → 9.45 s**, edit **21.66 → 13.44 s**, 2048×2048 T2I **97.87 → 50.44 s**. **Fork-source / Needs verify.** `#radiance` (16 Dec) was looking at INT8 / HI4 for image models — not a recipe.

Merged [`#10`](https://github.com/opengfx1030/radiance/pull/10) (11 Dec) adds Ming-3.0-TTS kernels. Fork-source pack [`gostar77/ming-3.0-tts-0.5b-bf16-radiance`](https://huggingface.co/gostar77/ming-3.0-tts-0.5b-bf16-radiance) (~**2.84 GiB** VRAM). PR: ~**2.1×** realtime (`RTF ~0.47`) on **1× V620**. **Fork-source / Needs verify.** Different stack from [YuE2](./meta/resources.md). GUIDE: `POST /v1/audio/speech`.

Merged [`#41`](https://github.com/opengfx1030/radiance/pull/41) (18 Dec) adds opt-in `--vision-cache-mib` (cross-request BF16 embedding cache). Follow-ups [`#42`](https://github.com/opengfx1030/radiance/pull/42) / [`#50`](https://github.com/opengfx1030/radiance/pull/50) skip host image decode on cache hits; [`#47`](https://github.com/opengfx1030/radiance/pull/47) enables the cache for multimodal embed/rerank; [`#62`](https://github.com/opengfx1030/radiance/pull/62) (23 Dec) coalesces simultaneous cold duplicate encodes. **Fork-source.** Not a ComfyUI recipe.

## KV: i8, i4r, i6r {#kv-i4r}

Merged [`#1`](https://github.com/opengfx1030/radiance/pull/1) (10 Dec) adds rotated **`i4r`** and **`i6r`** KV in `libgfx1030`, checked on **4× V620**. The PR’s bytes/tok column is **per rank at TP=4** (Qwen3.8 Flash-Next IQR-V4, no MTP, 12 QSA layers). **Fork-source**, not wiki-tested:

| KV | Bytes/tok per rank (TP=4) |
|---|---|
| `bf16` | 12.75 KiB |
| `i8` | 6.80 KiB |
| `i6r` | 5.30 KiB |
| `i4r` | 3.80 KiB |

Set `kv-cache-dtype` in YAML. `RADIANCE_KV_I4R_ROTATE` is in the PR. KLD and streaming tables stay in the PR body.

## Community 1× V620 {#community-1x}

Not recipes. **Community / Needs verify.** Earlier 1× / TP=4 tok/s (`#radiance`, 9–12 Dec) stay in [verification](./reference/verification.md#radiancemd).

### Gemma 4 ~26B {#gemma4-26b}

`#radiance` / `#general` (12 Dec): Gemma 4 ~26B **loads and decodes** on Radiance **1× V620**. gfx1030 **vLLM** still has no working recipe — [Gemma 4 note](./vllm/recipes.md#gemma-4-note). Community decode tok/s at speculative max-depth (not wiki-tested):

| Max depth | Code | Prose | List | Prose acceptance |
|---|---:|---:|---:|---:|
| 4 | 166.9 | 155.3 | 200.7 | 0.60 |
| 5 | 180.5 | 159.7 | 211.8 | 0.585 |
| 6 | 186.1 | 156.5 | 211.2 | 0.54 |

`#radiance` (22 Dec): public [`quark75/gemma-4-26B-A4B-it-iqr-v4`](https://huggingface.co/quark75/gemma-4-26B-A4B-it-iqr-v4) (IQR-V4, MTP 2/4/8-bit variants). **Community / Needs verify.** Not a vLLM recipe.

### Qwen4-35B-A3B IQ4R-V4 {#qwen4-iq4r-v4}

Public pack [`davetha/Qwen4-35B-A3B-Radiance-IQ4R-V4`](https://huggingface.co/davetha/Qwen4-35B-A3B-Radiance-IQ4R-V4). The Hugging Face card is **R9700**, not V620. `#benchmarks` (13 Dec): one **1× V620** / Ryzen 7 5800X / 48 GB DDR4-3200 host ran it on Radiance gfx1030 [`1258aa28`](https://github.com/opengfx1030/radiance/commit/1258aa28541221674c38f276d649d1e3cd03ab29) (merged `#12`), **ROCm 10.2**, `kv-cache-dtype: i8`, `max-model-len: 163840`, MTP **2**, chained launches, and GUIDE `chat-template-kwargs: {enable_thinking: false}`. The bench harness also used `--input-size-tolerance-percent 12` (not a Radiance YAML key). **ROCm 10.2** is a lab bucket here, not the vLLM pin. Pack YAML uses a host path — copy keys, not that path:

```yaml
models:
  m:
    model: /path/to/qwen4-35b-a3b-iq4r-v4.rad
    tp: 1
    kv-cache-dtype: i8
    max-model-len: 163840
    num-speculative-tokens: 2
    chat-template-kwargs: {enable_thinking: false}
```

Community PP / TG (prompt tokens, prefill tok/s, decode tok/s, TTFT s):

| Tier | Suite | Prompt | PP t/s | TG t/s | TTFT s |
|---|---|---:|---:|---:|---:|
| 8K | regular | 8,454 | 3,295 | 108.2 | 2.6 |
| 16K | regular | 16,782 | 3,215 | 108.6 | 5.2 |
| 16K | coding | 18,094 | 3,151 | 125.8 | 5.7 |
| 32K | regular | 33,487 | 3,141 | 109.7 | 10.7 |
| 32K | coding | 36,166 | 3,090 | 128.7 | 11.7 |
| 64K | regular | 66,945 | 3,084 | 101.4 | 21.7 |
| 64K | coding | 72,002 | 3,035 | 122.0 | 23.7 |
| 128K | regular | 133,848 | 3,012 | 101.8 | 44.4 |
| 128K | coding | 143,886 | 2,974 | 130.8 | 48.4 |

`#radiance` (16 Dec): another public pack in use is [`StillDeadcode/qwen4-35b-a3b-iq8r-rtn`](https://huggingface.co/StillDeadcode/qwen4-35b-a3b-iq8r-rtn). No V620 recipe here. IQ6R vs IQ8R quality talk in that thread is **speculation**.

Not a vLLM recipe — [Qwen4 on vLLM](./vllm/qwen4.md).

## NemoChonk / Mistral 5 {#nemochonk}

Merged [`#48`](https://github.com/opengfx1030/radiance/pull/48) (23 Dec): Mistral 5 / NemoChonk (Nano-95B, Flash-422B), native MTP, Tekken, Pixtral vision, MXFP4 on gfx1030. **Fork-source**, not wiki-tested. Public pack [`Crispyginger/NemoChonk-Nano-95B-A7B-Preview-RAD`](https://huggingface.co/Crispyginger/NemoChonk-Nano-95B-A7B-Preview-RAD). `#radiance` (18–20 Dec) also named [`Pearcenator/NemoChonk-Nano-95B-IQ8R-Head-TP4-RAD`](https://huggingface.co/Pearcenator/NemoChonk-Nano-95B-IQ8R-Head-TP4-RAD). Discord tok/s stay **Community / Needs verify**. Not a vLLM recipe. [`#79`](https://github.com/opengfx1030/radiance/pull/79) (25 Dec) kept `arch/nemochonk` so those `.rad` files still load after the v2.13.0 `mistrallarge5` plugin landed.

Merged [`#151`](https://github.com/opengfx1030/radiance/pull/151) (1 Jan 2027, `8a3a21de`): rotated **`i6r`** / **`i4r`** SDSA KV for `arch/mistrallarge5` on `libgfx1030` (`kv-cache-dtype: i6r` or `i4r`). PR: Nano and Flash, TP1–TP8, resident and streamed. **Fork-source.** PR tok/s and KLD stay in the GitHub table — not wiki-tested. `#radiance` (1 Jan): `tp-wire: exact` is lossless; `wht6` is not — [tp-wire](#tp-wire). Open [`#149`](https://github.com/opengfx1030/radiance/pull/149) is M5N TP4 kernel / SP-overlap work; it is **not** merged into the tip.

`#radiance` (2 Jan): one host serving **Qwen4-35B-A3B** on Radiance hit **token loops around 300k** context; the same workload on vLLM reached **~400k** then compacted with no loops after a long run. **Community / Needs verify** — not a Qwen4 pin. `#general` (1 Jan): first 4× Radiance serve is **Qwen3.8 Flash-Next** or **Mistral-5-Nano**; **Qwen4** is the TP2 suggestion — [Choose a stack](./choose-a-stack.md#by-card-count).

## Muse Glimmer 1.5 {#muse-glimmer}

Merged [`#55`](https://github.com/opengfx1030/radiance/pull/55) (20 Dec): `libgfx1030` Muse Glimmer 1.5 TP4 prefill. Merged [`#60`](https://github.com/opengfx1030/radiance/pull/60) (21 Dec): stop Muse channel headers leaking into chat content. **Fork-source**, not wiki-tested.

Public packs named in `#radiance` (20–23 Dec): [`freqmodn/Muse-Glimmer-1.5-30B-iq4r-v4-df2`](https://huggingface.co/freqmodn/Muse-Glimmer-1.5-30B-iq4r-v4-df2), [`Danielkgr/Muse-Glimmer-1.5-30B-Uncensored-IQ4R-Radiance`](https://huggingface.co/Danielkgr/Muse-Glimmer-1.5-30B-Uncensored-IQ4R-Radiance). Official Meta INT4 QAT is [`meta-models/Muse-Glimmer-1.5-30B-INT4`](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4) — native ingest is a `rad-convert` recipe (`import codes=u4`), not a new kernel, but **Needs verify** on gfx1030. Discord IQ4R vs IQ8R quality talk is **Opinion**. Not a vLLM recipe.

## Hy4.1-flash {#hy41-flash}

Not a wiki-tested recipe. Different model from vLLM [Hy4-flash](./vllm/hy4-flash.md).

Merged [`#76`](https://github.com/opengfx1030/radiance/pull/76) (25 Dec, `1d58ba64`): `libgfx1030` Hy4.1-flash kernels plus DFly2.1 (`fuse012`, private `dfly` lm_head, depth 7). Official weights [`tencent/Hy4.1-flash`](https://huggingface.co/tencent/Hy4.1-flash) and INT4 [`tencent/Hy4.1-flash-INT4`](https://huggingface.co/tencent/Hy4.1-flash-INT4). `#radiance` (25 Dec) named packs [`Crispyginger/Hy4.1-flash-INT4-RAD`](https://huggingface.co/Crispyginger/Hy4.1-flash-INT4-RAD) and [`Crispyginger/Hy4.1-flash-IQ8R-RAD`](https://huggingface.co/Crispyginger/Hy4.1-flash-IQ8R-RAD). **Fork-source.**

PR `#76` author-host **4× V620**, 180 W, `p2p: "off"`, ROCm 10.2, INT4 + native DFly2.1, Engram on NVMe, `placement: all_vram`, ~30.5–31.4 GiB/card:

| Metric | After kernel opts (no DFly) | DFly2.1 (`depth=7`) |
|---|---:|---:|
| c=1 decode (code) | 45.2 tok/s | **74.0** greedy / **70.4** `T=0.6` |
| c=1 decode (prose, `T=0.6`) | 45.2 tok/s | **62.1** tok/s |
| c=1 decode (math) | 45.2 tok/s | **98.4** tok/s |
| c=4 aggregate decode | 136.5 tok/s | **149.7** tok/s |
| 4K cold prefill | 2,086 tok/s | **2,008** tok/s |

Not wiki-tested. `#radiance` (25 Dec) community INT4 reports of ~2k prefill / ~100 tok/s decode on 4 cards stay **Needs verify**. Copy keys, not a host path.

Merged [`#87`](https://github.com/opengfx1030/radiance/pull/87) (27 Dec): further Hy4.1-flash MLA, indexer, junction quant, and decode chaining on `libgfx1030`. **Fork-source.** Not a second recipe.

## Flash-Next `#73` {#qfn-73}

Not a wiki-tested recipe. Merged [`#73`](https://github.com/opengfx1030/radiance/pull/73) (25 Dec, `6b7e23ab`): Qwen3.8-Flash-Next TP4 prefill/decode on **4× V620**. Author-host 200 W, P2P on, HIP 7.15. **Fork-source.** Keep `checkpoint-interval = max-num-batched-tokens / 2` so `prefill-span: 2` overlap stays on. At `max-model-len: 262144`, `16384 / 8192` is the QSA score-plane ceiling (2048 MiB); `18432 / 9216` refuses at startup.

PR `#73` author-host cold ~64K prefill (`qwen38-flash-next`, vision on):

| `batch / ckpt` | Mean tok/s | Peak tok/s |
|---|---:|---:|
| `4096 / 2048` | **7,509.5** | 7,573.6 |
| `8192 / 4096` | **8,128.0** | 8,206.0 |
| `16384 / 8192` | **8,347.1** | 8,417.8 |

Decode (post-merge `d=10`, `4096/2048`): greedy mean **261.1** tok/s; sampled mean **269.7**. Copy keys, not a home path:

```yaml
defaults:
  tp: 4
  p2p: on
  tp-wire: exact
  placement: all_vram
  ngram-placement: disk
  kv-cache-dtype: i8
  max-model-len: 262144
  max-num-batched-tokens: 4096
  checkpoint-interval: 2048
  prefill-span: 2
  num-speculative-tokens: 11
  draft-depth: adaptive
  draft-depth-stop: 0.80
  draft-depth-load: on
  draft-depth-load-from: 2
```

`#radiance` (25 Dec): one 4× V620 host at **180 W** with the PR config reported ~**6.6k** prefill and ~**163–287** decode at 64K/128K. Same window: putting the ngram table in RAM added ~**200–300** tok/s prefill, decode unchanged. **Community / Needs verify.** [`#79`](https://github.com/opengfx1030/radiance/pull/79) says these `#73` opts survived the v2.13.0 merge. [`#93`](https://github.com/opengfx1030/radiance/pull/93) (27 Dec) is a later 8K+ / 180 W decode series — [HEAD](#head-25-27-dec) before treating it as a pin. Not a vLLM recipe — [Flash-Next serve](./vllm/flash-next-serve.md).

## HEAD after 25 Dec {#head-25-27-dec}

Tip as of **2 Jan 2027**: [`696e6c85`](https://github.com/opengfx1030/radiance/commit/696e6c85a4fc011a5bcfa985041fa83c6c4f81f8) (merge [`#142`](https://github.com/opengfx1030/radiance/pull/142); includes [`#151`](https://github.com/opengfx1030/radiance/pull/151)). Earlier tips [`581a9c1c`](https://github.com/opengfx1030/radiance/commit/581a9c1c0f8c48ea599f845569581f79a0c7dbf4) (`#146`), [`f8255c35`](https://github.com/opengfx1030/radiance/commit/f8255c35f421ccabff3495c5b07a484db2c124e3) (`#136`), [`8a2249d1`](https://github.com/opengfx1030/radiance/commit/8a2249d1a401a6bc64e847128a8f99cbce9b789b), [`eff4f5a8`](https://github.com/opengfx1030/radiance/commit/eff4f5a8254144088b8dc09e7aa5e664c522762d), and [`33b7c029`](https://github.com/opengfx1030/radiance/commit/33b7c0295ed2c83a4fbb88aeca1c715e6abee879) are historical. Silicon locks: [PR #95](https://github.com/BlivionIaG/rdna-hip-wiki/pull/95), [PR #96](https://github.com/BlivionIaG/rdna-hip-wiki/pull/96), [PR #97](https://github.com/BlivionIaG/rdna-hip-wiki/pull/97), [PR #98](https://github.com/BlivionIaG/rdna-hip-wiki/pull/98). **Fork-source**, not wiki-tested. The table below is the 25–27 Dec window, not a full `#118`–`#151` chronicle.

| Merge | What landed |
|---|---|
| [`#53`](https://github.com/opengfx1030/radiance/pull/53) / [`#61`](https://github.com/opengfx1030/radiance/pull/61) (25 Dec) | DeepSeek-1214 BF16 compressor GEMM; exact IQR MoE prefill. [DeepSeek](#deepseek). |
| [`#70`](https://github.com/opengfx1030/radiance/pull/70) (27 Dec) | QSA union attention for **GQA 8** (Qwen4-35B-A3B prefill). PR claims **+31%**. **Needs verify.** |
| [`#71`](https://github.com/opengfx1030/radiance/pull/71) / [`#72`](https://github.com/opengfx1030/radiance/pull/72) | Inkling-2-Mini: f16 Q/K in prefill (int8 cache **+8% to +25%**); f16 scores in packed verify (**29–37%** less kernel time). **Fork-source.** |
| [`#74`](https://github.com/opengfx1030/radiance/pull/74) / [`#75`](https://github.com/opengfx1030/radiance/pull/75) / [`#88`](https://github.com/opengfx1030/radiance/pull/88) / [`#89`](https://github.com/opengfx1030/radiance/pull/89) / [`#92`](https://github.com/opengfx1030/radiance/pull/92) | **TP3** on `gfx1030`: rank-uniform `qsa_use` (attention-zero collective deadlock), serialized AQL code-object loads, three-rank AR + pipelined two-shot, fused HC write. `#radiance` (26–27 Dec). Community 3-card serving **Needs verify.** |
| [`#87`](https://github.com/opengfx1030/radiance/pull/87) (27 Dec) | Hy4.1-flash MLA / indexer / junction / decode chaining after `#76`. |
| [`#93`](https://github.com/opengfx1030/radiance/pull/93) (27 Dec 02:04 UTC) | 8K+ prefill and 180 W single-stream decode. Author-host 4× V620 tables stay in the PR. **Do not pin this as a serve default.** |

[`#95`](https://github.com/opengfx1030/radiance/issues/95) (opened 27 Dec, **closed** 27 Dec 16:37 UTC): Qwen4-35B-A3B (`qwen4exp`) repeated ~4K prompt failed after `659a9eb5b` (inside `#93`). The issue body named a HcWCache dispatch-count mismatch. Tip `696e6c85` is later than that close. Wiki has not re-run the repro.

Open [`#49`](https://github.com/opengfx1030/radiance/pull/49) (weightless GLP), [`#59`](https://github.com/opengfx1030/radiance/pull/59) (CAST steering), and [`#149`](https://github.com/opengfx1030/radiance/pull/149) (M5N TP4 kernels) are **not merged**. `#radiance` / `#general` (26–27 Dec, 1–2 Jan) discussed them. Not recipes.

## Related

- [Choose a stack](./choose-a-stack.md)
- [hix2](./hix2.md)
- [Useful resources](./meta/resources.md)
- [Qwen4 on vLLM](./vllm/qwen4.md) — different engine
- [DeepSeek-V4 Flash on vLLM](./vllm/flash-next-serve.md#deepseek-v4-flash) — community / Needs verify
