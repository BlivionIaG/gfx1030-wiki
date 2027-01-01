# hix2

Custom gfx1030 engine. Zero-ROCm Zig **0.17.1** process that talks to `/dev/kfd` AQL. Main engine: [Radiance](./radiance.md). Secondary vLLM path: [`opengfx1030/vllm-rdna`](./vllm/overview.md).

Repo: [`BlivionIaG/hix2`](https://github.com/BlivionIaG/hix2). Default branch `main`. README at tip [`c75e3b87`](https://github.com/BlivionIaG/hix2/commit/c75e3b876867ea4d7ebca5781b741758432dca8f) (1 Jan 2027).

## What it is

README: bare-metal Zig engine for AMD RDNA1/2/3, Apple Silicon Metal 4 / NAX, and CPU SIMD. Linux GPU path uses `/dev/kfd`. No ROCm runtime. Serves OpenAI and Anthropic HTTP APIs. `.hix2pack` serving checks are in [`CONTRIBUTING.md`](https://github.com/BlivionIaG/hix2/blob/c75e3b876867ea4d7ebca5781b741758432dca8f/CONTRIBUTING.md).

Hardware in that README:

- RDNA2 `gfx1030`–`gfx1036`, **qualified**: Radeon PRO V620 (`TP=1, 2, 4, 8`).
- RDNA3 `gfx1100`–`gfx1103`, README says **qualified** (RX 7900 XTX).
- RDNA1 `gfx1011`, **experimental**.

Primary quant formats named in the README: **FITQ 2.0** and **HI2 v7**. The model table still lists HI2 **v6.x** (DeepSeek-V4.1) and HI2 **v6.2** (Mistral-5-Nano).

## Models (README)

From the README model table at `c75e3b87`. Wiki has not re-run these serves.

| Model | Quant named in the README | GPU note |
|---|---|---|
| DeepSeek-V4.1 | `HI2 v6.x`, `TrellisMX`, native `MXFP4` / `MXFP8` | RDNA2/3 `TP=1, 2, 4, 8` |
| Hy4.1-Flash-INT4 | `INT4` g128 + `FP8` E4M3 | RDNA2 `TP=1, 2, 4, 8` |
| Mistral-5-Nano (95B-A7B) | `HI2 v6.2`, `FITQ 2.0`, `MXFP4` | RDNA2/3 `TP=1, 2, 4` |
| Muse-Glimmer-1.5 (30B) | `HI2 v7.0`, `FITQ 2.0` | RDNA2/3, 1 GPU |
| Qwen4 | `HI2 v7/v6/v5`, `FITQ 2.0`, `GGUF IQ4` | RDNA1/2/3 `TP=1, 2, 4` |
| Inkling-2-Mini | `HI2 v4.1` | RDNA1/2/3 `TP=1, 2, 4`. **HI2 v7** on 2× is not this row — [Inkling v7](#inkling-hi2-v7). |
| LFM3-Omni / LFM3-2B | `FP16`, `HI2 v7.0`, `HI4` | RDNA1/2/3, 1 GPU |
| LiquidAI `d1-Omni-2B` / `d1-2B` | `FP16` | RDNA1/2/3, 1 GPU |
| `ctxprune-small` (ModernBERT) | Unquantized | CPU SIMD |

README headline tok/s stay on the repo. They are **Needs verify** here.

## Inkling-2-Mini HI2 v7 {#inkling-hi2-v7}

The README table above is still **HI2 v4.1** for Inkling. `#hix2` (1 Jan 2027): **hix2 `v0.6.11`**, **2× V620**, pack **Inkling-2-Mini-HI2-v7-3.75bpw**:

- `--tp 2` dies with `error: UnsupportedHi2V7TpSharding`.
- Same binary **loads Qwen4-35B-A3B-HI2-v7-3.75bpw at TP=2**, so v7 weights are not generally broken.

Fork-source at tip `c75e3b87`: [`src/model/inkling2/decode.zig`](https://github.com/BlivionIaG/hix2/blob/c75e3b876867ea4d7ebca5781b741758432dca8f/src/model/inkling2/decode.zig) returns that error when `is_v7` and `tp_world > 1` (and also refuses MoE offload on v7). Do not treat Inkling HI2 v7 as a 2-card recipe. A same-thread **TP=1** `ShapeMismatch` is a single report — **Needs verify**.

## Get it

Latest tag: **`v0.6.11`** ([`0da34fa5`](https://github.com/BlivionIaG/hix2/commit/0da34fa51d86f9b5d2acc7ffac8ecab9e41bdd2f), 31 Dec 2026). Tip `c75e3b87` is after that tag (`v0.6.10` also landed 31 Dec).

Container (README):

```sh
docker pull ghcr.io/blivioniag/hix2:latest
```

`:latest` ships kernels for `gfx1011,gfx1030,gfx1100`. Needs `/dev/kfd`, `/dev/dri`, and `RLIMIT_MEMLOCK=unlimited`. Full `docker run` line: [README Quick Start](https://github.com/BlivionIaG/hix2/blob/c75e3b876867ea4d7ebca5781b741758432dca8f/README.md#quick-start).

Source:

```sh
git clone https://github.com/BlivionIaG/hix2.git
cd hix2
zig build -Doptimize=ReleaseFast
```

## Toolchain (#314)

[`#314`](https://github.com/BlivionIaG/hix2/issues/314) recorded a split: CI image `hix2-ci:rocm10.2.0` (LLVM 24) vs `build.zig` preferring ROCm 7.2.4 / LLVM 22. The issue is **closed** 26 Dec 2026. Owner comment: align contributing to CI, with 7.14 allowed.

Current tree at `c75e3b87`:

- CI: [`ghcr.io/blivioniag/hix2-ci:rocm10.2.0-zig0.17.1`](https://github.com/BlivionIaG/hix2/blob/c75e3b876867ea4d7ebca5781b741758432dca8f/.github/workflows/ci.yml)
- [`build.zig`](https://github.com/BlivionIaG/hix2/blob/c75e3b876867ea4d7ebca5781b741758432dca8f/build.zig): prefer ROCm 10.2.x, then 7.14.x
- [`CONTRIBUTING.md`](https://github.com/BlivionIaG/hix2/blob/c75e3b876867ea4d7ebca5781b741758432dca8f/CONTRIBUTING.md): CI is `core-10.2` / LLVM 24; 7.14 / LLVM 23 is allowed

The 7.2.4 preference in the issue body is no longer what `build.zig` does.

## Port candidates

Issues [`#302`](https://github.com/BlivionIaG/hix2/issues/302)–[`#313`](https://github.com/BlivionIaG/hix2/issues/313), label `port-candidate`. As of 31 Dec 2026: `#302`–`#305`, `#307`, `#308`, `#312`, `#313` are **closed**; `#306`, `#309`, `#310`, `#311` stay **open**. Not a merged engine.

## Related

- [Choose a stack](./choose-a-stack.md)
- [Radiance](./radiance.md)
- [Useful resources](./meta/resources.md)
