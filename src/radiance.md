# Radiance (gfx1030 fork)

> **WIP / experimental.** Not a wiki default versus [vLLM](./vllm/overview.md) or
> [llama.cpp](./llama-cpp/overview.md). Throughput numbers below are
> **community** or **fork-source** — see [Verification status](./reference/verification.md).

[`opengfx1030/radiance`](https://github.com/opengfx1030/radiance) is an AMD RDNA2
fork of [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance)
(C++20 HIP inference server). The fork’s `libgfx1030` backend (gfx1030–gfx1036)
takes priority over upstream `libr2d`. Default branch is **`gfx1030`** as of
10 Dec 2026 (Radiance **2.9.0** rebase, merged
[`#2`](https://github.com/opengfx1030/radiance/pull/2)). `#radiance` / `#general`
(9–11 Dec).

Pick this stack from [llama.cpp or vLLM](./choose-a-stack.md) only if you want
the Radiance `.rad` / YAML path. Day-to-day serving on V620 is still vLLM
`-extras` or the llama.cpp RDNA2 fork.

## Build

Upstream Hub [`stilldeadcode/radiance`](https://hub.docker.com/r/stilldeadcode/radiance)
bundles **RDNA3 / RDNA4 / Halo**, not this fork. The org has **no** published
gfx1030 image yet (`#radiance` 10 Dec: Docker is still WIP; community also
runs the fork on **ROCm 10.2**). A community Hub image
[`schimazing/radiance-gfx1030`](https://hub.docker.com/r/schimazing/radiance-gfx1030)
exists — **unofficial**, not a wiki default. Clone and build:

```sh
git clone https://github.com/opengfx1030/radiance.git
cd radiance
./build.sh
```

README: ROCm **10.1** clang; **7.2** also supported; set `ROCM_PATH` if not
`/opt/rocm`. From a build tree:

```sh
export RADIANCE_HOME=$PWD/build/radiance_home
build/bin/radiance --config /path/to/radiance.yaml --check
build/bin/radiance --config /path/to/radiance.yaml
```

Keys live in upstream [`docs/GUIDE.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/GUIDE.md).
Community TP=4 QFN configs used `kernels: libgfx1030,spechub,libavx,libref`,
`kv-cache-dtype: i8`, and `p2p: on` — copy **keys**, not anyone’s home paths.
Enable [PCIe P2P](./tuning/p2p.md) the same way you would for vLLM TP.

## Limits (durable)

| Constraint | Status |
|---|---|
| **Pipeline parallelism** | `#general` (10 Dec): Radiance has **no PP** and is not expected to grow one. Use **TP** (or more instances) instead of vLLM `PP=2` recipes. |
| **DeepSeek-V4.1-Flash / GLM-5.3-Flash / ERNIE-5.5** | `#radiance` (10 Dec): with speculation off they still **do not load** on gfx1030 — missing kernels for `quant_roundtrip` (`fp8_e4m3` / `ue8m0`) and `mhc_collapse`. Not a missing flag. Use [Cilla](https://github.com/crispyging/cilla-v620) / vLLM 8× for those families. |
| **TP8** | Early IQ4R Qwen4 experts would not split across 8 ranks (`qwen4exp`). Merged [`#2`](https://github.com/opengfx1030/radiance/pull/2) adds TP8 + 2.9.0; treat **8-card** as **Needs verify**. |
| **Inkling-2-Mini** | Merged [`#3`](https://github.com/opengfx1030/radiance/pull/3): fused q/k/v/r/gate GEMM is optional so gfx1030 can load Inkling 2. Not a vLLM recipe. |
| **Image / video gen** | `#radiance` (10 Dec): not tried on this fork yet; work remaining. |

## KV cache: i8, i4r, i6r {#kv-i4r}

Community first boots used **`kv-cache-dtype: i8`**. Merged
[`opengfx1030/radiance#1`](https://github.com/opengfx1030/radiance/pull/1)
(10 Dec) lands Radiance’s rotated low-bit KV formats **`i4r`** (4-bit) and
**`i6r`** (6-bit) in `libgfx1030`, validated on **4× V620**. PR-source
(Qwen3.8 Flash-Next IQR-V4, TP=4; not wiki-tested):

| KV | Bytes/tok (no MTP, 12 QSA layers) | Notes |
|---|---|---|
| `bf16` | 12.75 KiB | Reference |
| `i8` | 6.80 KiB | Community default so far |
| `i6r` | 5.30 KiB | Closer to `i8` quality in the PR KLD table |
| `i4r` | 3.80 KiB | Smaller; lower MTP accept in the PR streaming table |

Set `kv-cache-dtype` in YAML. Follow the PR / `libgfx1030` README for
`RADIANCE_KV_I4R_ROTATE`. **Fork-source / Needs verify** on a second host.

## Community reports {#community}

`#radiance` (9–11 Dec). **Needs verify.** Not a serve recipe.

- Author: **TP=4** Qwen3.8 Flash-Next (QFN) and Qwen4-35B; QFN load **16 s** on
  a 3945WX + 64 GB + 1 TB NVMe host. MedGemma 2 TP and QFB TP4 also booted.
- Author QFN TP=4 ~**190** tok/s decode at **200 W** with VRAM **1000 → 1075 MHz**;
  ~**400** tok/s aggregate at 8 concurrent. `p2p: on`; one report was TP=4 gen4×16
  behind a **PCIe gen3** root.
- One **1× V620** Qwen4-35B host (Radiance 2.8.0 / fork `9204035`, i8 KV, 32K
  max context). Prefill by prompt size (1K / 4K / 8K / 16K / 30K) and decode at
  context 0 / 4K / 16K / 30K:

  | Pack / spec | Prefill (1K→30K) | Decode (0→30K) |
  |---|---|---|
  | [`davetha/Qwen4-35B-A3B-Radiance-IQ4R-V4`](https://huggingface.co/davetha/Qwen4-35B-A3B-Radiance-IQ4R-V4), no MTP | 4103 … 3168 | 86 … 82 |
  | same, MTP=2 | 3964 … 3109 | 124 … 113 |
  | same + swapped Qwen MTP head, MTP=2 | 3965 … 3117 | 143 … 134 |
  | [`StillDeadcode/qwen4-35b-a3b-iqr-v4`](https://huggingface.co/StillDeadcode/qwen4-35b-a3b-iqr-v4) DFlash2-3 | 3597 … 2918 | 118 … 115 |

- **TP=4**, all VRAM: ~**170** t/s IQ4R, ~**130** t/s IQ8R, Qwen3.8 Flash-Next
  ~**120** t/s. One **1×** host at **180 W**: decode **120–169** tok/s (avg
  ~132 on a long generation), prefill **2500–3260**.

Public `.rad` packs also include
[`StillDeadcode/qwen3.8-next-flash-iqr-v4`](https://huggingface.co/StillDeadcode/qwen3.8-next-flash-iqr-v4).
Use HF **org/repo** names, not Discord handles.

## Related

- [Choose a stack](./choose-a-stack.md)
- [Useful resources](./meta/resources.md)
- [Power tuning](./tuning/power.md) — 180 W / 200 W caps used in the reports above
- [Verification status](./reference/verification.md)
