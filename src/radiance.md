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
| Same-engine concurrency | `#radiance` (11 Dec): still being worked on. Prefill/decode **disaggregation** is the documented split — [DISAGG](#disagg). **Community / Needs verify.** |

## TP all-reduce (`tp-wire`) {#tp-wire}

[`docs/GUIDE.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/GUIDE.md): `tp-wire` is `exact` (default) or **`wht6`** (lossy int8 / WHT6 all-reduce above `tp-wire-min-kb`). The same guide: `tp-wire: wht6` reduces all-reduce traffic on PCIe. `#radiance` (11 Dec): a 4× V620 host whose prefill was about half of another 4× **180 W** box was pointed at `tp-wire: wht6`. **Community / Needs verify.** Not a power-cap change — still enable [PCIe P2P](./tuning/p2p.md).

```yaml
models:
  m:
    model: /path/to/model.rad
    tp: 4
    tp-wire: wht6
```

## Prefill / decode split {#disagg}

[`docs/DISAGG.md`](https://github.com/opengfx1030/radiance/blob/gfx1030/docs/DISAGG.md): separate prefill and decode engines in one process on **disjoint** cards (`prefill-model`, `handoff-pool-mib`, optional `handoff-p2p-mib` for GPU-to-GPU KV). Off unless configured. Weights load on both ends. `#radiance` (11 Dec) pointed at that doc for 4+4-style splits; it is **not** a wiki recipe and is **not** pipeline parallelism (still none — table above).

## Image, video, audio {#image-video-audio}

Merged [`#9`](https://github.com/opengfx1030/radiance/pull/9) (11 Dec) adds gfx1030 image/video attention kernels. Fork-source on **2× V620**, Qwen-Image **2.1 Turbo IQ8R**, `tp: 2`, 1024×1024 / 8 steps: text-to-image **11.122 s**, image edit **17.763 s**. `#radiance` (11 Dec): not a ComfyUI replacement — the point is LLM and image on one Radiance port. **Fork-source / Needs verify.** Not a vLLM recipe. GUIDE routes: `POST /v1/images/generations`, `POST /v1/images/edits`, `POST /v1/videos`.

Merged [`#10`](https://github.com/opengfx1030/radiance/pull/10) (11 Dec) adds Ming-3.0-TTS kernels. Fork-source pack [`gostar77/ming-3.0-tts-0.5b-bf16-radiance`](https://huggingface.co/gostar77/ming-3.0-tts-0.5b-bf16-radiance) (~**2.84 GiB** VRAM). PR: ~**2.1×** realtime (`RTF ~0.47`) on **1× V620**. **Fork-source / Needs verify.** Different stack from [YuE2](./meta/resources.md). GUIDE: `POST /v1/audio/speech`.

## KV: i8, i4r, i6r {#kv-i4r}

Merged [`#1`](https://github.com/opengfx1030/radiance/pull/1) (10 Dec) adds rotated **`i4r`** and **`i6r`** KV in `libgfx1030`, checked on **4× V620**. The PR’s bytes/tok column is **per rank at TP=4** (Qwen3.8 Flash-Next IQR-V4, no MTP, 12 QSA layers). **Fork-source**, not wiki-tested:

| KV | Bytes/tok per rank (TP=4) |
|---|---|
| `bf16` | 12.75 KiB |
| `i8` | 6.80 KiB |
| `i6r` | 5.30 KiB |
| `i4r` | 3.80 KiB |

Set `kv-cache-dtype` in YAML. `RADIANCE_KV_I4R_ROTATE` is in the PR. KLD and streaming tables stay in the PR body.

Community 1× / TP=4 tok/s (`#radiance`, 9–12 Dec) are **Community / Needs verify** and are not a serve recipe — [verification](./reference/verification.md#radiancemd).

## Related

- [Choose a stack](./choose-a-stack.md)
- [Useful resources](./meta/resources.md)
- [Qwen4 on vLLM](./vllm/qwen4.md) — different engine
