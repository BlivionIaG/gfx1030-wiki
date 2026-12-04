# HSA_OVERRIDE for RDNA2 Cousins

**What this page answers:** when a smaller RDNA2 GPU should pretend to be gfx1030, and when that
override is the wrong tool.

Only **Navi 21** cards report as `gfx1030`. The smaller RDNA2 dies use different LLVM targets
([LLVM AMDGPU processors](https://llvm.org/docs/AMDGPUUsage.html),
[RDNA chip table](https://en.wikipedia.org/wiki/RDNA_(microarchitecture))):

| Card family | LLVM target | Die |
| --- | --- | --- |
| RX 6700 XT / 6750 XT / 6700 | `gfx1031` | Navi 22 |
| RX 6600 / 6600 XT / 6650 XT | `gfx1032` | Navi 23 |
| RX 6500 XT / 6400 | `gfx1034` | Navi 24 |
| Ryzen 6000 iGPU / Ryzen 7000 desktop iGPU | `gfx1035` / `gfx1036` | Rembrandt / Raphael (Wikipedia) |

LLVM's product column for `gfx1035` and `gfx1036` is **TBA**. Rembrandt and Raphael are Wikipedia
names. Ryzen 7 7840U's **Radeon 780M** is RDNA3 **`gfx1103`** in the
[ROCm 7.2.4 APU table](https://rocm.docs.amd.com/en/docs-7.2.4/reference/gpu-arch-specs.html).
`HSA_OVERRIDE_GFX_VERSION=10.3.0` does not apply to `gfx1103`.

Many ROCm libraries only ship precompiled kernels for a subset of targets. Because every RDNA2 card
shares the same instruction set family, you can tell ROCm to treat your card as gfx1030 and reuse the
gfx1030 kernels.

## The override

```sh
export HSA_OVERRIDE_GFX_VERSION=10.3.0
```

`10.3.0` maps to `gfx1030`. Set it in the shell (or systemd unit / container env) **before** launching
any HIP/ROCm program:

```sh
HSA_OVERRIDE_GFX_VERSION=10.3.0 python my_inference_script.py
```

To make it permanent for your user:

```sh
echo 'export HSA_OVERRIDE_GFX_VERSION=10.3.0' >> ~/.bashrc
```

## Why this works (and its limits)

`gfx1030` through `gfx1036` all instantiate `FeatureISAVersion10_3_0` in
[`GCNProcessors.td` `bdd81f3`](https://github.com/llvm/llvm-project/blob/bdd81f3f92f4c3cdc67bd3d593c9f8c9815f2b08/llvm/lib/Target/AMDGPU/GCNProcessors.td),
so the compiler emits the same instruction family for each of them. `10.3.0` is the Linux workaround
ROCm engineers have pointed gfx1031 (and the other gfx103x dies they
named) at when a library only shipped gfx1030 code objects
([ROCm#2353](https://github.com/ROCm/ROCm/issues/2353),
[rocBLAS#1251](https://github.com/ROCm/rocBLAS/pull/1251)). A later TheRock change added the missing
gfx103x targets and checked gfx1030 kernels on gfx1031 and gfx1036 with this variable
([TheRock#1629](https://github.com/ROCm/TheRock/pull/1629)). It does not work on Windows
([ROCm#2654](https://github.com/ROCm/ROCm/issues/2654), cited from llama.cpp's build notes).

- It is still a **workaround**. Those threads do not claim AMD validates every ML op on every die.
- rocBLAS / Tensile kernels tuned for Navi 21's CU count and cache can run and still be a poor fit
  on a smaller die. The rocBLAS#1251 comments show some shapes matching and some not.

## Building instead of overriding

If you compile a library yourself, prefer building for your **real** target so you get correctly-tuned
kernels, e.g.:

```sh
# Build for multiple RDNA2 targets at once
export PYTORCH_ROCM_ARCH="gfx1030;gfx1031;gfx1032"
# or for a single card
export AMDGPU_TARGETS=gfx1032
```

For llama.cpp:

```sh
cmake -B build -DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1030 -DCMAKE_BUILD_TYPE=Release
```

## Verifying it took effect

```sh
HSA_OVERRIDE_GFX_VERSION=10.3.0 python -c \
  "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

If PyTorch previously errored with `"no kernel image is available for execution on the device"` and now
prints `True`, the override is working.
