# General troubleshooting

**What this page answers:** the failures that show up before a vLLM or llama.cpp recipe is the
right place to look — ROCm not seeing the card, the wrong arch, hipBLASLt, BF16, cooling, and
cards that disappear under load.

## `torch.cuda.is_available()` returns `False`

1. Confirm ROCm sees the card: `rocminfo | grep -m1 -o 'gfx[0-9]*'`.
2. Confirm you installed the **ROCm** build of PyTorch (`torch.__version__` should end in `+rocmX.Y`).
3. Make sure your user is in the `render` and `video` groups: `groups | grep -E 'render|video'`.
   If not: `sudo usermod -aG render,video "$LOGNAME"` and re-login.

## `"no kernel image is available for execution on the device"`

Set the override:

```sh
export HSA_OVERRIDE_GFX_VERSION=10.3.0
```

See [HSA_OVERRIDE](../setup/hsa-override.md). If building from source, use `PYTORCH_ROCM_ARCH` /
`AMDGPU_TARGETS` for your real target.

## `hipErrorNoBinaryForGpu` / `Memory access fault`

- Usually wrong/missing arch — apply the override or rebuild.
- Can also mean OOM; check `rocm-smi` and reduce batch size / context.

## hipBLASLt errors

```sh
export TORCH_BLAS_PREFER_HIPBLASLT=0
```

`#general` / `#strata` (24–26 Nov): community still hits hipBLASLt vs rocBLAS
mismatches on gfx1030. A public [`BlivionIaG/rocm-libraries` `gfx1030-unified`](https://github.com/BlivionIaG/rocm-libraries/tree/gfx1030-unified)
branch exists for hipBLASLt + Tensile bring-up — **Needs verify**, not a
replacement for the rocBLAS workaround above. vLLM Inkling recipes skip rocBLAS
on the serving path. See [Installing ROCm](../setup/installing-rocm.md).

## gfx1030 compute queues stall (MEC idle, HQDs pending) {#hsa-enable-sdma}

Public [ROCm/TheRock#9306](https://github.com/ROCm/TheRock/issues/9306) (open): on **2× V620**, a
pipelined LLM decode can leave **HQDs active with pending AQL packets** while the **MEC pipes are
idle**, with **no waves and no dmesg fault**. `#strata` (31 Dec 2026) pointed at that issue and
reported **`HSA_ENABLE_SDMA=0` also unblocks** the hang.

```sh
export HSA_ENABLE_SDMA=0
```

Issue comments also A/B **`GPU_MAX_HW_QUEUES`** (keep the HWS runlist from oversubscribing gfx1030’s
**8** compute HQDs) and treat SDMA-off as one workaround, not a root-cause fix. This is the same
KFD oversubscribe class as [Radiance HWS queues](../radiance.md#hws-queues). **Community / Needs
verify** on vLLM and Radiance — do not add it to a day-to-day recipe until you reproduce the stall.

## BF16 is extremely slow

Force **FP16** everywhere (`--dtype float16` in vLLM, `dtype=torch.float16` in PyTorch). See
[Environment variables](../reference/env-vars.md). `#general` (Sep 28): **ComfyUI** image/video
graphs that default to bf16 are a poor V620 fit for the same reason — prefer fp16 / int8
workflows ([hardware](../setup/hardware.md)).

## The iGPU is being selected instead of my discrete card

```sh
export HIP_VISIBLE_DEVICES=0     # index of your discrete GPU in `rocminfo`
```

## First diffusion / MIOpen run is very slow

MIOpen compiles kernels on first use in `~/.cache/miopen`. Later runs are fast.

## Secure Boot blocks an unsigned amdgpu module

[`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox) documents this for its out-of-tree
`amdgpu` override: Secure Boot refuses the unsigned module. Sign it (`mokutil`) or disable Secure
Boot, then rebuild the initramfs the way that README says. This is the toolbox module, not a
separate ROCm 7.14 signing guide.

## CPU governor hurts host-resident models

Symptom: Flash-Next (or any model with large **CPU-side** tables / offload) has weak prefill; VRAM-only
27B is fine.

On Intel `intel_pstate`, default `powersave` still boosts but **ramps lazily**. Bursty host work
(n-gram hash + gather from a multi-GB host table) finishes before the governor reacts. Community:
`performance` improved Flash-Next PP ~33% on a ~6k prompt; GPU-bound Qwen3.8-27B unchanged; idle
clocks still drop.

```sh
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

Persist with a systemd oneshot if needed (resets on reboot). Skip this if every tensor stays in VRAM.

## Unsupported AMD GPU in the box "steals" ROCm

Symptom: env overrides look correct, but ROCm / vLLM acts as if only an old unsupported AMDGPU exists
(e.g. Polaris / WX4100) and ignores the V620s — or `rocminfo` crashes with topology errors about an
unsupported KFD node.

`#general` / `#llamacpp`: some ROCm code paths **punt the entire stack** when they see an unsupported
AMD device, instead of skipping that one card. `ROCR_VISIBLE_DEVICES` alone is **unreliable** for this
on mixed hosts.

Workarounds (pick one):

1. **Unbind** the display/legacy card from `amdgpu` after boot (keep it for POST / recovery, but out of
   the compute topology).
2. Use a **non-amdgpu** display GPU (old NVIDIA / Intel / Terascale HD that never binds `amdgpu`) or
   run the host **headless**.
3. Hide devices carefully with `HIP_VISIBLE_DEVICES` / `ROCR_VISIBLE_DEVICES` and re-check `rocminfo`
   still enumerates every V620.

Docker device passthrough of only the V620 does **not** always isolate an unsupported host GPU from
HSA topology init — VM passthrough or unbind is the reliable fix when mixed AMD cards fight ROCm.

## Overheating / thermal paste on V620 {#v620-thermals}

`#general`: V620s are passive server cards — airflow matters more than most desktop GPUs.

| Report | Notes |
|---|---|
| Stock pads | Some hosts call factory **graphene / graphite** pads high quality; a bad repaste can **worsen** temps |
| Batch heating | Community reports of cards that overheat or fail to init under ROCm after long load — test new cards under load for a long stretch; OS may still list an AMD GPU while `rocm-smi` does not |
| Temps | Rough community ballpark: ~**86 °C** at full load can be “OK”; **94–96 °C** is high (often stress / curve tuning) — improve airflow / power cap first |
| Cooling | Cap at **180 W** (or lower); single-fan / weak blower setups struggle at stock **250 W** |
| Unducted case 120 mm | `#general` (Sep 13 2026): loud **5000 rpm** 120 mm fans and **no ducts** still hit ~**95 °C** at a **120 W** cap. A **blower / ducted** shroud on the card immediately dropped temps enough to hold **180 W**. |
| Ducted 120 mm (push) | Community dual-V620: Arctic **P12 Pro** through a duct, ~**62–70 °C** at **175 W** depending on ambient. Needs **static pressure**; air bypasses the heatsink if you leave a gap. `#general` (Sep 27): public [120 mm → fanless GPU ducts](https://makerworld.com/en/models/3184181-custom-fan-ducts-120mm-fans-to-fanless-gpus). |
| 80 mm high-static (4-card) | `#other` (Sep 28): four **80 mm ~7k** fans at **50–60%** PWM held ~**60 °C** on **4× 180 W** vLLM (community). Two fans may be enough on that chassis. |
| 40 mm axial on the card | Works but is a **high-pitched screamer**. Prefer a **blower-style** mount (example: [Thingiverse 7153218](https://www.thingiverse.com/thing:7153218)) for compactness vs noise. `#general` (28 Dec): another blower path is [Printables 1907717](https://www.printables.com/model/1907717-amd-v620-blower-cooler-mod) (**BFB0712HF**). `#general` (29 Dec): [Thingiverse 7395267](https://www.thingiverse.com/thing:7395267) is an **80 mm** shroud across **two** V620s. **Community.** |
| Unused on-card fan pads | `#general` (Oct 7): the V620 PCB has an unused **4-pad** fan footprint on the back. Community: **do not** wire it as a PWM header — current firmware would run the fan at **100%** with no curve, and one teardown could not use it as PWM. Prefer an **external** blower / hub (rows above). |
| 9733 blower (4U last slot) | `#general` (Oct 4–6 2026): [Thingiverse 7296707](https://www.thingiverse.com/thing:7296707) mounts a **9733** blower on V620 with intake toward the CPU so the last 4U slot does not suck the case wall. Fan rating cited **~2.94 A / 12 V**. **Molex-only** power runs the fan at **100%** (no curve). Community: **loud at 100%** when a cheap PWM box **pulses full/off** instead of true PWM. One report that **one Molex** can feed **four** — **Needs verify**. `#motherboard` (30 Nov): an **HP Z4 G4** with that 9733 adapter on the lower V620 hit **high 80s °C**; community advice was a curve that ramps **above 70 °C**. Same thread: **EFH-08E12W-JP01** at **100% / 250 W** ~**86 °C**, **180 W** about **10 °C** cooler. **Community**. |
| EFH-08E12W + PWM hub | `#general` (Oct 4): quieter idle path than a 9733-at-100% is **EFH-08E12W-JP01** on [Thingiverse 7153218](https://www.thingiverse.com/thing:7153218) plus a real PWM hub (example: Arctic **ACFAN00351A**) and a software curve ([CoolerControl](https://docs.coolercontrol.org/)). |
| SUNON 9733 + SATA PWM hub | `#general` (Oct 6): community quieter swap from the stock-loud **2.94 A** 9733 is **SUNON PF97331B1-B00U-S99** (12 V, **~19.2 W**, 4-wire 97 mm). Power / PWM through a SATA-fed hub such as [SilverStone CPF04](https://www.silverstonetek.com/en/product/info/accessories/cpf04/) (one header → up to eight fans) plus a **BIOS or software fan curve**. Molex on the old 9733 stays 100%. `#general` (2 Jan 2027): that fan is **~1.6 A** — **do not** power it from a motherboard fan header (typically **1 A**). Use the SATA-fed hub; the motherboard header is for PWM **control** only. |
| Back-of-die heat / stacked cards | `#motherboard` (1 Jan 2027): V620s dump a lot of heat from the **back of the die**. Do not park two cards with no gap unless you have strong fans or a cold room. **Community.** |
| Linux temp sensors | `#general` (2 Jan 2027): each V620 reports **edge**, **junction**, and **mem** (GDDR6) through the amdgpu sysfs / `gpu_metrics` path. Junction is the hottest on-die reading. Do not paste PCI BDFs. **Community.** |
| Do not seal IO-bracket vents onto a PLX | `#homelab` (30 Dec): taping the **small vent holes on the V620 PCIe IO bracket** (the ones that do **not** feed the GPU heatsink) to force air through the card **starved a PEX88096** until it thermal-cycled. Leave those bracket holes open, or duct the switch on purpose. **Community.** |

PCB photos for cooler compatibility: community link
[Linus Tech Tips V620 thread](https://linustechtips.com/topic/1588645-radeon-pro-v620-but-tencent-edition-meeting-issues-with-everything/).
W6800 waterblocks are **not** a guaranteed fit.

## Single V620 drops or looks dead under load {#v620-pci-drop}

`#vllm-rdna` (1–2 Dec): a card that **vanishes** or **PCI-locks** during load is
not always a dead GPU.

1. Test **that one card alone** with solid cooling — overheat can drop the link
   ([thermals](#v620-thermals)).
2. Check **PSU / 8-pin** — a supply that stops feeding PCIe power lanes looks
   like a dead card ([power](../tuning/power.md#slot-power-and-psu-transients)).
3. If **several** cards share a rail or a TP8 world, see
   [IOMMU / PSU-group drop](#iommu-psu-group-drop).

A **16 GB** RX 6800 XT / 6900 XT can stand in for one missing V620 on a 4-card
box, but you lose the **32 GB** that is the V620’s point —
[hardware](../setup/hardware.md).

`#radiance` (15 Dec): one multi-card host that **lost GPUs** under load even at a
**150 W** cap recovered after **capping SCLK around 2200 MHz**. **Community /
Needs verify** — not a toolbox default. Still check cooling and 8-pin first.

## Navi 21 GPU reset: warm reboot is not enough {#navi21-gpu-reset}

`#welp` (16 Dec), **W6800** (same gfx1030 class as V620) in a Proxmox LXC
passthrough: the card **locked mid-inference**, then after warm reboots `amdgpu`
still bound but **`renderD*` did not come back**.

Leading kernel lines (redact PCI BDFs before you paste logs):

- `Runlist is getting oversubscribed due to too many queues. Expect reduced ROCm performance.`
  (hours before the drop)
- `qcm fence wait loop timeout expired`
- `The cp might be in an unrecoverable state due to an unsuccessful queues preemption`
- `Failed to quiesce KFD`
- `GPU reset begin`
- After a **warm** reboot: `ring kiq_* test failed`, `KCQ enable failed`,
  `hw_init of IP block <gfx_v10_0> failed`

Navi 21 often does **not** fully reset without cutting **slot power**. A warm
reboot leaves the card in the post-reset state.

1. **Cold power cycle:** shut down, switch the PSU off or unplug for **30–60 s**,
   press the power button once to drain, then boot.
2. After that boot, `journalctl -k -b 0 | grep -i amdgpu` should show a clean
   KIQ/KCQ init. If `renderD*` is still missing, the reset did not take.
3. Check ECC / RAS counters on Pro cards (`MEM ECC is active` is normal on
   W6800 / V620): `/sys/class/drm/card*/device/ras/umc_err_count` and
   `gpu_vram_bad_pages`.
4. Confirm the PCIe link came back at the expected generation (a x16 4.0 card
   sitting at 8.0 GT/s is a lead, not a diagnosis).
5. This thread was **unresolved** when logged — **Needs verify.** Do not treat
   it as a dead-GPU verdict. Related: [single-card PCI drop](#v620-pci-drop).

`#welp` (16–17 Dec) follow-up, still **unresolved**:

- Reseating the same slot can restore `renderD*` for a few boots; the next ROCm
  touch from an LXC can hang the host again.
- After adding `amdgpu.*` power-management flags, one host went to a **two-stage**
  cycle (GPU init hangs the box, then the next boot is the familiar KIQ/KCQ fail).
  That is a lead, not a flag recipe.
- Community topology: pass Navi 21 cards into a **VM** (ROCm + drivers in the
  guest, Docker / llama.cpp **inside** that VM) instead of LXC device passthrough.
  LXC shares the host kernel. **Community / Needs verify.**

A different gfx1030 failure with the same KFD “too many queues” warning is
Radiance opening an eighth AQL queue — idle `gpu_busy_percent` ~99%, card still
up. That is [Radiance HWS queues](../radiance.md#hws-queues), not this reset.

## IOMMU faults then a PSU group of cards disappears {#iommu-psu-group-drop}

`#general` (31 Oct): on an **8× V620** host, a **TP8** request or sometimes
**model load** logged **IOMMU page faults**, then **fatal PCIe** errors, then
**six** cards vanished from the OS. Those six shared **auxiliary power from a
1500 W server PSU through a breakout board**. The two cards powered entirely
from a **workstation PSU** stayed. The first GPU to report the IOMMU fault was
**not** always the same card, and was **not** necessarily the problem card.

Same thread later (31 Oct): after **adding GPUs** into a **passthrough VM**,
**ACS Request Redirect** and **Relaxed Ordering** flipped **on**. Restoring
those controls stopped the IOMMU faults and the disappearing-card group.
**PP2/TP4** then ran; **TP8** still failed after the ACS fix. Mixed PSU /
breakout remains a risk, not a wiki default. **Needs verify** on a second host.

`#general` (2 Nov): same class of **8× V620** host, **vLLM TP8** still logged
**IOMMU faults** and the cards vanished — during **load**, mid-**inference**,
or after decode had already started. **llama.cpp TP8** on that host did **not**
drop cards and ran at **~99%** of the power cap. **PP2/TP4** in vLLM still
worked. That A/B makes a simple PSU trip less likely for the remaining TP8
fail (llama.cpp was already at full draw). Community guess: a vLLM / ROCm
kernel writing **outside its DMA buffer**. Unresolved — **Needs verify.** Prefer
**PP2/TP4** (or llama.cpp TP8) until a second host reproduces.

A/B before blaming the fork or ripping every cable:

1. Re-read ACS **inside the guest** (and on the host) after you add or
   passthrough cards — [ACS bits](../tuning/p2p.md#acs-bits). Request Redirect
   (bit 2) is the principal P2P obstacle; community also saw Relaxed Ordering
   flip (Device Control, not an ACS bit).
2. Confirm **dual 8-pin** on every card in the disappearing group — [power](../tuning/power.md#slot-power-and-psu-transients).
3. Read `dmesg` for IOMMU / AER / fatal PCIe around the drop.
4. Cap TDP and retry TP8 vs a smaller world size (PP2/TP4 was the working split here).
5. A/B **llama.cpp TP8** vs **vLLM TP8** on the same host. If only vLLM drops
   cards at full draw, treat it as a **vLLM / DMA** lead, not “buy a bigger PSU.”
6. Do **not** treat a mixed PSU / breakout layout as a wiki default.
7. On chassis **breakout boards**, balance cards across **strips** (one
   overloaded rail can look like a PSU trip). `#general` (10–11 Nov): an
   Octominer-class load-share still wobbled on **750 W** units; **1200 W HP
   server PSUs** then held even at **150 W** — [power](../tuning/power.md#slot-power-and-psu-transients).

`#general` (4–5 Nov): a **second** 8× class of host (dual **PLX88096**, community
**Tyan S8030**, **~128 GB** DRAM, multi server-PSU / breakout) still could not
keep **vLLM TP8** or **TP=4,PP=2** up while hunting the same drop:

- **MTP=2** vs **MTP=0:** MTP=2 triggered an **instant reset** in the **521–933 W**
  GPU-power band while MTP=0 **sustained ~951 W** across several ladders —
  treat as **PSU OCP / di/dt transient**, not “the average wattage is fine.”
  Caps do not always catch spikes — [power](../tuning/power.md#slot-power-and-psu-transients).
- **120 V** multi-PSU: community used **add2PSU** / a chassis **breakout** and
  preferred **same ground / same wall circuit** where possible. Reseat the
  breakout if TP8 only fails after you move cables.
- **Cross-switch hop:** `NCCL_P2P_LEVEL=pix` is **intra-switch** P2P. Dual-PLX
  **TP8** or **PP across the two switches** still forced host-staged traffic
  (community: KFD **userptr restore** storm). Prefer TP **inside** one switch —
  [PLX](../tuning/p2p.md#plx--pcie-switches).
- **Vision on** crashed TP8; **`--language-model-only`** then stayed up —
  [vision + TP8](./vllm-flash-next.md#flash-next-vision-tp8).
- **`PLE=int4` in RAM** on ~128 GB blocked TP8 / PP2; **`PLE=int4-disk`** was
  the fit — [PLE disk](./vllm-flash-next.md#flash-next-8x-ple-disk).

`#vllm-rdna` (6–7 Nov) on the same dual-PLX class:

- **Per-switch PSU:** two **Seasonic PX1600** — motherboard on one; each
  switch + its GPUs on its own PSU; **175 W** cap (250 W had been OK with
  one PSU and **no** switch) — [power](../tuning/power.md#slot-power-and-psu-transients).
- **BMC often silent:** a hang can look like an **OS freeze** with **no**
  PCIe SERR / crash log on the BMC. Use host `dmesg` / AER first.
- **TP=8 vs TP=4,PP=2:** community still expected **TP8 decode** to win and
  saw **better prefill** on **TP=4,PP=2**. Neither is a recipe; both still
  crash some hosts — [Flash-Next 8×](./vllm-flash-next.md#flash-next-8x-tp-vs-pp).
- **Inter-switch counters:** one host reading **PEX88096** registers did
  **not** see the uplink saturate (single-digit GB/s in steady inference;
  bursts mainly at startup with LMCache). Community guess is **latency**,
  not bandwidth — [PLX](../tuning/p2p.md#plx--pcie-switches).

`#vllm-rdna` / `#general` (7–8 Nov) on that class of host:

- **Kernel 7.3.1 → 7.3.2:** one **7.x-class** host (distro not named; wiki
  already has Ubuntu 26 / Fedora **7.x** kernels) said the bump stopped
  **load / prefill** crashes; rerunning the old kernel crashed again. Remaining
  **decode** crashes were **prompt-length dependent**. **Needs verify** — do
  not treat “install 7.3.2” as a recipe without knowing your distro package.
- **Kernel 7.3.3 / 7.3.4:** `#vllm-rdna` (15 Nov) community ladder on a 7.x host:
  **7.0.0** was bad; **7.3** was bad for **P2P** but otherwise stable; **7.3.2**
  still had problems; **7.3.3 / 7.3.4** is the current state (occasional faults,
  **P2P works**). Still **Needs verify** — not a distro package pin.
- **120 W / ~1900 MHz:** two hosts then kept **TP=8** and **TP=4,PP=2** up at
  that cap. One had last crash logs at **~950–970 W** wall; lowering clocks
  barely moved tokens. Treat leftover 8× drops as **PSU transients** after ACS
  / PLE-disk / vision-off — [power](../tuning/power.md#slot-power-and-psu-transients).
- One host then ran **vision-on** after the kernel bump (still under extra
  logging). Keep A/B vision **last** — [vision + TP8](./vllm-flash-next.md#flash-next-vision-tp8).

Still **Needs verify**. Not an 8× Flash-Next recipe.
