# hix2

Custom gfx1030 engine. Zero-ROCm Zig **0.17.1** process that talks to `/dev/kfd` AQL. Main engine: [Radiance](./radiance.md). Secondary vLLM path: [`opengfx1030/vllm-rdna`](./vllm/overview.md).

Repo: [`BlivionIaG/hix2`](https://github.com/BlivionIaG/hix2). Default branch `main`. README at tip [`9d8b03f8`](https://github.com/BlivionIaG/hix2/commit/9d8b03f826738dfc772dfe955984924d10599f42) (2 Jan 2027, tag **v0.6.16**).

## What it is

README: bare-metal Zig engine for AMD RDNA1/2/3, Apple Silicon Metal 4 / NAX, and CPU SIMD. Linux GPU path uses `/dev/kfd`. No ROCm runtime. Serves OpenAI and Anthropic HTTP APIs. `.hix2pack` serving checks are in [`CONTRIBUTING.md`](https://github.com/BlivionIaG/hix2/blob/9d8b03f826738dfc772dfe955984924d10599f42/CONTRIBUTING.md). Linux is the gfx1030 path. `#general` (1 Jan 2027): Windows is **not** shipped yet (Vulkan is the planned Windows GPU path). Until then the Windows-compatible HIP option in this Discord is [Strata](./choose-a-stack.md), not hix2.

Hardware in that README:

- RDNA2 `gfx1030`–`gfx1036`, **qualified**: Radeon PRO V620 (`TP=1, 2, 4, 8`).
- RDNA3 `gfx1100`–`gfx1103`, README says **qualified** (RX 7900 XTX).
- RDNA1 `gfx1011`, **experimental**.

Primary quant formats named in the README: **FITQ 2.0** and **HI2 v7**. The model table still lists HI2 **v6.x** (DeepSeek-V4.1) and HI2 **v6.2** (Mistral-5-Nano).

## Models (README)

From the README model table at `9d8b03f8`. Wiki has not re-run these serves.

| Model | Quant named in the README | GPU note |
|---|---|---|
| DeepSeek-V4.1 | `HI2 v6.x`, `TrellisMX`, native `MXFP4` / `MXFP8` | RDNA2/3 `TP=1, 2, 4, 8` |
| Hy4.1-Flash-INT4 | `INT4` g128 + `FP8` E4M3 | RDNA2 `TP=1, 2, 4, 8` |
| Mistral-5-Nano (95B-A7B) | `HI2 v6.2`, `FITQ 2.0`, `MXFP4` | RDNA2/3 `TP=1, 2, 4` |
| Muse-Glimmer-1.5 (30B) | `HI2 v7.0`, `FITQ 2.0` | RDNA2/3, 1 GPU |
| Qwen4 | `HI2 v7/v6/v5`, `FITQ 2.0`, `GGUF IQ4` | RDNA1/2/3 `TP=1, 2, 4` |
| Inkling-2-Mini | `HI2 v4.1` | RDNA1/2/3 `TP=1, 2, 4`. **HI2 v7** is a later pack — [Inkling v7](#inkling-hi2-v7). |
| LFM3-Omni / LFM3-2B | `FP16`, `HI2 v7.0`, `HI4` | RDNA1/2/3, 1 GPU |
| LiquidAI `d1-Omni-2B` / `d1-2B` | `FP16` | RDNA1/2/3, 1 GPU |
| `ctxprune-small` (ModernBERT) | Unquantized | CPU SIMD |

README headline tok/s stay on the repo. They are **Needs verify** here.

## Inkling-2-Mini HI2 v7 {#inkling-hi2-v7}

The README table above is still **HI2 v4.1** for Inkling. Public HI2 v7 packs named in `#hix2` (1 Jan 2027): [`BlivionIaG/Qwen4-35B-A3B-HI2-v7-3.75bpw`](https://huggingface.co/BlivionIaG/Qwen4-35B-A3B-HI2-v7-3.75bpw) and [`BlivionIaG/Muse-Glimmer-1.5-30B-HI2-v7-3.07bpw`](https://huggingface.co/BlivionIaG/Muse-Glimmer-1.5-30B-HI2-v7-3.07bpw).

`#hix2` (1 Jan): **hix2 `v0.6.11`**, **2× V620**, pack **Inkling-2-Mini-HI2-v7-3.75bpw** died at `--tp 2` with `error: UnsupportedHi2V7TpSharding`. Same binary loaded Qwen4 HI2 v7 at TP=2. That refuse is gone on **`v0.6.13`** and later (`#hix2` same day: Inkling **boots** at TP=2). Fork-source at **v0.6.16** [`decode.zig`](https://github.com/BlivionIaG/hix2/blob/9d8b03f826738dfc772dfe955984924d10599f42/src/model/inkling2/decode.zig) implements v7 TP sharding instead of returning that error.

On **`v0.6.13`**, the same 2× host then ran **non-speculative**: serve logged `speculator=none`, and `--speculator dspark` fell back (`DSpark speculative decode is disabled under strict zero-eager serve until verifier graph capture lands`). Community: DSpark init was FITQ2-pack specific, so a plain safetensors + `mtp.safetensors` checkpoint did not load MTP. **Needs verify** on gfx1030. The **v0.6.16** [release notes](https://github.com/BlivionIaG/hix2/releases/tag/v0.6.16) claim Inkling DSpark speedups on **4× gfx1011**, not a V620 wiki test. A same-thread **TP=1** `ShapeMismatch` on `v0.6.11` is a single report — **Needs verify**.

## Get it

Latest tag: **`v0.6.16`** ([`9d8b03f8`](https://github.com/BlivionIaG/hix2/commit/9d8b03f826738dfc772dfe955984924d10599f42), 2 Jan 2027). `v0.6.13` (1 Jan) is the Inkling HI2 v7 TP boot fix; `v0.6.11` (31 Dec) is the last tag that refused Inkling v7 TP>1.

Container (README):

```sh
docker pull ghcr.io/blivioniag/hix2:latest
```

`:latest` ships kernels for `gfx1011,gfx1030,gfx1100`. Needs `/dev/kfd`, `/dev/dri`, and `RLIMIT_MEMLOCK=unlimited`. Full `docker run` line: [README Quick Start](https://github.com/BlivionIaG/hix2/blob/9d8b03f826738dfc772dfe955984924d10599f42/README.md#quick-start).

Source:

```sh
git clone https://github.com/BlivionIaG/hix2.git
cd hix2
zig build -Doptimize=ReleaseFast
```

## Toolchain (#314)

[`#314`](https://github.com/BlivionIaG/hix2/issues/314) recorded a split: CI image `hix2-ci:rocm10.2.0` (LLVM 24) vs `build.zig` preferring ROCm 7.2.4 / LLVM 22. The issue is **closed** 26 Dec 2026. Owner comment: align contributing to CI, with 7.14 allowed.

Current tree at `9d8b03f8`:

- CI: [`ghcr.io/blivioniag/hix2-ci:rocm10.2.0-zig0.17.1`](https://github.com/BlivionIaG/hix2/blob/9d8b03f826738dfc772dfe955984924d10599f42/.github/workflows/ci.yml)
- [`build.zig`](https://github.com/BlivionIaG/hix2/blob/9d8b03f826738dfc772dfe955984924d10599f42/build.zig): prefer ROCm 10.2.x, then 7.14.x
- [`CONTRIBUTING.md`](https://github.com/BlivionIaG/hix2/blob/9d8b03f826738dfc772dfe955984924d10599f42/CONTRIBUTING.md): CI is `core-10.2` / LLVM 24; 7.14 / LLVM 23 is allowed

The 7.2.4 preference in the issue body is no longer what `build.zig` does.

## Port candidates

Issues [`#302`](https://github.com/BlivionIaG/hix2/issues/302)–[`#313`](https://github.com/BlivionIaG/hix2/issues/313), label `port-candidate`. As of 31 Dec 2026: `#302`–`#305`, `#307`, `#308`, `#312`, `#313` are **closed**; `#306`, `#309`, `#310`, `#311` stay **open**. Not a merged engine.

## Related

- [Choose a stack](./choose-a-stack.md)
- [Radiance](./radiance.md)
- [Useful resources](./meta/resources.md)
