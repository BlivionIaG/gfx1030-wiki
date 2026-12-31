# Installing ROCm

**What this page answers:** which operating systems ROCm 7.14 lists for a gfx1030 PRO card, the
install commands from that release, and which ROCm versions this wiki pins for multi-GPU.

As of the [ROCm 7.14.0 compatibility matrix](https://rocm.docs.amd.com/en/docs-7.14.0/compatibility/compatibility-matrix.html)
(published 2026-09-02), **Radeon PRO W6800** and **Radeon PRO V620** are the gfx1030 cards in the
Radeon selector. Consumer Navi 21 cards (RX 6800 / 6800 XT / 6900 XT / 6950 XT) are the same LLVM
target and are **not** listed. A stock install is the right path for W6800 and V620. Other RDNA2
dies still need [HSA_OVERRIDE](./hsa-override.md).

The vLLM serve pin is the fork README at
[`4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/README.md):
**ROCm 7.14.0**, **torch 2.12.0+rocm7.14.0**, **Triton 3.7.1** from
`https://repo.amd.com/rocm/whl-multi-arch/`. Triton **3.9.0** (2026-10-27) removed gfx10
(`gfx101x`, `gfx103x`) and says to use Triton 3.8 for those GPUs
([release notes](https://github.com/triton-lang/triton/releases/tag/v3.9.0),
[PR #12042](https://github.com/triton-lang/triton/pull/12042)). Do not install Triton 3.9 or newer
on gfx1030. The vLLM pin stays 3.7.1. Live
[`docker-bake.hcl`](https://github.com/opengfx1030/vllm-rdna-docker/blob/master/docker-bake.hcl)
no longer has `base-rocm714`; it publishes `base-rocm1020` (Triton 3.9.0).

```mermaid
flowchart LR
  k["amdgpu kernel driver"] --> rocr["ROCr / HSA"]
  rocr --> hip["HIP"]
  hip --> libs["rocBLAS, hipBLASLt, MIOpen"]
  libs --> fw["PyTorch and Triton"]
  fw --> apps["vLLM or llama.cpp"]
```

That diagram is the userspace stack this wiki talks about. mdBook does not render Mermaid unless
`mdbook-mermaid` is installed; the source is still the layering.

> Follow the official
> [ROCm 7.14.0 install guide](https://rocm.docs.amd.com/en/docs-7.14.0/install/rocm.html)
> for the distro selector. Package filenames below are copied from that page as of 2026-09-02 and
> will move when AMD ships a newer installer.

## Supported operating systems

The 7.14.0 **Radeon** row (W6000 / V series included) lists:

- Ubuntu 26.04 (GA kernel 7.0), Ubuntu 24.04.4 (HWE 6.17), Ubuntu 22.04.5 (HWE 6.8)
- RHEL 10.2 (kernel 6.12.0-211) and RHEL 9.8 (kernel 5.14.0-687)

That row does **not** list Debian, Fedora, Rocky, or SLES. Older wiki text that treated Debian 12
and Rocky 9 as ROCm RDNA2 targets was ahead of this matrix and is removed.

Community hosts, not matrix rows:

- Fedora 43, kernels 6.17.6 and 7.1.7, for the V620 power cap and P2P in
  [`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox).
- Ubuntu 26.04 kernel `7.0.0-30-generic` for that repo's Ubuntu power-cap path.
- `#llamacpp` (Sep 17): a distro Ubuntu 26.04 install can ship **ROCm/HIP 7.1**. That is not the
  multi-GPU pin below.

## Ubuntu quick install (ROCm 7.14.0)

`rocminfo` needs two pieces: the **amdgpu kernel driver**, then the ROCm userspace package.
`amdrocm7.14-gfx1030` is only the userspace package. The
[7.14.0 install guide](https://rocm.docs.amd.com/en/docs-7.14.0/install/rocm.html) says Radeon
(and Instinct) hosts install the AMD GPU driver as its own step, and it points that step at the
Instinct "Ubuntu native installation" page instead of pasting the driver apt lines. The driver
builds that matrix lists, as of 2026-09-02, run from **30.10.0 through 31.40.1**.

**Driver and userspace together.** The `amdgpu-install` script on that guide installs the driver
with ROCm. Ubuntu 22.04 / jammy is shown; noble and resolute have sibling URLs on the same page.
`--usecase=rocm --gfxversion=auto --no-dkms` is the Ryzen APU variant, which skips the driver
because those APUs keep the inbox kernel module. Do not use `--no-dkms` for a discrete W6800 or
V620.

```sh
sudo apt update
wget https://repo.radeon.com/amdgpu-install/31.40.1/ubuntu/jammy/amdgpu-install_31.40.1.314001-1_all.deb
sudo apt install ./amdgpu-install_31.40.1.314001-1_all.deb
sudo amdgpu-install --usecase=rocm,graphics --gfxversion=auto
```

**Userspace package after the driver is already installed.** Ubuntu 22.04 repo shown; 24.04 uses
`ubuntu2404`, 26.04 uses `ubuntu2604`. The inlined driver command on the 7.14.0 runfile path,
before this package, is `bash rocm-installer-7.14.0-7.run deps=install amdgpu`, then a reboot
([runfile installer](https://rocm.docs.amd.com/en/docs-7.14.0/install/rocm-runfile-installer.html),
download `rocm-installer-7.14.0-7.run`).

```sh
sudo mkdir --parents --mode=0755 /etc/apt/keyrings
wget https://repo.amd.com/rocm/packages-multi-arch/gpg/rocm.gpg -O - | \
  gpg --dearmor | sudo tee /etc/apt/keyrings/amdrocm.gpg > /dev/null
sudo tee /etc/apt/sources.list.d/rocm.list << EOF
deb [arch=amd64 signed-by=/etc/apt/keyrings/amdrocm.gpg] https://repo.amd.com/rocm/packages-multi-arch/ubuntu2204 stable main
EOF
sudo apt update
sudo apt install amdrocm7.14-gfx1030
```

There is no `sudo apt install rocm`, and the old `amdgpu-install/latest` URL plus a `6.4.60400-1`
example are not the 7.14.0 installer.

GPU access, from the same guide. Reboot after the driver install:

```sh
sudo usermod -aG render,video "$LOGNAME"
sudo reboot
```

The [`v620_toolbox` README](https://github.com/opengfx1030/v620_toolbox) notes that Secure Boot
refuses its unsigned `amdgpu` override. Sign the module or turn Secure Boot off before relying on
that patch. The stock ROCm installer is a separate package path.

## Verify the install

```sh
rocminfo                       # should list your Navi 21 card and "Name: gfx1030"
clinfo | grep -i 'Board\|gfx'  # OpenCL view
rocm-smi                       # live clocks, temps, VRAM, power
```

If `rocminfo` shows `Name: gfx1030`, you're done. If it shows `gfx1031`/`gfx1032`/etc., your card is a
smaller RDNA2 die — continue to [HSA_OVERRIDE for RDNA2 Cousins](./hsa-override.md).

## Multi-GPU: pin ROCm 7.2.0 or 7.14.0

For **more than one card**, stay on **ROCm 7.2.0** (not 7.2.1+) **or jump to 7.14.0**.
This pin is a community report, not an AMD erratum number. As of the channel notes below:
`#vllm-rdna` / `#llamacpp` report an **RCCL bug from 7.2.1 upward** (including mid-line builds such as
**7.2.4**) that shows up as soon as you leave a single GPU — tensor-parallel hangs, comm failures,
`AllReduce init failed`, or cards dropping offline. The published
[`vllm-rdna`](../vllm/running.md#image-matrix) images already sit on those two bases for that reason.

Do **not** "upgrade within 7.2.x" on a multi-GPU box. If you are already on a broken 7.2.1–7.13
userspace, rebuild or pull a **7.2.0** or **7.14.0** image rather than debugging RCCL on the
in-between releases. **Ubuntu 26.04** can ship **ROCm/HIP 7.1** (`#llamacpp` Sep 17) — treat that as
an A/B, not the multi-GPU pin. ROCm **10** / TheRock packaging is interesting for newer cards;
community llama.cpp benches on Ice Lake have run ROCm **10.0** with numbers close to 7.1 on that
host. `#vllm-rdna` (29 Oct): a fresh **Ubuntu 26.04** install can land `/opt/rocm/core-10`
(and `core-10.1`) with **no** `core-7.14` folder — do not copy a 7.14 `ROCM_HOME` from
[host venv](../vllm/host-venv.md) onto that tree. Same thread: **ROCm 10 serves** on at
least one host; the Triton wheel for that userspace is **unconfirmed**. `#vllm-rdna`
(30 Oct): maintainer called **ROCm 10 and 7.14 the same** for day-to-day serving;
another host is already serving on 10 with no issues so far. That is **not** a
reason to wipe a working 7.14 box. One **10.1** host-venv attempt failed before a
clean 7.14 retry — **Needs verify**, not a 10.1 ban. `#vllm-rdna` (16 Nov):
maintainer still **has not switched** the day-to-day vLLM box to ROCm 10
(**virtually no gain**, TunableOp redo). Community llama.cpp **did** see a ROCm
10 improvement — not a vLLM pin. Same thread: a **10.1** from-source **PP3**
serve spit **gibberish**. Day-to-day gfx1030 multi-GPU advice is still:
**prefer 7.14.0** (or 7.2.0) unless you are deliberately lab-testing 10.x.
`#vllm-rdna` (4 Dec): **10.2** is the same lab bucket. The vLLM pin stays **7.14**.

## Notes & gotchas

- **Kernel driver:** ROCm uses the `amdgpu` kernel module. The 7.14.0 matrix lists amdgpu driver
  builds `30.10.0` through `31.40.1` on the Radeon row. A newer inbox kernel can be ahead of the
  userspace you installed; the install guide's driver step is the source of truth, not a guessed
  DKMS package name.
- **Multiple GPUs / iGPU present:** if the CPU also has an RDNA2 iGPU, ROCm may enumerate it. Pin the
  discrete card with `HIP_VISIBLE_DEVICES` (see [Reference](../reference/env-vars.md)).
- **hipBLASLt:** RDNA2 has no matrix cores
  ([HIP hardware features](https://rocm.docs.amd.com/projects/HIP/en/latest/reference/hardware_features.html)).
  If a workload insists on hipBLASLt, try `TORCH_BLAS_PREFER_HIPBLASLT=0` so PyTorch stays on rocBLAS.
  `#general` / `#strata` (24–26 Nov): community still reports hipBLASLt vs rocBLAS fights on gfx1030;
  a public [`BlivionIaG/rocm-libraries` `gfx1030-unified`](https://github.com/BlivionIaG/rocm-libraries/tree/gfx1030-unified)
  branch exists for hipBLASLt + Tensile bring-up (not packaged in a Hub / org extras bake).
  vLLM **Inkling** recipes do **not** use rocBLAS on the serving path. **Both claims stand** — do
  not drop the rocBLAS workaround for PyTorch/vLLM GEMM stacks until a Hub bake ships that path.
  **Needs verify.**
