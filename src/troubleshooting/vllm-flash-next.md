# Flash-Next troubleshooting

**What this page answers:** Flash-Next / `rdna_extras` failures — stalls, PP3, INT4 KV, graphs, PLE,
and 8-card bring-up — and which pull or flag the report used.

Symptoms that show up on the Qwen3.8 Flash-Next / `rdna_extras` path. Startup failures that also hit
Hub `-extras` (CUDA graphs, AMDSMI, RCCL version pin, first-boot compile) stay on
[vLLM troubleshooting](./vllm.md).

Serve lines: [Flash-Next](../vllm/flash-next.md).

## Do not enable dynamic MTP schedules {#flash-next-dynamic-mtp}

Merged [`#127`](https://github.com/opengfx1030/vllm-rdna/pull/127) (18 Oct) gates `#119` dynamic
MTP graph shapes behind `num_speculative_tokens_per_batch_size`. Fixed MTP-2
(`RECIPE=flashnext-mtp2`) is unchanged.

`#vllm-rdna` (22 Oct): a community isolation matrix blamed that **opt-in schedule** for
token-repeat loops (other flags, including `--monokernel`, passed alone). Leave the schedule
**unset** until open [`#125`](https://github.com/opengfx1030/vllm-rdna/pull/125) lands. Do not
copy agent-generated `draft_sample_method` / per-batch-K dumps onto a daily serve.

`#vllm-rdna` (25–26 Oct): the **same** token-repeat symptom **continued** after the schedule
was off, and still looped with **MTP off**. Isolation then pointed at **CPU / disk KV
restore**, not MTP. One host: **4 h+** without a loop after **KV cache offloading disabled**
(`--kv-offloading-size` unset; no RAM/disk KV tier). **Needs verify** — see
[KV offload](./vllm.md#upstream-kv-offload-tanks-decode).

## Flash-Next long-prompt stalls {#flash-next-long-prompt-stalls}

Symptom (Flash-Next fork / recipe containers, `#vllm-rdna` Sep 2026): short prompts decode fine, but
**large prompts** (tens of k tokens — agentic coding, session resume) take many minutes, timeout, or
appear wedged. Temps and power caps look healthy. Sep 15 community add-on: **intermittent** TTFT
from a few seconds to **minutes** (one host: up to ~300 s on a tiny prompt), with one or more GPUs
at **100% util but ~40 W** — not a PCIe drop; looks like an RCCL / runner stall.

**Community fix that unblocked 4× V620 hosts:**

```bash
export VLLM_USE_V2_MODEL_RUNNER=0
```

One host then saw stable **~68 tok/s** with dense INT8 + custom all-reduce; another (leapdragon
container, TP4) reported the stall **gone** after the same switch. `#vllm-rdna` Sep 15: **MoE on
the 0.28 Flash-Next line wants V1** until upstream **0.29** (V2 becomes the default). The Flash-Next
docs already call `V2=0` out. Official-extras authors note separate Dense-on-V2 fixes on the org
rebase — A/B both values on your image.

Also rule out thermal / power first ([Power tuning](../tuning/power.md)), and measure expected
prefill time (~1k tok/s class ⇒ ~40 s for 40k tokens, not minutes). Prefill campaign numbers:
[vLLM overview](../vllm/flash-next.md#qwen38-flash-next-on-vllm).

## Flash-Next 128k prefill cliff {#flash-next-128k-prefill-cliff}

Symptom (`#vllm-rdna` Sep 2026, Intel AutoRound / draft
[`opengfx1030/vllm-rdna#5`](https://github.com/opengfx1030/vllm-rdna/pull/5)): prefill holds
**~950 tok/s** through 64k, then falls to **~375 tok/s** at **128k** while decode stays flat
(~48–55 tok/s). Looks like a scheduler / chunking misconfig more than a kernel cliff.

**Community fix on that host:** raise the batch cap:

```bash
--max-num-batched-tokens 4096
```

The suspected combination was `enable_chunked_prefill=True` with **2048** scheduled / batched
tokens. After 4096, 128k prose/code PP returned to the **~950 tok/s** class (same 4× V620, FP16
KV, CPU PLE offload). See [overview](../vllm/flash-next.md#intel-autoround-flash-next).

If output is **wrong** rather than just slow, stay on **2048** and switch graphs to **PIECEWISE**
first — [FULL-graph corruption](#flash-next-full-graph-corruption).

If 128k is still slow after 4096, A/B [V2 runner](#flash-next-long-prompt-stalls). Default PLE is
the embedded **BF16** n-gram table. Historical INT4 **sidecar** paths were the incoherent ones;
merged [`#49`](https://github.com/opengfx1030/vllm-rdna/pull/49) INT4 on the upstream path is
opt-in via `VLLM_PLE_QUANT_DIR` (`rdna_extras` HEAD, not Hub).

## Flash-Next PP3 output corruption on `rdna_extras` {#flash-next-pp3-output-corruption}

`#vllm-rdna` (Sep 15): **Qwen Next / Flash-Next** on **3× V620**, `PP=3` / `TP=1`, TheRock **10.0**,
`--enforce-eager`. A **leapdragon** tree (with the same local PP patches) decoded correctly. The same
prompt on **`rdna_extras` HEAD** (community pin `f663686`) **corrupted after ~3 chunks** — first
request of a fresh server, ~4k-token prompt, only a fraction of tokens correct.

Disabling `VLLM_USE_V2_MODEL_RUNNER`, `VLLM_USE_RDNA2_FA`, `VLLM_GDN_HIP_PREFILL`, prefix cache, and
forcing single-chunk prefill (`--max-num-batched-tokens 8192`) **did not** fix it. Suspected area:
HIP GDN decode / prefix-cache interaction — **not confirmed**.

`#vllm-rdna` (Sep 16): a **fresh `rdna_extras` pull still corrupted** on PP3. One host still decoded
on a **leapdragon** tree. Community suspected
`vllm/model_executor/layers/mamba/gdn/qwen_gdn_linear_attn.py` (`_forward_core_decode_non_spec` /
`gdn_decode_rdna2`) — **Needs verify**. `--max-num-seqs 4` (and later **6** with CUDA-graph capture
sizes `[1,2,4,8]`) reduced some TP corruption while debugging; it is **not** a PP3 fix.

**What to do:** on current `rdna_extras` HEAD, use the in-tree recipes `RECIPE=flashnext-pp3` /
`flashnext-pp3-mtp2` (merged [`#96`](https://github.com/opengfx1030/vllm-rdna/pull/96), 13 Oct) —
[PP3 recipes](../vllm/flash-next-serve.md#flash-next-3x-pp3). Hub **`v0.31.0-extras`** (11 Oct bake)
does **not** include them. Older Sep 15–16 pins and the Sep 19 `b33f9b6` KeyError stay below as
historical. A leapdragon image is only a fallback if you cannot clone HEAD. Do not treat an
arbitrary mid-September org pin as a drop-in for PP3.

`#vllm-rdna` (16 Nov): maintainer had **not re-tested PP3 recently**. Dense INT8
**may** have a PP3 issue. One **ROCm 10.1** from-source PP3 host produced
**gibberish**. Prefer GHCR `nightly-rocm7.14.0` after [`#172`](https://github.com/opengfx1030/vllm-rdna/pull/172).
**Needs verify.**

`#vllm-rdna` (27 Dec): one host reported **PP=3 broken** on `12e29405`
([`#267`](https://github.com/opengfx1030/vllm-rdna/pull/267), Flash-Next prefill
kernels). That is a **single-message** report — **Needs verify**. Do not treat an
undocumented `VLLM_RDNA_QSA_DENSE_CAUSAL=0` workaround as in-tree (no match on
`rdna_extras`). 4× TP=4 recipes are the day-to-day path.

## Flash-Next PP3 MTP does not boot after the 0.34 rebase {#flash-next-pp3-mtp-034}

`#vllm-rdna` (26–27 Nov): `RECIPE=flashnext-pp3-mtp2` on `rdna_extras` **v0.34**
(`#217` / `93c59de2`) dies on the **last** PP stage after weights load:

```text
RuntimeError: Qwen4ExpMTP needs the target input embedding, but it is unavailable on this PP stage
```

Cause: upstream vLLM [`#60234`](https://github.com/vllm-project/vllm/pull/60234)
made `embed_tokens` a `PPMissingLayer` on non-first ranks, which broke the
fork’s assumption that the last-stage drafter could share the target embedding.
**Merged** [`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225) (27 Nov)
gives `Qwen4ExpMTP` its own on-GPU embeddings under `PP>1` and stops copying a
~1.2 GiB CPU `lm_head` placeholder onto the last stage.

**What to do:** pull `rdna_extras` **after `#225`**. As of 2026-12-04 that branch tip is
[`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123)
(`#256`). `b473bbad84b8` was an older "tip after `#232`" and is not HEAD. Or wait for GHCR
`nightly` / `:nightly-0.34.0-rocm7.14.0` built past `#225`.
`flashnext-pp3` (MTP=0) was not the reported failure. Do not stay on `#217`
for 3-card MTP. Hub **`v0.31.0-extras`** never had these recipes.

This is a **boot** break, not [PP3 decode corruption](#flash-next-pp3-output-corruption)
and not the [Sep 19 KeyError](#flash-next-pp3-graph-keyerror).

## Flash-Next INT4 KV warmup: `cache records must not overlap` {#flash-next-int4-kv-overlap}

`#vllm-rdna` (27 Nov): `--kv-cache-dtype int4_fp16_block` on Qwen4Exp QSA
(`RECIPE=flashnext-pp3-mtp2`, 3× V620) sizes the cache then dies in
`do_kv_cache_update` / `reshape_and_cache_int4_fp16_rdna2`:

```text
RuntimeError: cache records must not overlap
```

The writer’s stride gate did not accept QSA’s per-slot interleaved (`BLNHC` /
`slot_outer`) layout. **Merged** [`#226`](https://github.com/opengfx1030/vllm-rdna/pull/226)
(27 Nov 09:48 UTC) adds that layout. Author-host 4× `flashnext-mtp0`: KV **2.90×**
(**297,756 → 864,517** tokens), PPL **+0.396%**. `#vllm-rdna` (27 Nov) community 3×
PP3 boot before the merge: ~**399k → 1.25M**, PPL **+0.2%**, decode **~−8%**.

**What to do:** pull HEAD **after `#226`**. For concurrent INT4 KV on HEAD
**after `#238`** (29 Nov), set **`MAXBAT=4096`** (`block_size`
2048; the earlier ≥2560 floor still serializes). Default FP16 does not need that
bump. This dtype remains opt-in
([INT4 KV](../vllm/flash-next-serve.md#flash-next-int4-kv)).

## Flash-Next PP3 graph KeyError on small prefill (`b33f9b6`) {#flash-next-pp3-graph-keyerror}

`#vllm-rdna` (Sep 19): community test of
[`rdna_extras` @ `b33f9b6`](https://github.com/opengfx1030/vllm-rdna/commit/b33f9b66eb2b90d62b8febd78b53aab1f4fd30c2)
with a production config transposed to **PP=3 / TP=1** on **3× V620** (P2P distance **PHB**, V1
runner, `FULL_AND_PIECEWISE` + breakable graphs). Six PP3 patches for that pin are public in
[`alanoo81/flashnext-v620-pp3` `patches/rdna_extras-b33f9b6`](https://github.com/alanoo81/flashnext-v620-pp3/tree/master/patches/rdna_extras-b33f9b6)
(write-up: `docs/opengfx1030-report.md`). This is a **later** pin than the
[Sep 15–16 corruption](#flash-next-pp3-output-corruption) — do not collapse the two bugs.

On that pin:

- CUDA graphs **booted** under PP.
- Deterministic **NaN** with prefix caching + concurrent requests was **gone** on their stab
  (seed 1, 45 iterations including 4-stream bursts, 0 corrupted outputs). That does **not**
  retract older pins.

**Still blocking, PP only:** the engine dies on the first prefill batch small enough to hit a
**captured CUDA-graph size**. A **74-token** prompt failed, and so did the **240-token** tail of a
**4336-token** prompt; **2048** and **4096** passed. Symptom: `KeyError` on the request id inside
`scheduler.py` `update_from_output` (`model_runner_output.req_id_to_index`, path
`step_with_batch_queue`). No worker-side error. Same failure with `cudagraph_mode=PIECEWISE`,
prefix caching off, and TunableOp off. **Eager is fine.**

Workaround — pin capture sizes so prefill stays eager:

```bash
--compilation-config '{"cudagraph_mode":"FULL_AND_PIECEWISE","cudagraph_capture_sizes":[1,2,4,8]}'
```

Community numbers **with** that workaround on the same host: prefill **1077 / 1611 tok/s** at
4K / 16K, decode **27.8 tok/s** versus **26.7** eager (graphs bought ~4% under PP). **Needs verify.**

Also on that run:

- Stage 0 **OOM** when `--kv-cache-memory-bytes` went above about **1.5e9** (`qsa_mqa_paged` on
  the first long prompt at **2.5e9**). Do not copy the 4× recipe's **7 GiB** cap onto this PP3 pin.
- Logged prefix-cache hit rate stayed **0.0%**. Maintainer: the cache fix is in, but **hit-rate
  reporting is unreliable** — judge by repeat-prompt TTFT, not the counter. See
  [prefix cache](#flash-next-prefix-cache-zero).

## Flash-Next FULL-graph decode corruption {#flash-next-full-graph-corruption}

Symptom (`#vllm-rdna` Sep 16–17, `rdna_extras` Flash-Next, **TP**): serve starts, then output
**corrupts** after a few chunks or after turning features back on. Prefix cache + graphs can look
healthy, then fail again. Community isolated **FULL** CUDA graphs (decode) as the bad path;
**`PIECEWISE` held**.

**Community workarounds that unblocked a 4× V620 host:**

```bash
--compilation-config '{"cudagraph_mode":"PIECEWISE","compile_ranges_endpoints":[]}'
--max-num-seqs 6
--max-num-batched-tokens 2048
```

Also used while hunting: `HSA_NO_SCRATCH_RECLAIM=1`, `--max-num-seqs 4` (stricter), and leaving
CUDA-graph capture sizes **unpinned** so vLLM chose `[1,2,4,8]`. A 16k/1k × 8 concurrency
snapshot was called a **stable base** before performance claw-back.

This does **not** replace [PP3 corruption](#flash-next-pp3-output-corruption). Hub `-extras` **27B**
can still use `FULL_AND_PIECEWISE` — see [Configuration](../vllm/configuration.md#cuda-graphs-preferred-over---enforce-eager).
Sanitized serve line: [Flash-Next PIECEWISE recipe](../vllm/flash-next-serve.md#flash-next-4x-piecewise).

The in-tree Flash-Next launcher (`tools/rdna/serve_gfx1030_flashnext.sh`, comment 18 Sep 2026) used
`FULL_AND_PIECEWISE` and stated that mode **executed as PIECEWISE on ROCm**
(`rocm_full_executes_as_piecewise`). It also attributed an earlier “corrupts at c=8” report to
**probe artifacts** (reasoning-parser field / reasoning-budget), not the graphs.

`#vllm-rdna` (Sep 23–25): merged [`vllm-rdna#17`](https://github.com/opengfx1030/vllm-rdna/pull/17)
measured **`FULL_DECODE_ONLY`**. **Merged** [`#20`](https://github.com/opengfx1030/vllm-rdna/pull/20)
(24 Sep) made compiled `FULL_AND_PIECEWISE` **boot**, but the ROCm FULL→piecewise redirect still
dropped decode **~63–70 → ~26–34 t/s**. Keep-FULL commit
[`6c26c78d`](https://github.com/opengfx1030/vllm-rdna/commit/6c26c78d54) (`#vllm-rdna` Sep 24: “fixed
full and piecewise”) sets **`rocm_full_executes_as_piecewise → False`** on `rdna_extras` HEAD —
uniform decode keeps the FULL graph; mixed/prefill keep piecewise. Prefer
`--compilation-config '{"mode":3,"cudagraph_mode":"FULL_AND_PIECEWISE",…}'` on HEAD —
[serve notes](../vllm/flash-next-serve.md#flash-next-4x-full-and-piecewise). Do **not** treat the
old launcher “executes as PIECEWISE” comment as current.

`#vllm-rdna` (Sep 17): `VLLM_USE_BREAKABLE_CUDAGRAPH=1` (in that recipe) **turns torch.compile off**.
Community A/B on a 4× TP Flash-Next tree: **~39 t/s** with breakable/eager vs **~55 t/s** after compile
stayed on (`VLLM_USE_BREAKABLE_CUDAGRAPH=0`) plus a `.contiguous()` on a hyper-connection injection
view. Keep `1` until output is clean; then A/B `0` if you want the compile path back.

## wvSplitK GPU fault after profile {#wvsplitk-gpu-fault}

`#vllm-rdna` (Sep 17), `rdna_extras` pin `50120e13b`, TheRock **7.14.1**, **4× V620** TP4: right after
the profile run, skinny GEMM `wvSplitK_hf_sml_<half,…>` (`skinny_gemms`) raised
`HSA_STATUS_ERROR_EXCEPTION`. **`VLLM_RDNA_DENSE_GEMV=1`** avoided the fault on more than one host.
It does **not** fix [PP3 corruption](#flash-next-pp3-output-corruption).

`#vllm-rdna` (Oct 6): on a **different** (27B fp16, no-fault) host, **leaving wvSplitK enabled**
improved decode concurrency vs stacked LLMM1 — [vLLM troubleshooting](./vllm.md#wvsplitk-concurrency).
Keep `VLLM_RDNA_DENSE_GEMV=1` if you still hit this exception.

The GPU core dumps written on that path are **several GB each** and land in the **process working
directory** — start the server from a scratch dir (the 4× recipe already `cd`s to `/tmp`).

## Flash-Next vision startup / runtime OOM {#flash-next-vision-oom}

Two different OOM modes (`#vllm-rdna` Sep 17–21 + the in-tree launcher):

| When | Cause | What to do |
|---|---|---|
| **Startup** | mm-profiling dummy image (~24.8M px) → vision SDPA math backend builds a **~64 GiB** L×L fp32 score matrix | Set `--mm-processor-kwargs '{"max_pixels":1605632}'`. `--limit-mm-per-prompt '{"image":1}'` alone is **not** enough (count was already 1). |
| **Runtime** | vLLM may **not reserve** vision memory; a **tight KV** plus an image OOMs after a clean start | Leave more free VRAM / lower `--max-model-len`; community **~15–20 s per image**. `#general` (Sep 21): vision + **PP3** is especially tight. |

Leave `--language-model-only --skip-mm-profiling` if you do not need images. See
[4× recipe vision notes](../vllm/flash-next-serve.md#flash-next-4x-piecewise).

### Vision + 8× TP8 crash {#flash-next-vision-tp8}

`#general` (5 Nov): on a dual-**PLX88096** **8× V620** host, turning **vision
on** crashed the whole box during a Flash-Next **TP8** bring-up. The same
layout with **`--language-model-only`** then stayed up (community first decode
~**110** t/s; prefill ~**1100** tok/s was called bottlenecked — **Needs
verify**, not a recipe). A/B vision last on 8-card / cross-switch serves. Also
check [PLE RAM vs disk](#flash-next-8x-ple-disk) and
[IOMMU / PSU-group drop](./general.md#iommu-psu-group-drop).

## 8× Flash-Next: PLE in RAM vs `int4-disk` {#flash-next-8x-ple-disk}

`#vllm-rdna` / `#general` (5 Nov): a **Tyan S8030** **8× V620** host with
**~128 GB** DRAM could not bring up Flash-Next **TP=8** or **TP=4,PP=2** with
`PLE=int4` **pinned in RAM**. Switching to **`PLE=int4-disk`** (CPU sidecar
mmap) was the operational fix. Fork comments still treat INT4-in-RAM as a
**~35 GB** working set — that plus 8 ranks, KV, and the n-gram sidecar is what
ran out, not a 4× day-to-day path.

**What to do:**

1. On **~128 GB** (or smaller) **8-card** hosts, start with `PLE=int4-disk`
   + `PLE_QUANT_DIR=…/ples_int4` — [serve scripts](../vllm/serve-scripts.md).
2. Keep `PLE=int4` (RAM) for 4× hosts with tens of GB free.
3. If the box **reboots** rather than OOMs, still A/B disk PLE — a host OOM
   killer can look like a crash. Then [power / IOMMU](./general.md#iommu-psu-group-drop).

`#vllm-rdna` (4 Nov): `VLLM_RDNA_DENSE_INT8_ONLY=1` (on `flashnext-pp3*` recipes)
caused **token looping** around **~70k** context on one 4× host. Leave it off
for 4× TP4 unless you are on PP3. **Needs verify.**

## 8× Flash-Next: TP8 vs TP=4,PP=2 {#flash-next-8x-tp-vs-pp}

`#vllm-rdna` (6 Nov): on dual-**PLX88096** **8× V620**, community expected
**TP=8** to win **decode** and saw **better prefill** on **TP=4,PP=2**. That
matches the usual “TP inside a switch, PP between switches” split —
[PLX](../tuning/p2p.md#plx--pcie-switches). HEAD now ships
`flashnext-tp8-mtp2` and `flashnext-tp4pp2-mtp2` (`PP_PARTITION=24,24`, KV
**13 GiB**) — replace the host-specific `PCI_BUSES` list; **not** Hub. Both
layouts still crashed some hosts (vision-on, MTP=2 transients, cross-switch
hop). A BMC with **no** PCIe log does not clear the host; check `dmesg` / AER
— [IOMMU drop](./general.md#iommu-psu-group-drop).

`#vllm-rdna` / `#general` (7–8 Nov): two hosts then stayed up on **both**
layouts at **~120 W** and **~1900 MHz** core. Decode barely dropped versus
higher clocks. A **4×** host at **250 W** / **2300 MHz** is a different
power envelope — do not copy 8× caps onto 4×. Still **Needs verify**. Day-to-day
8× is still not the default path — [power](../tuning/power.md#slot-power-and-psu-transients).

`#benchmarks` (22 Nov, recorded 13 Nov UTC, **Community**): the same dual-PLX
class of host posted a live Flash-Next AWQ-W4A16
**TP=4 × PP=2 (26,22)** snapshot — MTP=2, **MAXBAT=2048**, KV **15 GiB**,
dense INT8 **on**, **150 W / 1900 MHz**, ECC off. Partition and KV size
differ from the in-tree `24,24` / 13 GiB file. 2k/8k/16k c=1 TTFT
**0.613 / 1.876 / 3.260 s**; prefill **3188 / 4032 / 4614** tok/s; decode
**138.6 / 129.2 / 130.4** tok/s. Aggregate decode **c=1 117.9 / c=4 185.0 /
c=8 335.3** tok/s. MTP accept length **2.31–2.78**. **Needs verify** on a
second 8× host. Do not copy PCI bus lists. Full table:
[community 8× production](../vllm/recipes.md#community-8x-flashnext).

`#vllm-rdna` (8 Nov): upstream vLLM **`--enable-eplb`** with
`num_redundant_experts: 64` **ate ~200–250k** context on one 8× host
(experts replicated, KV shrinks). `#vllm-rdna` (9 Nov): the same host then
tried **8** and **32** replicas — still **no** decode win that paid for the
lost KV after ~1M tokens (linear placement left one card ~**24%** busier).
That is **not** the fork’s
[`serve_offload.sh`](../vllm/flash-next-serve.md#flash-next-2x-moe-offload)
`SLOTS` / `POLICY` cache. Do not start 8× with large redundant-expert counts
to “fix” uneven MoE. Idle rebalance / JSON restore from that thread is
**local WIP**, not a public PR. `#vllm-rdna` (10 Nov): after recording a long
activation soak, the same host froze expert placement (no live EPLB) to get KV
back; linear layout was still ~**20–25%** imbalanced. After a **local** rebalance (still
not a public PR), that host saw **more even per-card power** (2 Hz sampling —
**Needs verify** whether it calms PSU transients). That freeze / rebalance is
**local WIP**, not a `serve_rdna.sh` flag. **Needs verify.**

Merged [`#175`](https://github.com/opengfx1030/vllm-rdna/pull/175) (16 Nov): a
**lean EPLB** study on production **TP4/EP4** Flash-Next measured decode EPLB /
placement at **0.02–0.19%** ITL — **no-go**. Opt-in counters
`VLLM_RDNA_EPLB_STATS_DIR` (`#176`) stay **off** unless you are collecting
those traces. Still do **not** turn on upstream `--enable-eplb`.

## Flash-Next GGUF plugin PPL / boot fault {#flash-next-gguf-plugin}

HEAD after 16 Nov: `RECIPE=flashnext-gguf-mtp0` —
[GGUF serve](../vllm/flash-next-serve.md#flash-next-gguf).

| Symptom | Cause | Fix |
|---|---|---|
| PPL ~**9.8** vs AWQ ~**4.8**; incoherent MoE | PyPI `vllm-gguf-plugin` MMQ kernel drops expert ids **256+** (Flash-Next has **512**) | Use [`opengfx1030/vllm-gguf-plugin`](https://github.com/opengfx1030/vllm-gguf-plugin) `rdna_extras` (GHCR nightly after `#189`). Do not use the PyPI wheel. |
| 16k TTFT ~**21 s** instead of ~**8 s**, but PPL is fine | Seam slices large batches onto the per-slot kernel when the plugin lacks `MOE_MMQ_MAX_EXPERTS` | Same fork install. Optional `VLLM_QWEN4EXP_GGUF_MMQ_MAX_EXPERTS=512`. |
| GPU fault at first CUDA-graph capture (`moe_vec_q`) | Plugin reads `topk_ids == -1` unchecked | HEAD seam (`#174`) routes those slots to expert 0 with weight 0. Pull after `#169`. |
| Memory fault in `moe_q5_1` at boot | MMQ tile loader reads past packed expert weights | HEAD seam pads **4 KiB** slack when MMQ is allowed (`#174`). |

`#vllm-rdna` (16 Nov) pointed people at GHCR `nightly-rocm7.14.0` for HEAD
features; GGUF in the image needs a digest **after `#189`**.

## Flash-Next hybrid KV log overstates capacity {#flash-next-hybrid-kv-overstated}

`#vllm-rdna` (Sep 17): Flash-Next **hybrid** KV (main KV + GDN conv/SSM + PLE conv **per page**) can
**overstate usable tokens by ~2.5×**. Community measured vs log:

| What the log said | Measured single-request peak | Notes |
|---|---|---|
| ~411k tokens | ~166k (MTP=0) / ~100k (MTP=3) | One tree on 4× V620 |
| ~468k tokens | ~190k (100k prompt ≈ 52%; 150k ≈ 79%) | `rdna_extras` `50120e13b`, no MTP |

A prompt **between the real pool and `--max-model-len`** can **livelock**: KV fills, resets, refills,
and `num_preemptions` stays **0**. Size `--max-model-len` / `--kv-cache-memory-bytes` from a
**measured** peak (one long request, watch `%` usage), not the advertised token count.

## Flash-Next prefix cache never hits (pre-fix HEAD) {#flash-next-prefix-cache-zero}

`#vllm-rdna` (Sep 17): on `rdna_extras` **before**
[`e45dd5cb`](https://github.com/opengfx1030/vllm-rdna/commit/e45dd5cb2de8218defe19878fd75e39528f0acbc),
`--enable-prefix-caching` reported **0%** hits on repeat Flash-Next / Qwen4Exp prompts (community
18k / 4.7k tests). The QSA compression ring returned length 0 at a group boundary, and the hybrid
coordinator took the **min** across groups.

**Fix (fork-source):** pull `rdna_extras` **at or after** that commit. Maintainer validation on 4×
V620 TP4 PIECEWISE: repeat ~18.8k prompt TTFT **12.2 s → 0.3 s**, server hit rate **0% → ~50%**.

A leapdragon tree without MTP still showed **97–99%** hits from the second request; leapdragon + MTP
needed a second computation and
[vLLM #54044](https://github.com/vllm-project/vllm/pull/54044) (reset Mamba align metadata after
profiling) before MTP + graphs + prefix cache stayed correct. `#55506` /
[`741e5bc3`](https://github.com/opengfx1030/vllm-rdna/commit/741e5bc31ae5a14ab8926e2defaa616fdd87408a)
is a **separate** V2 mamba spec-decode block-table port — community: it did **not** fix the 0% /
`!!!` prefix-cache path on V1.

If you still see 0% hits, confirm the commit, then A/B `--no-enable-prefix-caching` only as a
correctness test (you lose the TTFT win).

`#vllm-rdna` (Sep 19): a PP3 run on `b33f9b6` still logged **0.0%** hits for the whole session.
Maintainer: prefix caching **was fixed**, but the **reported** hit rate can stay wrong. A 0%
counter is not proof the cache is dead — A/B repeat-prompt TTFT. Details:
[PP3 graph KeyError](#flash-next-pp3-graph-keyerror).

`#vllm-rdna` (Oct 7): a **DeepSeek harness** (and one **Pi** host) showed **0% cache hits** on every
turn while the server was actually reusing prefix. That is **missing response metadata**, not the
Sep 17 QSA 0% bug. Pass **`--enable-prompt-tokens-details`** (launcher token
`prompt-tokens-details` — [serve scripts](../vllm/serve-scripts.md)). Then A/B repeat-prompt TTFT
before chasing a cache rewrite.

## FP8 KV rejected on QSA / Flash-Next {#fp8-kv-rejected-on-qsa}

`#vllm-rdna` (Sep 22): `--kv-cache-dtype fp8` **fails at startup** on current QSA Flash-Next rather
than falling back. Two independent gates:

1. **QSA backends are unquantized-only.** Community traceback: `QSAStateBackend` /
   the AMD QSA owner declare `supported_kv_cache_dtypes = ["auto", "bfloat16", "float16"]`.
   Backend selection records `kv_cache_dtype not supported` and never picks those layers — so
   there is **no** backend that can serve `--kv-cache-dtype fp8` (or `int8_per_token_head`) on
   this model.
2. **ROCm FP8 KV path is AITER / CDNA.** Separate hosts got an **AITER and CDNA only** refusal
   even off the QSA stack. Maintainer: fp8 KV **used to work** on older dense 27B and may be
   re-enableable; it is **not** unlocked on current extras.

Stay on **fp16 KV**. See [Quantization — KV-cache dtype](../vllm/quantization.md#kv-cache-dtype).

## FA-RDNA2 only partial on Flash-Next / QSA {#flash-next-fa-rdna2-partial}

Symptom (`#vllm-rdna`, 13 Oct 2026): startup or profiler shows **Triton** on Flash-Next
full-attention layers even with `--attention-backend RDNA_ATTN` / `VLLM_USE_RDNA2_FA=1`. Community
also asked whether FA-RDNA2 is “dense only”.

**What is going on:**

1. FA-RDNA2 is **general attention** (not dense-only). Dense / non-QSA models can use the normal
   backend selector.
2. Flash-Next **QSA** full-attention layers set their backend to the Qwen4Exp QSA Triton owner
   (`amd/qsa.py`) and **do not** call the `--attention-backend` selector. Those flags have **no
   effect** on QSA layers. Triton in the path is expected.
3. Maintainer: a **full** FA/HIP switch needs QSA **split-K** attention and **INT4 PLE n-gram**
   lookup in HIP (still open; community pointed at fork backlog work around `#64`). Until then,
   FA coverage on Flash-Next stays **partial**.

**What to do:** do not A/B FA flags expecting Flash-Next QSA speedups. Keep day-to-day Flash-Next
recipes (PLE modes, graphs, TunableOp). Optional FA knobs
(`VLLM_FA_RDNA2_GQA_MODE`, `VLLM_FA_RDNA2_SPLIT_DECODE`) only matter on layers that actually select
FA-RDNA2 — [env vars](../reference/env-vars.md), [fork](../vllm/fork.md#attention-backends).

## AutoRound Flash-Next rejected: `INCConfig` / PLE embedding {#autoround-ple-incconfig}

Symptom (`#vllm-rdna`, 12 Oct 2026): **latest `rdna_extras`** fails to start
[`Intel/Qwen3.8-Flash-Next-W4A16-AutoRound`](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-AutoRound)
even when the PLE table is **unquantized**. Typical raise:

```text
NotImplementedError: Qwen4Exp PLE embedding does not support quantization config INCConfig
```

vLLM loads that AutoRound checkpoint as `INCConfig`. Upstream
[vLLM #59990](https://github.com/vllm-project/vllm/pull/59990) (merged 5 Oct) asks INC whether the
PLE layer is quantized and then uses the unquantized PLE method. `#vllm-rdna`: a cherry-pick of that
fix is **in the fork queue** — not confirmed on Hub `v0.31.0-extras` yet. Community also warned that
the upstream patch **alone** can store the BF16 PLE table as **FP16** with this model config; wait
for the fork cherry-pick rather than applying the PR blindly.

**What to do today:**

1. Prefer the day-to-day Flash-Next path: `wtdcode` AWQ +
   [`primitive-ai/Qwen3.8-Flash-Next-PLE-quant`](https://huggingface.co/primitive-ai/Qwen3.8-Flash-Next-PLE-quant)
   and `PLE=bf16|int4|int4-disk` — [serve lines](../vllm/flash-next-serve.md).
2. If you need the Intel AutoRound pack, stay on a known-good older pin / draft `#5` until the
   cherry-pick lands, or watch `rdna_extras` after that merge.
3. Do **not** treat “AutoRound PLE is quantized” as the cause — the checkpoint marks `.*ple.*` as
   16-bit float.

**Needs verify** on gfx1030 after the cherry-pick.

## Flash-Next: no P2P, or MTP blocks PLE {#flash-next-no-p2p-or-mtp-blocks-ple}

Two `#vllm-rdna` (Sep 18) reports that look like “this image is slow” but are env / feature
mismatches:

| Symptom | What to try |
|---|---|
| Custom all-reduce / PIX recipe **fails to load** or logs **PYNCCL** | Host has **no GPU↔GPU P2P**. Drop `VLLM_FORCE_CUSTOM_ALL_REDUCE` and the PIX/RCCL P2P block — those are **env flags**, not a different tree. Use `VLLM_DISABLE_CUSTOM_ALL_REDUCE=1` — [Configuration](../vllm/configuration.md#custom-all-reduce--p2p-two-community-stacks). `#vllm-rdna` (Oct 11): launcher `P2P=0` (or `VLLM_RDNA_AR=0`) on the v0.31 serve script. |
| Bench ~800 PP / ~50 t/s, then Open WebUI / Hermes ~14 t/s | Client / harness, **or** MTP on while PLE fused decode is required. Community: **MTP off** recovered **~38 t/s** decode and **~95%** prefix reuse on a no-P2P host (plus `--enable-prefix-caching`). Treat tok/s as **Community**. |
| GDN decode on Triton, gfx1030 FP16 | Expected fallback when the HIP GDN path is not selected — confirm `VLLM_RDNA_FORCE_FP16=1` and native GDN in logs before chasing P2P. |
