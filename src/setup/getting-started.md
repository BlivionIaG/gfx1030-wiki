# Getting Started

**What this page answers:** how to go from a Linux host with a gfx1030 card to a ROCm install you can
check, then which inference page to open next. Default engine is [Radiance](../radiance.md).

## 1. Confirm your hardware

Make sure your card is a Navi 21 gfx1030 (or a [related RDNA2 card](./hsa-override.md)):

```sh
lspci | grep -i vga
# After ROCm is installed:
rocminfo | grep -m1 -o 'gfx[0-9]*'
```

See [Supported Hardware](./hardware.md) for the full card list. If the box **never POSTs** with
several V620s (especially behind a PLX switch), read [Host firmware](./host-firmware.md) before
chasing ROCm.

## 2. Install ROCm

Follow [Installing ROCm](./installing-rocm.md). As of the
[ROCm 7.14.0 install guide](https://rocm.docs.amd.com/en/docs-7.14.0/install/rocm.html)
(published 2026-09-02), the gfx1030 userspace package is `amdrocm7.14-gfx1030`, not a package named
`rocm`. After install, GPU access is the `render` and `video` groups:

```sh
sudo usermod -aG render,video "$LOGNAME"
# Reboot, then verify:
rocminfo
clinfo | grep -i 'gfx\|Board'
```

The vLLM serve pin, from the fork README at
[`4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/README.md),
is **ROCm 7.14.0 / torch 2.12.0+rocm7.14.0 / Triton 3.7.1**.
[`docker/Dockerfile.rdna` @ `4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/docker/Dockerfile.rdna)
bases on `docker.io/blivioniag/rocm-rdna:7.14.0`. The image workflow still sets
`ROCM_VERSION: 10.2.0`
([`docker-image.yml` @ `rdna_extras`](https://github.com/opengfx1030/vllm-rdna/blob/rdna_extras/.github/workflows/docker-image.yml)).
That label is not the Dockerfile base. Triton **3.9.0** drops gfx10
([release notes](https://github.com/triton-lang/triton/releases/tag/v3.9.0), 2026-10-27).
Stay on the 3.7.1 pin unless you are deliberately testing 3.8. Current
[`vllm-rdna-docker` / `rocm-base` bake](https://github.com/opengfx1030/vllm-rdna-docker/blob/master/docker-bake.hcl)
is ROCm **10.2.0** / Triton **3.9.0** — not this vLLM pin.

## 3. (Optional) Tune the card

If you run one or more **Radeon PRO V620** (or **PRO W6800**) cards, these tweaks are worth doing
before you load models. Power cap and P2P validation in
[`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox) is Fedora 43 (kernels 6.17.6 and 7.1.7)
and, for the power cap only, Ubuntu 26.04 kernel `7.0.0-30-generic`. P2P on Intel is an A/B — see
[When P2P helps](../tuning/p2p.md#when-p2p-helps--and-when-it-does-not).

AMD lists V620 total board power as **300 W**
([product page](https://www.amd.com/en/products/accelerators/radeon-pro/amd-radeon-pro-v620.html)).
In `sienna_cichlid_init_ppt_limits()` the driver sets the sysfs minimum to
`default * (100 - od_percent_lower) / 100`, and `od_percent_lower` stays 0 unless the power-play
table advertises an OverDrive power-limit range
([linux `007722b` `sienna_cichlid_ppt.c`](https://github.com/torvalds/linux/blob/007722b8211f7b34fdf21b1e6a9c32497633ea29/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c)).
When that range is absent, the minimum equals the VBIOS default. The
[toolbox](https://github.com/opengfx1030/v620_toolbox) reads that default as **250 W** on a stock
V620 and patches the floor to **120 W**, then applies a **180 W** boot cap. This page has not
re-read `power1_cap_default` on hardware.

- [Power Tuning](../tuning/power.md) — that 250 W floor → 120 W, then a 180 W boot cap.
  Passthrough VM and need OD clocks instead? See
  [Soft unlock](../tuning/power.md#soft-unlock-passthrough-vms)
  ([`amd-v620-soft-unlock`](https://github.com/Tamalero/amd-v620-soft-unlock)).
- [Disabling ECC](../tuning/ecc.md) — Pro cards hide ~2 GB behind ECC; optional extra VRAM.
- [Multi-GPU PCIe P2P](../tuning/p2p.md) — enable GPU↔GPU peer-to-peer for multi-card setups.

Baremetal power floor + P2P come from the [`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox)
repo.

## 4. Run an inference stack

Default: [Radiance](../radiance.md) (`opengfx1030/radiance`, branch `gfx1030`).

Custom engine: [hix2](../hix2.md).

Secondary vLLM path (Docker):

- [Onboard vLLM on V620](../vllm/onboarding.md) — Hub **`v0.31.0-extras`** or the
  fork launcher (`serve_rdna.sh`).
- [Running vLLM (Docker)](../vllm/running.md) — [`blivioniag/vllm-rdna`](https://hub.docker.com/r/blivioniag/vllm-rdna)
  on a [`blivioniag/rocm-rdna`](https://hub.docker.com/r/blivioniag/rocm-rdna) PyTorch base.
- [vLLM recipes](../vllm/recipes.md) — Hub `-extras` vs recipe container vs Flash-Next by card count.

Prefer GGUF? See [Building & Running llama.cpp](../llama-cpp/building.md) (ROCm or Vulkan).

vLLM image builds: [Building the Images](../vllm/images.md) and [The rdna_extras fork](../vllm/fork.md).
Host `uv` venv: [Host venv](../vllm/host-venv.md).

## 5. Smoke test

ROCm / vLLM smoke (skip for Radiance or hix2 host checks that do not use PyTorch):

```sh
# Inside a rocm-rdna / vllm-rdna container, or a local ROCm PyTorch env:
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

You should see `True` and your Radeon card's name. If not, see [Troubleshooting](../troubleshooting/index.md).

## 6. Join the community Discord

Questions, live benches, and fork updates land first on **gfx1030 club**:
[https://discord.gg/n4VYYE9vAZ](https://discord.gg/n4VYYE9vAZ) (`#vllm-rdna`, `#llamacpp`, `#general`,
`#benchmarks`). See [Useful resources](../meta/resources.md#community-discord).

Editors: local preview and page conventions are in [Contributing](../meta/contributing.md).

