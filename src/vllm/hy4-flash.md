# Hy4-flash (vLLM HEAD)

This page answers how to serve the in-tree Hy4-flash HI2 recipe on 4× V620.

Shape from the [Hy4-flash README](https://huggingface.co/tencent/Hy4-flash). Engram tables sit at layers **1, 11, 21, and 31** (0-based). The drafter is **DFly2** (5 layers, 0.85B).

```mermaid
flowchart TB
  e["embed, hidden 3072"] --> L0
  L0["layer 0: sparse attention, dense FFN 13824"] --> r
  subgraph r["layers 1 to 41, MoE: 512 routed, top 16, plus 1 shared"]
    s["pattern: 2 sparse, then 10 times 3 SWA plus 1 sparse. 12 sparse and 30 SWA"]
    en["Engram at layers 1, 11, 21, 31"]
  end
  r --> h["lm_head"]
  r -.-> d["DFly2 drafter, 5 layers"]
```

> **HEAD-only.** Native gfx1030 serving landed on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`
> ([`#252`](https://github.com/opengfx1030/vllm-rdna/pull/252) /
> [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) 2 Dec 2026,
> prefill follow-up [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258)
> 3 Dec). **Not** in Hub **`v0.31.0-extras`**. See
> [Verification status](../reference/verification.md#hy4-flashmd).

[`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw)
is a **HI2 v4.1 3.5 bpw** pack of **HYV4-Flash** (Hy4-flash). On gfx1030 the
fork serves it with Wave32 HIP (no Triton on the hot path), **DFly2** speculative
decode (recipe `DFLY=1`, `DFLY_TOKENS=5`, engine method `dfly`), INT8 UVA **Engram** tables in host page cache, and the
Rust HTTP frontend (`RUST_FRONTEND=1`). `#vllm-rdna` (3 Dec): the in-tree recipe
**runs** on a 4× V620 host. This is **not** a 4-card Flash-Next replacement.

Day-to-day Flash-Next stays `RECIPE=flashnext-mtp2`. Hy4 is in the tree at kernel pin [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123) (after `#258`). Live tip is [`4569f249`](https://github.com/opengfx1030/vllm-rdna/commit/4569f249bdfbecd2959912cdd384e5a457fbafca). Use a GHCR `nightly` built from the live tip, or a clone of it. `01ff11c860` is an older tip.

## Recipe

File:
[`tools/rdna/recipes/hy4-flash-hi2-tp4-rust.env`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/tools/rdna/recipes/hy4-flash-hi2-tp4-rust.env).
`#252` landed the env + clamped SwiGLU HI2 path; `#253` is the HYV4Flash HIP
port. Clone + [host venv](host-venv.md), then:

```sh
MODEL=/path/to/Hy4-flash-HI2-v4.1-3.5bpw VENV=/path/to/venv \
  bash tools/rdna/serve_rdna.sh RECIPE=hy4-flash-hi2-tp4-rust
```

| Knob | In-tree default | Notes |
|---|---|---|
| Cards | **4×** V620, `TP=4` | Not a 1- or 2-card recipe |
| Port | **18297** | Recipe `HOST=127.0.0.1` — pass `HOST=0.0.0.0` to bind all interfaces |
| `MAXLEN` | **262144** | `FULL_AND_PIECEWISE` |
| Spec | **DFly2** (`DFLY=1`, `DFLY_TOKENS=5`, method `dfly`) | The card names a 5-layer DFly2 drafter. `DFLY=0` for plain decode |
| Frontend | Rust (`vllm-rs`) | **`language-model-only`** — no vision |
| Dense INT8 | **on** (`ONLY` + W8A8 prefill) | `kv_b_proj` / `lm_head` / `dfly` stay FP16 |
| Host RAM | Engram in page cache | Recipe comments ~**60 GiB** INT8 tables. Tight DRAM hosts should A/B something else |
| Hub | **No** | Clone HEAD / GHCR `nightly` after `#258` |

Do **not** copy another host’s `HIP_VISIBLE_DEVICES` list. The launcher default
on a 4-card box is `0,1,2,3`. `PRINT=1` dumps the exact argv.

`#253` author-host 4× V620 (Fork-source, not wiki-tested): 1k aggregate prefill
~**1373–1562** tok/s, single-request decode **101.9–107.7** tok/s (1k–64k),
DFly accept **4.68–5.72** tok/step, passkey **3/3** at 32k/64k/128k. `#258`
then reported **+34.9% to +59.5%** prefill on the same recipe (1k–128k cells)
with ITL p50 **−1.1% to −4.6%**. Treat those as **Fork-source**. Discord tok/s
stays **Needs verify**.

## Related

- [Serve scripts](serve-scripts.md) — launcher hygiene
- [Recipes](recipes.md) — card-count picks
- [Fork progress](fork-progress.md) — Hub vs HEAD
- [HI2 packs](../meta/resources.md) — quantizer + other HI2 checkpoints
