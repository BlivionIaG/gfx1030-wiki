# Supported Hardware

**What this page answers:** which cards report as `gfx1030`, which of those ROCm 7.14 actually
supports, and which other RDNA2 dies can only run gfx1030 code with an override.

`gfx1030` is the LLVM target for AMD's **Navi 21** GPU (RDNA2, codename *Sienna Cichlid*). Several
retail and workstation cards use this die and report `gfx1030`.

## Cards that natively report as `gfx1030`

| Card | Architecture | VRAM | Compute Units | ROCm 7.14.0 | Notes |
| --- | --- | --- | --- | --- | --- |
| Radeon RX 6950 XT | RDNA2 / Navi 21 | 16 GB GDDR6 | 80 | Not listed | No ECC. PCI `1002:73a5` |
| Radeon RX 6900 XT | RDNA2 / Navi 21 | 16 GB GDDR6 | 80 | Not listed | No ECC. PCI `1002:73af` or `1002:73bf` |
| Radeon RX 6800 XT | RDNA2 / Navi 21 | 16 GB GDDR6 | 72 | Not listed | Same CU count as V620. PCI `1002:73bf` |
| Radeon RX 6800 | RDNA2 / Navi 21 | 16 GB GDDR6 | 60 | Not listed | No ECC. PCI `1002:73bf` |
| Radeon PRO W6800 | RDNA2 / Navi 21 | 32 GB GDDR6 ECC | 60 | Listed | PCI `1002:73a3`. ECC on by default (~30 GB visible, community) |
| Radeon PRO V620 | RDNA2 / Navi 21 | 32 GB GDDR6 ECC | 72 | Listed | PCI `1002:73a1`. ECC on by default (~30 GB visible, community) |

CU counts also match the [ROCm 7.2.4 GPU architecture specifications](https://rocm.docs.amd.com/en/docs-7.2.4/reference/gpu-arch-specs.html) (V620 72, W6800 60, RX 6950 XT / 6900 XT 80, 6800 XT 72, 6800 60). The `latest` ROCm arch-spec page no longer has RDNA2 rows, so this link stays on 7.2.4. VRAM and Infinity Cache (128 MB on these Navi 21 cards) are from AMD's
[RX 6000 launch table](https://ir.amd.com/news-events/press-releases/detail/978/amd-unveils-next-generation-pc-gaming-with-amd-radeon-rx-6000-series-bringing-leadership-4k-resolution-performance-to-aaa-gaming)
(6800 / 6800 XT / 6900 XT), the
[W6800 datasheet](https://www.amd.com/content/dam/amd/en/documents/products/graphics/workstation/radeon-pro-w6800-datasheet.pdf)
(60 CUs, 32 GB, 128 MB cache), and the
[V620 product page](https://www.amd.com/en/products/accelerators/radeon-pro/amd-radeon-pro-v620.html)
(72 CUs, 32 GB, 128 MB cache, 300 W TBP). The 6950 XT is the same Navi 21 die with 80 CUs and 16 GB
([refresh specs](https://www.guru3d.com/review/msi-radeon-rx-6950-xt-gaming-x-trio-review/page-4/)).
PCI device IDs are from [pci.ids](https://pci-ids.ucw.cz/) as of 2026-12-03. The V620 reference
subsystem `1002:0e34` is the match in
[`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox); pci.ids names device `73a1` and does not
list that subsystem.

**Official ROCm support, as of the
[7.14.0 compatibility matrix](https://rocm.docs.amd.com/en/docs-7.14.0/compatibility/compatibility-matrix.html)
(2026-09-02):** the Radeon selector lists **PRO W6800 (gfx1030)** and **PRO V620 (gfx1030)** only.
RX 6950 XT / 6900 XT / 6800 XT / 6800 are the same LLVM target and are **not** in that list. AMD's
own wording: a GPU that is not listed is not officially supported. Consumer cards still show up as
`gfx1030` in `rocminfo`; treat library coverage as best-effort, not a support-matrix promise.

Pro cards hide ~2 GB behind ECC in community reports (ECC on ≈ 30 GB visible). See
[Disabling ECC](../tuning/ecc.md) if you want the full 32 GB. That 2 GB figure is community, not an
AMD capacity spec.

`#general` (Sep 15 2026): versus a **32 GB MI50** (gfx906), community first-pass on V620 was **more
prefill, less decode** — PP “almost 2×”, TG behind but **not far**. That is a **community** A/B, not
a wiki bench. Sibling notes: [wiki-gfx906](https://github.com/skyne98/wiki-gfx906).
`#general` (24–25 Nov): a **16 GB MI50** is a poor prefill host next to 32 GB gfx1030 —
**Community / Needs verify**, not a gfx1030 recipe.

`#general` (Sep 17 2026): **do not tensor-parallel a V620 with an NVIDIA card** (community example:
RTX 5090 + V620). Opposite strengths (RDNA2 has no matrix cores; the NVIDIA card has little VRAM
per dollar) — mixed decode gains were small and **prefill collapsed**. Prefer a homogeneous V620
(or W6800) box, or run the NVIDIA card **standalone**.

> **Do not flash W6800 VBIOS onto a V620.** `#general` (Sep 2026): pre-modded eBay cards and DIY flashes
> that load a **W6800** BIOS on a **V620** drop active CUs from **72 → 54**. That 54 is the reported
> result of the flash. A stock W6800 is **60** CUs
> ([datasheet](https://www.amd.com/content/dam/amd/en/documents/products/graphics/workstation/radeon-pro-w6800-datasheet.pdf)),
> not 54. `#general` (26 Dec) still pointed at that flash as the way to get Mini DP on a V620
> (about a quarter of the CUs go away); flashing the other way does not restore a W6800. Stay on
> **stock V620 BIOS**. Cooling shroud mods are fine; a BIOS swap is not a free "Pro unlock."
>
> Need OverDrive / unlocked clocks in a **passthrough VM** without flashing? Prefer the reversible
> 4-byte PowerPlay soft unlock ([`Tamalero/amd-v620-soft-unlock`](https://github.com/Tamalero/amd-v620-soft-unlock))
> over a W6800 flash — see [Power tuning → Soft unlock](../tuning/power.md#soft-unlock-passthrough-vms).

### Stock V620 VBIOS versions {#v620-vbios}

`#vllm-rdna` (9 Nov): two **stock** V620 part numbers show up in the wild and **mix** on the same
host. Identify with `rocm-smi --showvbios` (P/N) — that does not flash anything.

| VBIOS P/N | Community build | Notes |
|---|---|---|
| `113-D6030500-100` | 04/08/22, `020.001.000.071.018253` | Older stock (“500”) |
| `113-D6030600-100` | 06/05/22, `020.001.000.071.018311` | Newer stock (“600”). `amdvbflash -biosfileinfo`: **NAVI21 GLXL DC D60306 GDDR6 32GB HEADLESS**, device ID **73A1**, SSID **0E34**, SVID **1002** |

Community compared the April **500** and June **600** images: **perf tables are the same**. The
~336-byte delta is mostly CRC + RSA signature. **Do not flash** 500→600 as an “upgrade.” Only a
**newer-than-June-2022** stock image would be worth collecting. Mixed 500/600 cards: no issues
reported.

Dump a backup (still not a flash) with AMD **`amdvbflash`**:

```sh
sudo ./amdvbflash -i
sudo ./amdvbflash -s 0 /path/to/v620-backup.rom
```

A public **D60306** dump is [`baldpope/uncategorized` `amd_v620/GD25Q80C.vbios`](https://github.com/baldpope/uncategorized/tree/main/amd_v620).
Treat it as a community archive, **not** a flash target.

## AMD BC-250 (`gfx1013`)

Headless mining APU board (Cyan Skillfish). LLVM puts **`gfx1013` in GFX10.1**, not in the gfx1030
family ([AMDGPU usage](https://llvm.org/docs/AMDGPUUsage.html)). It is not Navi 21. Community ROCm
and Vulkan work exists; most of this wiki still targets Navi 21.

| Card | Architecture | VRAM | Compute Units | Notes |
| --- | --- | --- | --- | --- |
| AMD BC-250 | GFX10.1 / Cyan Skillfish (`gfx1013`) | 16 GB GDDR6 UMA | 24 enabled at stock | Not gfx1030 |

Stock is 24 CUs. How many the die has is **not** agreed: [elektricm](https://elektricm.github.io/amd-bc250-docs/hardware/specifications/) says 24 of 36; [akandr/bc250](https://github.com/akandr/bc250) and [duggasco/bc250-40cu-unlock](https://github.com/duggasco/bc250-40cu-unlock) say 24 of 40. Both agree on 16 GB shared GDDR6 and `gfx1013`. ROCm notes: [akandr/bc250-rocm](https://github.com/akandr/bc250-rocm).

LLVM's `FeatureISAVersion10_1_3` (what `gfx1013` uses at [llvm-project `bdd81f3`](https://github.com/llvm/llvm-project/blob/bdd81f3f92f4c3cdc67bd3d593c9f8c9815f2b08/llvm/lib/Target/AMDGPU/GCNProcessors.td)) does not include `FeatureDot1Insts` / `FeatureDot2Insts` / `FeatureDot5Insts` / `FeatureDot6Insts` / `FeatureDot7Insts` / `FeatureDot10Insts`. Those bits are on `gfx1030` (`FeatureISAVersion10_3_0`). An `fdot2` or `sdot4` kernel from this wiki will not run on a BC-250, with or without `HSA_OVERRIDE_GFX_VERSION`.

## RDNA2 relatives that can run gfx1030 code

The rest of the RDNA2 line uses a different LLVM target but shares the same ISA family. They are **not**
on the official support matrix, but in practice they run gfx1030 kernels once you set
`HSA_OVERRIDE_GFX_VERSION=10.3.0` (see [HSA_OVERRIDE for RDNA2 Cousins](./hsa-override.md)).

| Card | LLVM target | Die |
| --- | --- | --- |
| RX 6750 XT / 6700 XT / 6700 | `gfx1031` | Navi 22 |
| RX 6650 XT / 6600 XT / 6600 | `gfx1032` | Navi 23 |
| RX 6500 XT / 6400 | `gfx1034` | Navi 24 |
| Ryzen 6000 / Ryzen 7000 desktop iGPU (RDNA2) | `gfx1035` / `gfx1036` | Rembrandt / Raphael (Wikipedia) |

LLVM lists `gfx1035` and `gfx1036` and leaves the product column **TBA**
([AMDGPU usage](https://llvm.org/docs/AMDGPUUsage.html)). Rembrandt and Raphael are the Wikipedia
names for those iGPUs, not an AMD product table. Both targets use the same
`FeatureISAVersion10_3_0` feature set as `gfx1030`
([`GCNProcessors.td` `bdd81f3`](https://github.com/llvm/llvm-project/blob/bdd81f3f92f4c3cdc67bd3d593c9f8c9815f2b08/llvm/lib/Target/AMDGPU/GCNProcessors.td)).

Ryzen 7040-class **Radeon 780M** is RDNA3 **`gfx1103`**. The [ROCm 7.2.4 APU table](https://rocm.docs.amd.com/en/docs-7.2.4/reference/gpu-arch-specs.html) lists the Ryzen 7 7840U's Radeon 780M as `gfx1103`. Do not point the gfx1030 override at it. `gfx1033` is also in that LLVM GFX10.3 list (product name TBA). There is no `gfx1037` target in that table.

## Architecture highlights (Navi 21)

Sources: the [RDNA2 ISA](https://docs.amd.com/api/khub/documents/Et~wpu9g~Ffl7d9q0QZ~Og/content)
(30 Nov 2020; hardware is primarily wave32, and wave64 is two passes) and the
[HIP hardware-features table](https://rocm.docs.amd.com/projects/HIP/en/latest/reference/hardware_features.html)
(RDNA2: wavefront 32, FP16 yes, BF16 no, matrix cores no).

- **Wave32.** RDNA2's native wavefront is 32. GCN's is 64. The ISA still allows wave64 by issuing
  the instruction twice.
- **Infinity Cache, 128 MB** on Navi 21 (RX 6800 / 6800 XT / 6900 XT launch table, W6800 datasheet,
  V620 product page). AMD describes it as on-die cache that cuts latency versus using the GDDR6 bus
  for every reuse.
- **No matrix cores and no WMMA.** HIP marks matrix cores absent on RDNA2 and on RDNA3. WMMA
  instructions arrive in the RDNA3 ISA (`gfx11xx`), including BF16 WMMA. The RDNA3 ISA encodes
  WMMA as VOP3P and says those instructions use the DOT instructions internally, which is why the
  HIP table can list WMMA-capable RDNA3 and still say "no matrix cores." On RDNA2, matrix math
  uses the vector ALUs. `FeatureISAVersion10_3_0` has the packed-dot bits and no WMMA bit
  ([`GCNFeatures.td` `bdd81f3`](https://github.com/llvm/llvm-project/blob/bdd81f3f92f4c3cdc67bd3d593c9f8c9815f2b08/llvm/lib/Target/AMDGPU/GCNFeatures.td)).
- **FP16 is a hardware feature. BF16 is not** (same HIP table). Prefer `float16` on hot paths.
  `#general` (Sep 28 2026): **ComfyUI / image-video** workflows often default
  to **bf16**. On V620 that path is HIP-emulated, so those pipelines are a poor fit — pick **fp16 /
  int8** workflows, or use a card with native bf16. Community also called video generation a
  CUDA-world problem, not a V620 win. `#radiance` (11 Dec): the gfx1030 Radiance fork now has
  experimental image/TTS kernels — not ComfyUI, not vLLM — [Radiance](../radiance.md). `#general` (20 Nov): **music gen** is a narrower
  exception — public [`franktheglock/yue2-rocm-v620`](https://github.com/franktheglock/yue2-rocm-v620)
  is a gfx1030 HIP runtime for YuE2-3B (native **FP16** NAR + W4A16/W8A16 GEMV, not vLLM).
  Community: **~4× realtime** on **1× V620**. Author README: **120 s** 48 kHz stereo in
  **~25 s**. `#general` (21–22 Nov): an early clone hit **`hipErrorIllegalAddress`**;
  the public repo then landed HIP fixes — **pull latest** before filing a
  gfx1030 bug. `#music-generation` (23 Nov): HEAD also has **From Audio**
  analysis (style / cover / lyrics) and an **instrumental LoRA** mode.
  **Needs verify.** Not an LLM recipe — [resources](../meta/resources.md).
  `#general` (30 Oct): **training** on V620 is the same constraint — prefer **FP32** (or a
  native-bf16 card); community bf16-emulation tests had drawbacks.

### Memory hierarchy

Where a load comes from on a V620, and which level is private, per WGP, per shader array, or
shared by the whole GPU.

```mermaid
flowchart TB
  subgraph WGP["One WGP: 2 CUs, 4 SIMD32 (V620: 72 CU = 36 WGP)"]
    direction TB
    REG["Registers per SIMD32<br/>VGPR: 1024 x 32 lanes x 4 B = 128 KiB (derived)<br/>WGP total 512 KiB<br/>max 256 VGPR per wave, SGPR not an occupancy limiter"]
    LDS["LDS 128 KiB per WGP<br/>64 banks x 512 x 4 B<br/>max 64 KiB per workgroup"]
    L0["Vector L0 16 KiB per CU (x2)"]
    SQC["Scalar K$ 16 KiB + I$ 32 KiB<br/>shared by the 2 CUs"]
  end
  GL1["GL1 128 KiB per shader array<br/>shared by 10 CUs on full Navi 21"]
  L2["L2 4 MiB, whole GPU"]
  IC["Infinity Cache 128 MiB (L3), whole GPU"]
  VRAM["GDDR6 32 GB, 256-bit, 512 GB/s"]
  PCIE["PCIe 4.0 x16 to host<br/>16 GT/s x 16 lanes, about 31.5 GB/s per direction (derived)"]
  PEER["Peer V620s<br/>P2P DMA through a root complex or PCIe switch"]
  REG --> L0
  REG <--> LDS
  REG --> SQC
  L0 --> GL1
  SQC --> GL1
  GL1 --> L2
  L2 --> IC
  IC --> VRAM
  L2 <--> PCIE
  PCIE <--> PEER
```

Sources. VGPR file **512 KiB** and the other cache sizes are the V620 row of the
[ROCm 7.2.4 architecture table](https://rocm.docs.amd.com/en/docs-7.2.4/reference/gpu-arch-specs.html)
(LDS 128 KiB, Infinity Cache 128 MiB, L2 4 MiB, GL1 128 KiB, L0 vector 16 KiB, L0 scalar 16 KiB,
L0 instruction 32 KiB). The 128 KiB per SIMD32 is 1024 × 32 × 4 bytes, and four SIMD32s make the
512 KiB file. LDS size, 64 banks × 512 × 4 bytes, and the **64 KiB per workgroup** cap are
[RDNA2 ISA §2.3](https://docs.amd.com/api/khub/documents/Et~wpu9g~Ffl7d9q0QZ~Og/content) (30 Nov 2020)
and [llvm `AMDGPUSubtarget.h` `bdd81f3`](https://github.com/llvm/llvm-project/blob/bdd81f3f92f4c3cdc67bd3d593c9f8c9815f2b08/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.h)
("in WGP mode this is limited to 64k even though the WGP has 128k"). The same sizes are in
[`kfd_crat.c` `sienna_cichlid_cache_info`](https://github.com/torvalds/linux/blob/007722b8211f7b34fdf21b1e6a9c32497633ea29/drivers/gpu/drm/amd/amdkfd/kfd_crat.c)
(TCP L0 16 KB per CU, scalar I$ 32 KB per 2 CU, scalar K$ 16 KB per 2 CU, GL1 128 KB per 10 CU,
L2 4096 KB, L3 128 MB). GDDR6, 256-bit, 512 GB/s, and PCIe 4.0 x16 are the
[V620 product page](https://www.amd.com/en/products/accelerators/radeon-pro/amd-radeon-pro-v620.html).
The PCIe per-direction figure is 16 GT/s × 16 lanes × 128/130 ÷ 8 ≈ 31.5 GB/s. ECC-on visible VRAM
is a measurement: lunnova's W6800 is about 30 GB with ECC on. The same "~30 GB" figure for a V620
is a community report, not that product page. How 72 active CUs map onto shader arrays is not in
the KFD table, which gives 10 CUs per array for a full Navi 21.

### WGP and LDS

What a WGP is, and what CU mode changes for LDS. The 64 KiB workgroup cap is the limit cited from
[vLLM troubleshooting](../troubleshooting/vllm.md).

```mermaid
flowchart LR
  subgraph WGPBOX["WGP (HIP default: WGP mode, wave32)"]
    direction TB
    subgraph CU0["CU 0"]
      direction TB
      S0["SIMD32 #0"]
      S1["SIMD32 #1"]
      L00["Vector L0 16 KiB"]
    end
    subgraph CU1["CU 1"]
      direction TB
      S2["SIMD32 #2"]
      S3["SIMD32 #3"]
      L01["Vector L0 16 KiB"]
    end
    LDSW["Shared LDS 128 KiB<br/>64 banks x 4 B"]
    SQ["Shared scalar K$ + I$"]
  end
  CU0 <--> LDSW
  CU1 <--> LDSW
  CU0 --- SQ
  CU1 --- SQ
  WGPBOX --> MODE{"Compile mode"}
  MODE -->|"default (no -mcumode)"| WGPM["WGP mode<br/>LDS is one contiguous 128 KiB<br/>a workgroup's waves can use all 4 SIMD32s<br/>each workgroup still capped at 64 KiB LDS"]
  MODE -->|"-mcumode"| CUM["CU mode<br/>LDS split into two 64 KiB halves<br/>all waves of a workgroup stay on one CU (2 SIMD32s)"]
  WGPM --> HIPC["HIP multiProcessorCount = WGP count<br/>V620: 72 CU / 2 = 36 (derived, not read on a card)"]
```

Sources. A CU is two SIMD32s and a WGP is two CUs
([RDNA2 ISA §1 and §10.3](https://docs.amd.com/api/khub/documents/Et~wpu9g~Ffl7d9q0QZ~Og/content)).
128 KiB LDS, 64 banks, and 64 KiB per workgroup are ISA §2.3 and the LLVM comment above. Vector L0
is the KFD `sienna_cichlid_cache_info` entry. `36` is 72 ÷ 2. It has not been read from
`multiProcessorCount` on a V620.

## How to check your GPU target

```sh
rocminfo | grep -i 'gfx\|Name'
# or, more directly:
rocminfo | grep -m1 -o 'gfx[0-9]*'
```

If the output shows `gfx1030`, everything in this wiki applies directly. If it shows `gfx1031`,
`gfx1032`, etc., head to [HSA_OVERRIDE for RDNA2 Cousins](./hsa-override.md) first.

## Host firmware (large BAR / no POST)

4× V620 behind a PLX switch can fail to **POST** on older workstation BIOS (community: Dell
Precision T5820 / T7820 / T7920) even when the same kit boots on a modern desktop board. That is
firmware MMIO High / SR-IOV work — see [Host firmware](./host-firmware.md) — not a ROCm bug.
`#general` (3 Nov): a **Dell PowerEdge R730** never left **Enumerating PCIe devices** with a
V620 installed (BIOS A/B did not help). Same thread: a **SuperMicro SYS-2028GR** then POSTed
— **Needs verify**, not a recipe. `#general` (5 Nov): SYS-2028GR **cannot boot from NVMe**;
put `/boot` on **SATA**. `#general` (31 Dec / **2 Jan 2027**): a **14G PowerEdge R540** + **PEX88096**
**enumerated two** V620s after **SR-IOV off** and **MMIO Base 256 GB / 512 GB**, then
the reporter **retracted** it (root-port MMIO window still too small; VFs still mapped)
— [R540](./host-firmware.md#dell-poweredge-r540). **Not a recipe.**

## EPYC LRDIMM SKUs (community) {#epyc-lrdimm}

`#general` (2 Nov): on a Gigabyte **MZ32-AR0**, two Samsung LRDIMM SKUs that look like
the same family did **not** mix. **`M386A4G40DM0-CPB0Q`** (IDT register/buffer)
trained; **`M386A4G40DM0-CPB2Q`** (Montage buffer) never showed up. BIOS bumps
(latest Rev1 Rome+Naples, latest Rev3 Rome+Milan) did not help. Community rule of
thumb: older **quad-bank LRDIMMs** were validated on **Intel**; **EPYC** more
often wants **3DS / TSV** modules from **128 GB** up. Check the board **QVL**
and the buffer vendor on the label — do not assume a same-prefix Samsung SKU
is a drop-in. **Needs verify** on other EPYC boards.
