# Host firmware (MMIO High / large BAR / SR-IOV)

**What this page answers:** what to try when a host hangs in firmware with large-BAR V620s, before
you treat it as a ROCm bug.

```mermaid
flowchart TD
  post{"Host POSTs and Linux sees every GPU?"}
  post -->|yes| skip["Skip this page. Continue with P2P or Getting Started."]
  post -->|no| one{"Same cards POST with fewer GPUs or no PLX switch?"}
  one -->|no| hw["Reseat power and cards. A dead card can look like a firmware hang."]
  one -->|yes| bios["Dump this board's own UEFI variables. A/B MMIO High, Above 4G, ReBAR, CSM, and SR-IOV."]
  bios --> keep["After a working boot, do not clear CMOS. That can turn SR-IOV back on and ReBAR off."]
```

> **WIP / community:** Workstation BIOS work for 4× V620 + PLX. Reports are from `#motherboard` and
> `#general` (Sep 2026). Treat every offset as **your dump**, not a copy-paste from a PDF. See
> [Verification status](../reference/verification.md#setuphost-firmwaremd).

Large-BAR cards (V620 is **32 GB** GDDR6) can fail to **POST**
on older workstation firmware even when the same cards boot on a modern desktop board. This page is
about getting the host to enumerate the GPUs — not about [PCIe P2P](../tuning/p2p.md) after Linux is
up.

## When this applies

Community symptoms:

- Host **POSTs fine** with no GPUs (or one GPU) and **hangs** with 4× V620 behind a **PLX / switch**
  + bifurcation card.
- The same 4× V620 + PLX kit **works** on a recent consumer board (community: Z690-class) but not on
  a **Dell Precision** tower you want for more RAM / more slots.
- A **13G rack** host (community: Dell **PowerEdge R730**) never leaves **Enumerating PCIe
  devices** once a V620 is installed. A **14G** **PowerEdge R540** is a different path —
  [R540](#dell-poweredge-r540).
- `lspci` never appears because firmware never hands off.

If Linux already sees all cards, skip this page and go to [P2P](../tuning/p2p.md) / [Getting
started](getting-started.md).

## Dell Precision T5820 / T7820 / T7920 (community)

`#motherboard` + `#general` (Sep 12–14 2026): these Xeon-W / dual-socket Precision towers often need
a **hidden MMIO High / large-BAR** change. A circulating public write-up is the
[Precision 7920 MMIO GPU Unlock Guide](https://github.com/user-attachments/files/28905671/Precision_7920_MMIO_GPU_Unlock_Guide.pdf)
(GitHub attachment). Community: **T7820 behaves like T5820** for this class of tweak.

### Operational rules (do these)

1. **Dump your own UEFI variables.** Do not copy a hex blob from the PDF or from someone else's
   BIOS version. Community first-fail: writing another host's dump back.
2. **Confirm the MMIO change without the PLX** (cards in CPU slots, or fewer cards). Then add the
   switch.
3. Prefer **EFI `.nsh` scripts** over typing hex by hand. Community used `setup_var.efi` and
   [UEFITool](https://github.com/LongSoft/UEFITool) against the **matching** BIOS update package
   (example: T7820 **2.52.1**) to find hidden variables.
4. Community variable name (T5820): `SocketCommonRcConfig`, sub-field **`mmiohsize`** set to
   **`0x03` or `0x04`**. Write **base + size together**; keep the existing base. Both sizes have
   been reported as “the one that worked” — A/B on your dump.
5. **Do not factory-reset, clear CMOS, or pull the CMOS battery** after a successful write — that
   clears the change. `#general` (Sep 23): a host that **lost BIOS settings** (flat CMOS battery
   suspected) came back with **SR-IOV re-enabled** and **ReBAR off**, then saw **MMIO not allocated**
   / fewer GPUs than before. Re-apply the known-good firmware settings before chasing ROCm.
6. After Linux boots, continue with [P2P readiness](../tuning/p2p.md#readiness--verification).

### Aperture size (community)

Community (`#motherboard`): a **64 GB** MMIO High
window can be too small for **4×** V620. There is often **no 128 GB** option; jump to
**256 GB** if the menu / variable allows it. Mixed large-BAR cards (e.g. adding 32 GB MI50s next to
V620s) made a too-small window worse until 256 GB was set.

### Dual-socket towers

T7820-class boards can route **some slots to CPU2 or the chipset**. Label the slots and keep all
inference GPUs on **one** CPU's root ports when you can. See [Host topology](../tuning/p2p.md#host-topology).

### What actually unblocked 4× V620 + PLX (one host)

Community (`#motherboard`, Sep 14 2026): **Dell Precision T7820**, **4× V620**, **LSI PEX880xx-class
switch** on a **bifurcation** card, guest **Proxmox**.

- MMIO High / `mmiohsize` work was **necessary but not sufficient** — POST still failed with the
  PLX populated.
- The change that then **posted and booted** was **disabling SR-IOV** via **hidden UEFI
  variables** located with UEFITool on that BIOS package.
- That SR-IOV fix is **board-specific**. Do not treat it as a recipe for ASUS / HP / consumer
  boards.

## Other platforms (short)

| Platform | Community note |
|---|---|
| **Supermicro H12D** | `#general` (Oct 6 2026): one **H12D** + V620 host looped POST codes **`95, DE, AD, DF, 36, 05, 37`** (reporter thought the card was dead). The combo that then POSTed: **SR-IOV off**, **Above 4G decode on**, **CSM off**, **ReBAR on**. Same thread: **SR-IOV off** was also needed for **4 GPUs per PLX** on that board. **H12D-8D** in later notes is the **Huananzhi** single-socket board, not this dual-socket Super Micro SKU — [below](#supermicro-h12d). **Needs verify** on other H12D BIOS revs. |
| **HP Z4 G4** | Firmware described as **32-bit MMIO** with V620 — BAR / crosstalk pain; dual-CPU Z6/Z8 G4 are a different (more complex) story. `#motherboard` (Sep 16), **Xeon W-2133** host: BIOS **PCIe MIMO Assignment = 32-bit** **and** **ReBAR on**. That 32-bit ceiling would fail to map **64 GB** of VRAM; Linux then **reallocates** with GRUB `pci=realloc=off pci=nocrs iommu=pt amdgpu.aspm=0 amdgpu.gpu_recovery=1`. `#motherboard` (7 Nov): a dual-V620 kit (NVMe + RAM + **two** V620s) that **failed on Z6 G4** POSTed on a **Z4 G4** with the **same BIOS and boot settings**. `#motherboard` (10 Nov): swapping **W-2133 → W-2235** unlocked **2933 MHz** DDR4 (the W-2133 had downclocked the same DIMMs) and improved Maya DeepSeek decode/prefill on that dual-V620 Z4. Informal community A/B (no matched bench): prefill **low 200s → ~300**, decode **low 20s → ~30–40**. `#bios` (27 Nov): after a CMOS reset on a Z4 G4, Strata prefill **halved** until **Intel VT-d was left enabled** and `STRATA_HIP_PROMPT_F16=1` was restored — [P2P / VT-d](../tuning/p2p.md#intel-do-not-disable-iommu-to-help-p2p). **Needs verify** on other Z4 BIOS/CPU mixes — not a Z6 recipe. |
| **HP Z6 G4** | `#motherboard` (18–23 Oct), single-CPU / 96 GB host, Fedora or Ubuntu: after a **BIOS upgrade**, front / memory-header **blower fans** could sit at the wrong PWM until a **BIOS factory reset** (settings looked pegged at 100%). Same thread: a **second** V620 in **slot 5** failed with **`PSP load kdb failed!`** / PSP init error; that V620 POSTed in **slot 2**, and a small Quadro in slot 5 was fine. MMIO 32-bit, ACS off, ReBAR, PCI reset, and the Z4 GRUB realloc line were already set. `#motherboard` (29 Oct): community slot map **slots 2 and 5 = x16**, **slot 4 = x8**; a **hidden BIOS setting** (not in the visible menu) is the current guess for why a **second** V620 fails to init. Same thread (26 Oct): another Z-class host put V620s in **slots 1 and 3** (x16) and a Quadro in **slot 5** (x8). `#motherboard` (7 Nov): the same dual-V620 kit then **worked on Z4 G4**; **Z6 G4 still did not**. **Unresolved / Needs verify** — not a dual-V620 Z6 recipe. |
| **ASUS WS-Z270 + ReBAR** | `#motherboard` WIP on **MI50** (not V620). **Above 4G on**, **CSM off**, [ReBARUEFI](https://github.com/xCuri0/ReBARUEFI). One card at 32 GB ReBAR, two cards collapsing to 16 GB / POST code **96** is **not** a gfx1030 recipe. Sep 15: `ReBarState` **> 14** with two 32 GB cards threw code **96**; UEFIPatch hit **PciBus** only, not **PciRootBridge**. Suggested A/B: [GpuMMIOFix](https://github.com/Radi0Glitch/GpuMMIOFix) (OS remap, typically **every boot**) — **Needs verify**. |
| **ASUS Pro WS X299 SAGE II** | `#general` (15 Nov): one **4× V620** host would not POST. Community first A/B: **CSM off**, **SR-IOV off**, **Above 4G / MMIO** if present; no video out from the V620s is expected. **Needs verify** — not a recipe. Prefer the [H12D](#supermicro-h12d) checklist if the board has those menus. |
| **Modern desktop (Z690-class, etc.)** | Often POSTs 4× V620 + PLX **without** hidden MMIO patches (community contrast to Precision). |
| **Gigabyte MZ32-AR0 (EPYC)** | `#general` (2 Nov): mixed Samsung **LRDIMM** SKUs on the same board. **`M386A4G40DM0-CPB0Q`** (IDT buffer) **enumerated**; **`M386A4G40DM0-CPB2Q`** (Montage buffer) **did not**. Latest **Rev1 Rome+Naples** and **Rev3 Rome+Milan** BIOS did not fix the Montage SKU. Community: older **quad-bank LRDIMMs** are often **Intel-only**; **EPYC** wants **3DS / TSV** parts from **128 GB** and up. **Needs verify** — not a QVL. See [hardware](hardware.md#epyc-lrdimm). |
| **Dell PowerEdge R730** | `#general` (3 Nov): a V620 in an existing **R730** never left **Enumerating PCIe devices**. BIOS A/B did not help. This is a **13G rack** path, not the Precision T5820 / T7820 / T7920 MMIO High work above. **Unresolved / Needs verify** — not a V620 recipe. Contrast: **14G R540** below. |
| **Dell PowerEdge R540** | `#general` (31 Dec 2026 / **2 Jan 2027**): 2× V620 on a **PEX88096** **did enumerate**, then the reporter **retracted** it as a usable path — [R540](#dell-poweredge-r540). **Not a recipe.** |
| **SuperMicro SYS-2028GR** | `#general` (3 Nov): same reporter then POSTed a V620 on a **SYS-2028GR** (Haswell-era, Intel GPU tray). Community: **4** dual-slot cards native, **6** with PCIe switches. Stock Intel-style GPU brackets did not fit V620 (mechanical 3D-printed bezels). Bare-metal. Dual-socket: keep inference GPUs on **one** CPU for P2P — [topology](../tuning/p2p.md#host-topology). `#general` (5 Nov): this board **cannot boot the OS from NVMe** — put `/boot` (and `/boot/efi`) on **SATA**. **Needs verify**. |

### Supermicro H12D {#supermicro-h12d}

`#general` (Oct 6 2026): a dual-SP3 Super Micro **H12D** family board can fail to
POST a V620 with a repeating debug-LED loop. Community first-success set:

1. **SR-IOV** — **disabled** (also reported required for **4 GPUs behind one PLX** on this board).
2. **Above 4G decode** — **on**.
3. **CSM** — **off**.
4. **ReBAR** — **on**.

That is a **menu-level** combo, not the Dell hidden-`mmiohsize` path above. Do not factory-reset /
clear CMOS after it works — on other boards that re-enables SR-IOV and turns ReBAR off.

`#general` (8 Nov): **Huananzhi H12D-8D** chassis **standoffs** under the **upper DIMM** banks can
short or press the modules (community: top-middle of the board). That SKU is a
**single-socket** SP3 ATX board with **4× PCIe 4.0 x16**, **not** a Super Micro
dual-socket H12D — `#general` (2 Dec) plus the
[vendor page](https://www.huananzhi.com/en/list_6/177.html). Same 8 Nov thread:
**EPYC** is sensitive to **socket pressure** — a “dead” memory channel came back after
**retorquing** the CPU. Check standoffs and torque before blaming DIMM SKUs —
[EPYC LRDIMM](hardware.md#epyc-lrdimm). Dual-socket Super Micro closest to the
old wiki name: [H12DSi-N6](https://www.supermicro.com/en/products/motherboard/h12dsi-n6)
/ [H12DSi-NT6](https://www.supermicro.com/en/products/motherboard/H12DSi-NT6)
(**3×** x16 + **3×** x8). **Needs verify** on other H12D revisions.

`#vllm-rdna` (2 Dec): a **CPU swap** that **reset BIOS** can also turn **SR-IOV**
and **ACS** back **on**, which hairpins GPU P2P through the CPU and tanks TP
prefill — [ACS after a BIOS reset](../tuning/p2p.md#acs-bits).

### Dell PowerEdge R540 {#dell-poweredge-r540}

`#general` (31 Dec 2026): a **14G** Dell **PowerEdge R540** with a **PEX88096** expander
POSTed two V620s into a live-boot with this **menu-level** set:

1. **SR-IOV** — **disabled** (default on that host). **Enabling** SR-IOV with two V620s
   **hung POST** (stuck, no reboot loop).
2. **MMIO Above 4G Decode** — **enabled** (default).
3. **MMIO Base** — **256 GB / 512 GB**. That was **not** the default and was **required**
   to boot.

`#general` (**2 Jan 2027**): the same reporter **retracted** that as a working path.
Two V620s still **showed up**, but the **root-port MMIO window stayed too small**
(memory map plus the cards still trying to map **all 12 VFs** even with SR-IOV
disabled). Edits copied from the public
[Precision 7920 MMIO GPU Unlock Guide](https://github.com/user-attachments/files/28905671/Precision_7920_MMIO_GPU_Unlock_Guide.pdf)
(`SocketCommonRcConfig`) did **not** enlarge that window. Treat R540 + PEX88096 as
**dud / Needs verify**, not a 14G recipe. Contrast the 13G **R730** hang above (never
left Enumerating PCIe devices). Do not treat either SKU as Precision T5820 / T7820
hidden-`mmiohsize` work.

Same 31 Dec thread (still useful): if a PCIe slot reports **no presence** through an
expander, the host-to-switch cabling can split the **`PRSNT2`** pin across two cables.
Swap which cable lands on which expander port before chasing a dead GPU. Product
models only — do not copy a hostname or PCI BDF.

BIOS editors and unsigned flashes **void warranty** and can brick the board. Use the vendor
flashback / recovery path if you have one. This wiki does not publish byte patches.

## Tools (public)

| Tool | Use |
|---|---|
| [UEFITool](https://github.com/LongSoft/UEFITool) | Decode the **same** BIOS update you are running; find hidden setup variables. |
| [ReBARUEFI](https://github.com/xCuri0/ReBARUEFI) | Expose / patch ReBAR + related MMIO options when the menu hides them. |
| [GpuMMIOFix](https://github.com/Radi0Glitch/GpuMMIOFix) | OS-side BAR remap above 4 GB (`#motherboard` Sep 15–16). Community: load **each boot**. **Needs verify** — not a substitute for a correct MMIO High / SR-IOV firmware fix on Precision towers. |
| Vendor BIOS **.exe** / capsule for **your** revision | Source of truth for variable layouts. |

## Related

- [Supported hardware](hardware.md) — card identity
- [Multi-GPU P2P](../tuning/p2p.md) — after the host POSTs
- [Getting started](getting-started.md)
- [Useful resources](../meta/resources.md)
