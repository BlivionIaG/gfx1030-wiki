# Hy4-flash (vLLM HEAD)

This page answers how to serve the in-tree Hy4-flash HI2 recipe on 4× V620.

> **HEAD-only.** Native gfx1030 serving landed on
> [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras`
> ([`#252`](https://github.com/opengfx1030/vllm-rdna/pull/252) /
> [`#253`](https://github.com/opengfx1030/vllm-rdna/pull/253) 2 Dec 2026,
> prefill follow-up [`#258`](https://github.com/opengfx1030/vllm-rdna/pull/258)
> 3 Dec). **Not** in Hub **`v0.31.0-extras`**. See
> [Verification status](../reference/verification.md#hy4-flashmd).

[`BlivionIaG/Hy4-flash-HI2-3.5bpw`](https://huggingface.co/BlivionIaG/Hy4-flash-HI2-3.5bpw)
is a **HI2 v4.1 3.5 bpw** pack of **HYV4-Flash** (Hy4-flash). On gfx1030 the
fork serves it with Wave32 HIP (no Triton on the hot path), **DFly** speculative
decode (`DFLY=1`, `N=5`), INT8 UVA **Engram** tables in host page cache, and the
Rust HTTP frontend (`RUST_FRONTEND=1`). `#vllm-rdna` (3 Dec): the in-tree recipe
**runs** on a 4× V620 host. This is **not** a 4-card Flash-Next replacement.

Day-to-day Flash-Next stays `RECIPE=flashnext-mtp2`. Hy4 is in the tree at tip [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123) (after `#258`). Use a GHCR `nightly` built from that commit, or a clone of it. `01ff11c860` is an older tip.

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
| Spec | **DFly** `N=5` (`MTP=0`) | `DFLY=0` for plain decode |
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
