# Flash-Next (vLLM)

This page answers which Flash-Next card counts and checkpoints the fork recipes cover. Tok/s below stay only when a receipt file is named; bare chat figures were removed where this pass touched them.

The checkpoint `dtype` is **bfloat16**. Shape from [`config.json`](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/config.json):

```mermaid
flowchart TB
  tok["tokens to embed, hidden 2560, times 4 hyper-connection streams"] --> g
  subgraph g["12 groups, 48 layers"]
    direction TB
    a["3 times: GDN linear attention then MoE. 16 QK heads, 48 V heads, dim 128"]
    b["1 time: QSA full attention then MoE. 24 Q heads, 2 KV heads, head_dim 256. Only these 12 layers hold KV"]
    a --> b
  end
  ple["n-gram table, 3-gram, added at layer 2"] -.-> g
  g --> out["lm_head, vocab 248320"]
  g -.-> mtp["MTP: 1 full-attention layer"]
```

fp16 KV is 12 layers × 2 KV heads × 256 × 2 × 2 bytes = 24 KiB/token.

> Benchmarks and serve lines that remain are **community-reported** (`#vllm-rdna`). See
> [Verification status](../reference/verification.md#vllm-recipesmd). Day-to-day **27B** serving stays on
> [Recipes](./recipes.md) (Hub `-extras` or the recipe container). This page is only the Flash-Next track.

## On this page

| Section | What it answers |
|---|---|
| [Status by card count](#qwen38-flash-next-on-vllm) | 2× / 3× / 4× / 8×, QSA, KV tightness |
| [Intel AutoRound](#intel-autoround-flash-next) | W4A16 draft checkpoint and gotchas |
| [Swift 1.5 Flash-Next](#swift-15-flash-next) | Shorter-reasoning AWQ / AutoRound packs |
| [Serve lines](./flash-next-serve.md) | FULL_AND_PIECEWISE, `#17`, PP3, [MonoKernel](./flash-next-serve.md#flash-next-monokernel), [DFlash2](./flash-next-serve.md#flash-next-dflash2), [LeapQuant](./flash-next-serve.md#flash-next-leapquant), [GGUF](./flash-next-serve.md#flash-next-gguf), [INT4 KV](./flash-next-serve.md#flash-next-int4-kv) |
| [Serve scripts](./serve-scripts.md) | `serve_rdna.sh RECIPE=flashnext-mtp2` and siblings |
| [Fork progress](./fork-progress.md) | Hub vs HEAD vs open drafts |

When something fails, use [Flash-Next troubleshooting](../troubleshooting/vllm-flash-next.md) rather than the general vLLM list.

## Qwen3.8 Flash-Next on vLLM

This page answers how Flash-Next is served on V620s and which claims are still only chat reports. {#qwen38-flash-next-on-vllm}

llama.cpp still struggles with Flash-Next on gfx1030 (upstream gaps). On **4× V620**, community
production is the Flash-Next vLLM stack on **`rdna_extras` (v0.31.0)** — not the old
`v0.27.1-extras*` Hub tags. `#announcements` (11 Oct 2026): Hub
**`blivioniag/vllm-rdna:v0.31.0-extras`** served Flash-Next MTP-2 (BF16 + INT4-disk).
`#vllm-rdna` Sep 14–15: that work lives on [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna)
`rdna_extras`;
[`leapdragon/vllm-rdna2-qwen`](https://github.com/leapdragon/vllm-rdna2-qwen/tree/rdna2/qwen38-flash-next)
is the older published container / docs tree (still receives occasional commits; last push 11
Oct 2026). Prefer latest `rdna_extras`
or the 0.31 Hub tag over llama.cpp until the RDNA2 llama.cpp fork catches up.

**2× V620 / RAM offload:** resident Flash-Next experts still do **not** fit two V620s.
Merged [`#146`](https://github.com/opengfx1030/vllm-rdna/pull/146) (28 Oct) is the first
in-tree **vLLM** path: pinned-RAM expert banks + a bounded GPU slot cache, launched with
`tools/rdna/mono/serve_offload.sh` on **HEAD** — [2× serve](flash-next-serve.md#flash-next-2x-moe-offload).
Hub **`v0.31.0-extras` lags**. `#vllm-rdna` (Sep 14): without that HEAD launcher, use
[llama.cpp](../llama-cpp/rdna2-speculative.md#flash-next-2x-iq4) (`--n-cpu-moe`, `-ot …=CPU`).
Community 2-card llama.cpp Flash-Next is still **~25 t/s** decode / **~150–200** PP — far
below the 4-card vLLM class. `#vllm-rdna` (16 Oct): MonoKernel alone does **not** make
resident Flash-Next fit 2 cards.

**3× V620:** vLLM wants **PP=3** (even TP). Current `rdna_extras` HEAD (merged
[`#96`](https://github.com/opengfx1030/vllm-rdna/pull/96), 13 Oct, plus
[`#225`](https://github.com/opengfx1030/vllm-rdna/pull/225), 27 Nov) ships
`RECIPE=flashnext-pp3` / `flashnext-pp3-mtp2` — [PP3 recipes](./flash-next-serve.md#flash-next-3x-pp3).
Hub **`v0.31.0-extras`** (11 Oct bake) **does not** include those recipes. MTP2 on a
**0.34** tree **before `#225`** does not boot —
[troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-pp3-mtp-034).
Older Sep 15–16 pins corrupted PP3 decode on `rdna_extras` —
[troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-pp3-output-corruption).
The Sep 17–18 leapdragon overlay is a **snapshot** —
[overlay](./flash-next-serve.md#flash-next-3x-moe-hip-overlay).

**4× V620 + MonoKernel (`#94`, 16 Oct):** opt-in `--monokernel` on HEAD for Flash-Next decode
ITL — [MonoKernel](./flash-next-serve.md#flash-next-monokernel). Hub **`v0.31.0-extras` lags**.

**4× V620 + HEAD HIP defaults (`#130`, 19 Oct):** Flash-Next recipes on current `rdna_extras`
turn the `#99` HIP set **on** (QSA / GDN / HC). Hub bake still has the older opt-in path —
[HIP defaults](./flash-next-serve.md#flash-next-hip-defaults).

**4× V620 + DFlash2 (`#132`, 21 Oct):** `RECIPE=flashnext-dflash2` is on HEAD. Paired A/B
kept **native MTP-2 faster**; use DFlash2 only if you want that drafter —
[DFlash2](./flash-next-serve.md#flash-next-dflash2).

**4× V620 + LeapQuant (`#168` / `#170`, 14–15 Nov):** `RECIPE=flashnext-leapquant-mtp2` is on HEAD
**after `#172`**. Opt-in **lossy** INT8 GDN state; **not** Hub; 1k c=1 is slower than FP32 MTP-2.
Do **not** set `VLLM_RDNA_GDN_LEAPQUANT` —
[LeapQuant](./flash-next-serve.md#flash-next-leapquant).

**4× V620 + GGUF (`#169` / `#189`, 16 Nov):** `RECIPE=flashnext-gguf-mtp0` on HEAD. Unsloth
**UD-Q4_K_XL** shards, `--load-format qwen4exp_gguf`, MTP=0, text only. Needs the
[`opengfx1030/vllm-gguf-plugin`](https://github.com/opengfx1030/vllm-gguf-plugin) fork (PyPI
plugin drops experts 256+). **Not** Hub. Still **no Q3** GGUF path —
[GGUF](./flash-next-serve.md#flash-next-gguf).

**4× V620 + `rdna_extras` graphs (`#vllm-rdna` Sep 16–25):** on **current HEAD**, prefer
**`FULL_AND_PIECEWISE`** (compile `mode: 3`) — uniform decode uses the **FULL** CUDA graph (same
live path as `#17` **`FULL_DECODE_ONLY`**); mixed/prefill use piecewise. See
[FULL_AND_PIECEWISE serve](./flash-next-serve.md#flash-next-4x-full-and-piecewise) and fork
[`docs/rdna2/V620-FULL-AND-PIECEWISE.md`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/docs/rdna2/V620-FULL-AND-PIECEWISE.md).
[`#20`](https://github.com/opengfx1030/vllm-rdna/pull/20) alone still redirected FULL→piecewise
(~26–34 t/s decode); the keep-FULL fix (`6c26c78d`, `#vllm-rdna` Sep 24) turns that redirect **off**.
`#17` **`FULL_DECODE_ONLY`** remains a valid measured baseline —
[Sep 23 serve notes](./flash-next-serve.md#flash-next-4x-pr17). Older hosts that saw **FULL**
decode **corrupt** stayed on **`PIECEWISE`** —
[FULL-graph corruption](../troubleshooting/vllm-flash-next.md#flash-next-full-graph-corruption) /
[Sep 17 serve line](./flash-next-serve.md#flash-next-4x-piecewise). Community snapshot on that older
recipe: **~3331 tok/s** PP / **~73 tok/s** TG @ 16k/1k, c=8 (**Needs verify**). There is **no Q3**
path on vLLM (HEAD GGUF is **UD-Q4_K_XL**, not Q3).

**6× V620 Flash-Next (`#vllm-rdna` Sep 24):** **minimum 3** cards. Maintainer starting points:
**`PP=3` + `TP=2`** (six GPUs) or **`PP=6`**. Prefer **power-of-2 tensor parallel** over `PP=2` +
`TP=3`. Disaggregated prefill/decode (two model loads) is a separate WIP — open
[`#23`](https://github.com/opengfx1030/vllm-rdna/pull/23). **Needs verify** — no published 6× table.

**8× V620:** not the day-to-day recipe. HEAD ships `flashnext-tp8-mtp2` and
`flashnext-tp4pp2-mtp2` (`PP_PARTITION=24,24`) — replace host-specific
`PCI_BUSES`. Community production on dual-PLX used **TP=4 × PP=2 (26,22)** —
[community 8×](./recipes.md#community-8x-flashnext),
[troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-8x-tp-vs-pp).
**Needs verify** on a second host.

`#vllm-rdna` (Sep 19): **pipeline parallel 4** on Flash-Next was reported to hit **~1950 tok/s**
prefill at 32k while **decode collapsed**. The same host dropped PP4 and continued on **TP=4**
(~**1550** tok/s prefill at long context; decode **~30–35 t/s** with MTP-2). Treat PP4 as a
prefill experiment, not a 4-card default. **Needs verify.**

`#vllm-rdna` (Sep 20): [`opengfx1030/vllm-rdna#15`](https://github.com/opengfx1030/vllm-rdna/pull/15)
**merged** into `rdna_extras`. AMD **QSA prefill scoring is bounded to the live prompt context**
(decode / missing metadata still use the capacity-wide path). The same PR folds V620 startup
prerequisites from superseded PR `#12`. Combined-stack benches on **TP=4 / PP=1 / EP=4 / MTP-2**,
Intel AutoRound INT4 experts. The base checkpoint `dtype` is **bfloat16**; dense and attention stay BF16 in the file and are cast to FP16 at load. The PLE n-gram table is the original BF16 table, in CPU RAM — **Community / Needs verify** on the RAM placement.
(full host stack, not an isolated QSA A/B):

| Suite | Context | Prefill tok/s | Decode tok/s |
|---|---:|---:|---:|
| Regular | 16k | 2,011 | 63.5 |
| Coding | 16k | 2,036 | 68.5 |
| Regular | 32k | 2,024 | 55.2 |
| Regular | 64k | 1,974 | 59.4 |
| Coding | 64k | 1,986 | 70.6 |
| Regular | 128k | 1,859 | 53.9 |
| Coding | 128k | 1,832 | 72.5 |

The PR records a **31–33%** 16k/32k prefill lift versus an immediately collected **~1529–1543 tok/s**
baseline on that same combined stack. Community take: **near-PP4 prefill with TP4 decode**. TP2+PP2
was not tried. Fused QSA multi-step draft decode with **MTP-3** did not help. **INT8 decode shadows
are not in this merge.** Prefer Hub **`v0.31.0-extras`** or latest `rdna_extras` (commits after
the 11 Oct bake pin still want a [host venv](host-venv.md)).

`#vllm-rdna` (Sep 21): **do not treat the ~1.8–2.0k PP table as the public-merge floor.** Two other
4× hosts on `rdna_extras` after `#15` landed **~1.07–1.45k tok/s** prefill. Decode often **did**
reach the PR band (**~50–77 t/s**) once CUDA graphs were on (one host: **~24 t/s** eager vs
**~66–76 t/s** with graphs). One of those hosts had octachannel DDR4-3200, PCIe gen4 x16 on all
four cards, and NVMe ~6.5 GB/s — so the gap is **not** just “slow RAM / gen3”. A second host
(DDR4-2144 ECC, PCIe gen3, SATA SSD, ~96 GB RAM, int4 PLE in RAM) sat around **~1.1–1.2k** PP /
**~45–50 t/s** with MTP-1. The PR author later said the 1350 → 1550 → 2000 prefill steps needed
**two local changes that were not on the git checkout** others pulled, and planned to re-apply
those from current `rdna_extras` through git. `#vllm-rdna` (Sep 22): the author later **recovered
~1950 tok/s PP** on a local tree and said something was **still missing** before those changes
could land on the public branch. Treat **~1.1–1.5k PP** as the **`#15`-only** public-merge class.

`#vllm-rdna` (Sep 23): that missing stack **merged** as
[`opengfx1030/vllm-rdna#17`](https://github.com/opengfx1030/vllm-rdna/pull/17) into `rdna_extras`.
PR-head 16k (same `llm-context-bench` harness): **1,957.8 / 1,982.8 tok/s** PP, decode **~69 / ~69
t/s**. A second 4× host **confirmed** those cells (**1,983.8 / 1,985.3 tok/s** PP) after rebuilding
TunableOp for its rocBLAS — [mismatch](../troubleshooting/vllm.md#tunableop-rocblas-mismatch).
The `#15` author-host **~2k** table is no longer “unpublished”; `#17` shipped in Hub
**`v0.31.0-extras`**. **Community / Needs verify** on your topology.

`#vllm-rdna` (Sep 2026) ballpark on **4× V620** (host-dependent; fork author + community):

| Metric | Earlier recipe | After Sep 4–6 prefill/decode work |
|---|---|---|
| Sustained **prefill** | ~580–700 tok/s | **~1000–1400 tok/s** (fork author RESULTS.md ~1080–1180; `#vllm-rdna` Sep 13 community ~1100–1390 @ 32k–128k after latest Flash-Next pull) |
| **Decode** (single-stream) | ~50–64 tok/s | **~60–100+ tok/s** class depending on MTP acceptance / prompt (fork RESULTS.md; community Sep 13 ~53–78 t/s on long suites, MTP=2) |
| vs llama.cpp Flash-Next | — | Community: container **~40 t/s** vs llama.cpp ROCm **~18–19 t/s** on the same host |

Docs live under
[`docs/rdna2/`](https://github.com/leapdragon/vllm-rdna2-qwen/tree/rdna2/qwen38-flash-next/docs/rdna2)
(`README.md`, `RESULTS.md`, `TROUBLESHOOTING.md`, `ROCR-CPU-FIX.md`). Pull latest before re-benching —
tags and container `latest` move with the prefill campaign.

**Long-prompt stalls / timeouts:** if large agentic prompts (tens of k tokens) hang or take many minutes
while short prompts are fine — or GPUs sit at **100% util / ~40 W** with TTFT swinging from seconds
to minutes — try `VLLM_USE_V2_MODEL_RUNNER=0`. `#vllm-rdna` Sep 15: that switch unblocked a TP4
leapdragon container. Community: **MoE on the 0.28 Flash-Next line wants the V1 runner** until
upstream **0.29** (V2 becomes the default). See
[vLLM troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-long-prompt-stalls).

**KV / concurrency (4× 32 GB):** The model stores weights as **BF16**. fp16 KV for the 12 full-attention layers is 12 × 2 KV heads × 256 × 2 (K and V) × 2 bytes = **24 KiB/token**, so 300k tokens are about **6.9 GiB** ([config](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)). A community **~24 GiB** figure is an engine budget (pages, PLE sidecar, GDN state), not that model KV. The Sep 14 report that **128 GB** host RAM
offload was **not** enough (and that tool-call sessions **re-prefilled**) describes the
**pre-`#24`** / broken native path. Merged
[`opengfx1030/vllm-rdna#24`](https://github.com/opengfx1030/vllm-rdna/pull/24) (27 Sep) is the
RAM-tier fix. Chat tok/s and token counts for that PR had no named receipt, so they are not copied.
Details: [native KV RAM offload](../troubleshooting/vllm.md#upstream-kv-offload-tanks-decode).
Merged [`#36`](https://github.com/opengfx1030/vllm-rdna/pull/36) (5 Oct) adds opt-in
`VLLM_RDNA_DYNAMIC_PREFILL=1`. It is not a default serve recipe
([troubleshooting](../troubleshooting/vllm.md#prefill-blocks-decode)).
Merged [`#227`](https://github.com/opengfx1030/vllm-rdna/pull/227) is a HIP decode path on HEAD. The author-host receipt for `#227` used ROCm 10 / torch 2.13, not the 7.14 pin, so do not treat its numbers as this pin.

`#vllm-rdna` (Sep 17): the **logged** hybrid KV token count can be **~2.5× too high** versus a
measured peak — size `--max-model-len` from a real request, not the banner
([overstated pool](../troubleshooting/vllm-flash-next.md#flash-next-hybrid-kv-overstated)). Prefix cache on
`rdna_extras` needed
[`e45dd5cb`](https://github.com/opengfx1030/vllm-rdna/commit/e45dd5cb2de8218defe19878fd75e39528f0acbc)
before repeat prompts actually hit
([zero hits](../troubleshooting/vllm-flash-next.md#flash-next-prefix-cache-zero)).

**FA-RDNA2 vs QSA:** FA-RDNA2 is the backend `ATTN=fa` selects (`RDNA_ATTN`). Flash-Next **QSA** full-attention does not use that kernel. At kernel pin `32d4cd85`, QSA **decode** is HIP (`VLLM_RDNA_QSA_HIP` default 1, fp16). QSA **prefill split-K** is still Triton. `--attention-backend` does not retarget the QSA owner. Details:
[fork attention backends](./fork.md#attention-backends),
[troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-fa-rdna2-partial).

## Intel AutoRound Flash-Next (draft, `#vllm-rdna` Sep 10–11 2026) {#intel-autoround-flash-next}

A second Flash-Next track is the Intel **W4A16 AutoRound** checkpoint
([`Intel/Qwen3.8-Flash-Next-W4A16-AutoRound`](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-AutoRound);
community also cites the RTN sibling
[`Intel/Qwen3.8-Flash-Next-W4A16-RTN-AutoRound`](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-RTN-AutoRound); Hub API **401**, unverified).
Weights are ~**75 GB**; plan on **4× V620**. Community quality notes: Intel AutoRound beats some
other INT4 Flash-Next packs on published tool-calling scores (example cited: **80.5** vs **76.0**
for a different INT4). Treat those as **publisher / community numbers**, not wiki benches.

Draft integration: [`opengfx1030/vllm-rdna#5`](https://github.com/opengfx1030/vllm-rdna/pull/5)
(open, **not** in Hub `-extras`). PR validation used **FP16 activations**, **CPU PLE / n-gram
offload**, and **`--max-num-batched-tokens 4096`**. Published short-run figures on **4× V620**
(no P2P in the Discord report):

| Metric | Community / PR snapshot |
|---|---|
| Uncached 1024-token prefill | **~962 tok/s** (vs ~535 BF16 on that host) |
| Short decode + MTP | **~41 tok/s**, ~61% MTP accept |
| Prose / code 16–64k | **~950–980 tok/s** PP, **~48–56 tok/s** decode |
| 128k after `4096` batched tokens | PP stays **~950 tok/s** class (was **~375 tok/s** at 2048 scheduled tokens) |
| Community long-suite (Sep 16, 4× V620) | Regular **32–128k**: **~1296–1393 tok/s** PP / **~56–60 tok/s** TG; coding suites **~68–73 tok/s** TG. Pin cited: `Intel/Qwen3.8-Flash-Next-W4A16-AutoRound` @ `4c67bf686b7f7fd386bae6b07ab59e8ff1d5b897`. Further push hit **int8 decode-shadow** quality loss. |
| QSA live-context (`rdna_extras` `#15`, Sep 20) | **Author-host** combined stack **~1830–2040 tok/s** PP / **~54–73 tok/s** TG. `#vllm-rdna` Sep 21: other 4× hosts on `#15` only reproduced **~1.1–1.45k** PP. The unpublished recovery **merged as `#17`** (Sep 23) — see [QSA merge](#qwen38-flash-next-on-vllm). |
| Startup (warm-ish) | ~**4 min** vs earlier **8–10 min** on the same host |
| fp16 KV fit | ~**291k** tokens on 4 cards (one report) |

**Gotchas** (do not treat as a drop-in Hub image):

- Default PLE is still the **embedded BF16** n-gram table (~**95 GiB** tensor data) with
  `--engram-config '{"cpu_offload":true}'`. The historical **group-16 INT4 sidecar** was **not**
  end-to-end validated (`#vllm-rdna` saw **incoherent** generation on that older path). Merged
  [`#49`](https://github.com/opengfx1030/vllm-rdna/pull/49) (11 Oct, `rdna_extras`) plus the
  v0.31.0 launcher `PLE=int4|int4-disk` path. `#announcements` (11 Oct): all three PLE modes
  tested; speed at parity. Hub **`v0.31.0-extras`** includes this.
- `--max-num-batched-tokens 2048` + chunked prefill was the suspected cause of the **128k PP cliff**.
  Raise to **4096** (or see [troubleshooting](../troubleshooting/vllm-flash-next.md#flash-next-128k-prefill-cliff)).
- Concurrent varlen GDN prefill still has a fork kernel addressing bug
  (`gdn_prefill_o_rdna2.cu` reuses a global chunk index). Single-stream benches can look fine.
- The PR is huge and **dirty** against `rdna_extras` — wait for a cleaned cherry-pick / image
  before calling it production. Day-to-day Flash-Next remains
  [`leapdragon/vllm-rdna2-qwen`](https://github.com/leapdragon/vllm-rdna2-qwen).
- `#vllm-rdna` (12 Oct): **latest `rdna_extras`** can reject this Intel pack at startup even when
  PLE is unquantized (`INCConfig` / `Qwen4Exp PLE embedding`). Upstream
  [vLLM #59990](https://github.com/vllm-project/vllm/pull/59990) is merged; the fork cherry-pick
  was still in queue. Prefer `wtdcode` AWQ + `primitive-ai` PLE-quant until that lands — see
  [troubleshooting](../troubleshooting/vllm-flash-next.md#autoround-ple-incconfig).

Also watch [TheRock ROCR idle-CPU spin](../troubleshooting/vllm.md#rocr-idle-cpu-spin-therock-714)
on ROCm 7.14 hosts.

Serve commands (4× PIECEWISE, `#17`, PP3, overlays) are on [Flash-Next serve lines](./flash-next-serve.md).

## Swift 1.5 Flash-Next (`#vllm-rdna` Sep 25–26) {#swift-15-flash-next}

Public **shorter-reasoning** derivative of Qwen3.8 Flash-Next
([`ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AWQ`](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AWQ);
AutoRound sibling
[`ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AutoRound`](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-W4A16-AutoRound)).
Publisher card (BF16 vs base, not a wiki bench): at `xhigh`, GPQA-Diamond median thinking tokens drop **63.4%** (score 89.80% → 89.60%). Across the nine benches on that table, the median-token change runs from **−7.1%** (C-Eval) to **−63.4%** (GPQA-Diamond). Terminal-Bench 2.1 **mean** output tokens go **up 11.9%**. Some scores move by more than 1 point (IFBench 73.20 → 70.13, AIME 2026 98.67 → 96.67). AWQ is `compressed-tensors` W4A16 — same runtime class as
other Flash-Next INT4 packs, **not** Hub `-extras`.

`#vllm-rdna` (Sep 25–26) community first-look on **3× V620**: the **AWQ** pack ran at about the
same speed as the host’s usual AutoRound Flash-Next line (**~1300 tok/s** prefill / **~45 t/s**
decode) and was called **more verbose**. Treat tok/s as **Needs verify**. Two-card fit is
unconfirmed (community: “won’t fit”).

**AutoRound caveat:** the Swift AutoRound config is **50 iterations / light tuning** (512-token
calibration). Community compared that to Intel AutoRound’s **200** iterations and noted Intel’s
attention projections stay **bf16** while the Swift AutoRound pack quantized them to **int4**.
`#vllm-rdna` (Sep 26): Swift AutoRound was **~5% faster** than the host’s usual Flash-Next line —
expected if the pack is more aggressively quantized, not a quality win. `#vllm-rdna` (Sep 27):
the same AutoRound pack **looped badly** on a later host — treat that as a **quality** warning,
not a speed footnote. Do **not** treat “AutoRound vs AWQ quality” as settled from Discord —
read the quant config, and prefer the **AWQ** sibling if you want a first try.
**Community / Needs verify.**

llama.cpp sibling: [`ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF`](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF)
(`#llamacpp` Sep 30–Oct 2). Community **2× V620**, IQ3_xs-class + q4_0 ngrams in **~48 GB** host RAM,
**MTP**: **~400 PP / ~40 TG** (4k/1k batch). `#llamacpp` Oct 2 **IQ3_XXS** + CPU
`per_layer_token_embd` + MTP: **~800 → ~650 PP** at ~30k / **~35 → ~20 TG** (2k/1k batch;
community called it **VRAM-bound**). **Needs verify.** See
[speculative table](../llama-cpp/rdna2-speculative.md) and
[serve line](../llama-cpp/rdna2-serving.md#swift-iq3-xxs-2x).

## Related

- [Serve lines](./flash-next-serve.md)
- [Recipes](./recipes.md) — Hub `-extras`, Swift, and the TP=2 27B snapshot
- [Quantization](./quantization.md) — MTP unbreak, AutoRound vs Swift
- [Flash-Next troubleshooting](../troubleshooting/vllm-flash-next.md)
- [Choose a stack](../choose-a-stack.md)

