# Radiance (gfx1030 fork)

Experimental HIP server. Not a default next to [vLLM](./vllm/overview.md) or [llama.cpp](./llama-cpp/overview.md). Community tok/s are **Needs verify** in [Verification status](./reference/verification.md#radiancemd).

[`opengfx1030/radiance`](https://github.com/opengfx1030/radiance) forks [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance). `libgfx1030` (gfx1030–gfx1036) takes priority over upstream `libr2d`. Default branch **`gfx1030`**. Merged [`#2`](https://github.com/opengfx1030/radiance/pull/2) (10 Dec 2026) is the **2.9.0** rebase plus TP8. `#radiance` / `#general` (9–11 Dec).

## Build

Upstream Hub [`stilldeadcode/radiance`](https://hub.docker.com/r/stilldeadcode/radiance) bundles RDNA3 / RDNA4 / Halo, not this fork. `#radiance` (10 Dec): org Docker is still WIP. Clone and build:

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
| Pipeline parallelism | `#general` (10 Dec): no PP, and none expected. Use TP. **Community / Needs verify.** |
| DeepSeek-V4.1 / GLM-5.3 / ERNIE-5.5 | `#radiance` (10 Dec): speculation off, they still did not load on gfx1030 (missing `quant_roundtrip` / `mhc_collapse`). The fork README model table still lists those families. **Needs verify.** [Cilla](https://github.com/crispyging/cilla-v620) is the other HIP path. |
| TP8 | [`#2`](https://github.com/opengfx1030/radiance/pull/2) adds it. **Needs verify** on 8 cards. |
| Inkling-2-Mini | Merged [`#3`](https://github.com/opengfx1030/radiance/pull/3) (11 Dec): fused q/k/v/r/gate GEMM is optional so gfx1030 can load Inkling 2. Not a vLLM recipe. |

## KV: i8, i4r, i6r {#kv-i4r}

Merged [`#1`](https://github.com/opengfx1030/radiance/pull/1) (10 Dec) adds rotated **`i4r`** and **`i6r`** KV in `libgfx1030`, checked on **4× V620**. The PR’s bytes/tok column is **per rank at TP=4** (Qwen3.8 Flash-Next IQR-V4, no MTP, 12 QSA layers). **Fork-source**, not wiki-tested:

| KV | Bytes/tok per rank (TP=4) |
|---|---|
| `bf16` | 12.75 KiB |
| `i8` | 6.80 KiB |
| `i6r` | 5.30 KiB |
| `i4r` | 3.80 KiB |

Set `kv-cache-dtype` in YAML. `RADIANCE_KV_I4R_ROTATE` is in the PR. KLD and streaming tables stay in the PR body.

Community 1× / TP=4 tok/s (`#radiance`, 9–11 Dec) are **Community / Needs verify** and are not a serve recipe — [verification](./reference/verification.md#radiancemd).

## Related

- [Choose a stack](./choose-a-stack.md)
- [Useful resources](./meta/resources.md)
- [Qwen4 on vLLM](./vllm/qwen4.md) — different engine
