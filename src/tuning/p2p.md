# Multi-GPU PCIe P2P

This page answers how the toolbox checks GPU-to-GPU PCIe peer access on V620s, and which bandwidth or tok/s stories are not measurements.

For multi-card V620 rigs, **GPU↔GPU PCIe peer-to-peer (P2P)** lets the GPUs DMA to each other's VRAM instead of bouncing through system memory. Tensor and pipeline parallel need that path when the topology actually has it.
This page summarizes the
[`pcie_p2p/`](https://github.com/opengfx1030/v620_toolbox/tree/master/pcie_p2p) feature of the
[`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox) repo.

> Validated end-to-end on **Fedora 43 + AMD CPU** (EPYC 7452), **4× Radeon PRO V620**. Result:
> `rocminfo` enumerates 5 HSA agents and `amd-smi topology` shows **12/12 GPU↔GPU P2P ENABLED**.
>
> Power-cap tuning on **Ubuntu 26.04** is supported separately via
> [`ubuntu_powertuning/`](https://github.com/opengfx1030/v620_toolbox/tree/master/ubuntu_powertuning) — P2P
> recipes here remain Fedora-validated for now. Community Intel notes (Ice Lake) are in
> [When P2P helps — and when it does not](#when-p2p-helps--and-when-it-does-not).

## Two validated kernel paths

| Path | Kernel | Validated on | Notes |
|---|---|---|---|
| **Pre-7** | ≤ 6.19.x | 6.17.6 | |
| **Post-7** | ≥ 7.1 | 7.1.7 | |

Both kernels can be installed on the same host simultaneously; toggle the default with
`grubby --set-default /boot/vmlinuz-<evr>`. Both boot with the **180 W** power cap from
[Power Tuning](./power.md).

`#vllm-rdna` / `#general` (Sep 24): **Ubuntu 26** may ship a **7.0-class** kernel that sits in the
gap between these two validated paths. Do **not** assume the Fedora Post-7 recipe applies unchanged
— rebuild with the toolbox options (or stay on a Pre-7 / ≥7.1 build), then add **`iommu=pt`**,
confirm **ACS off** ([bit-level caveat](#acs-bits)), **ReBAR / Above 4G on**, **CSM off**. Power-cap helpers for Ubuntu 26 live under
[`ubuntu_powertuning/`](https://github.com/opengfx1030/v620_toolbox/tree/master/ubuntu_powertuning);
P2P itself remains Fedora-validated.

### ROMED8 / Ubuntu (community, 30 Nov–2 Dec) {#romed8-ubuntu}

`#motherboard` / `#vllm-rdna` (30 Nov–2 Dec): an **ASRock ROMED8-2T** **4× V620**
host trying P2P. BIOS knobs they used match the usual list: **CSM off**, **Above
4G on**, **ReBAR on**, **ACS off**.

| Kernel / ROCm | What they saw |
|---|---|
| Ubuntu **6.8.0-147** + ROCm **10.1.0** | Chat: topology tests passed, then `hipIpcOpenMemHandle: invalid device pointer` after a DeepSeek V4.1 load. No log file named. |
| **7.0.0-42** + ROCm **10** | Chat: PCIe **BadTLP** and a hard hang after P2P was enabled. The millisecond figures had no receipt and are not repeated. |

That is the same **7.0-class gap** as the table above — do **not** treat 7.0.0-42
as the Post-7 path. The wiki-validated Post-7 kernel is **≥7.1** (7.1.7 on the
Fedora host). That ROMED8 box had **not** yet tried 7.1.7. Topology passing is
not the same as a loaded vLLM serve — [hipIpc](../troubleshooting/vllm.md#hipipcopenmemhandle).
**Needs verify** on a second ROMED8.

`#motherboard` (1 Dec): same board class, **1× EPYC 7402** (Rome, **one** socket /
**one** NUMA node — this is **not** a dual-socket UPI story). Four V620s can sit
on **different PCIe root complexes** with no board switch (CPU GPP bridges).
Community follow-up on that host (after discarding an earlier agent-generated
dump):

One host reported same-root copies fast in both directions, cross-root writes still fast, and cross-root **reads** much slower. The GB/s figures had no receipt and are not repeated.

Treat that as a single-host note. Do **not** paste PCI BDFs.
If you want the fast pair for a 2-rank P2P path, put those two ranks on the
same root complex; otherwise assume cross-root **remote reads** are the tax.
`numa_node=-1` on the GPUs is **normal** on this board.

## Key prerequisites

- **AMD CPU** — the KFD P2P path is **wiki-validated** on AMD (EPYC 7452). Intel Ice Lake can
  enumerate P2P (community) but often does **not** speed up inference — see below.
- **≥ 2 Radeon PRO V620** for a meaningful P2P topology (bench validated on 4).
- **ROCm 7.14 still supports some GPUs older than gfx1030.** The
  [7.14 compatibility matrix](https://rocm.docs.amd.com/en/docs-7.14.0/compatibility/compatibility-matrix.html)
  lists **gfx908** (Instinct MI100) and **gfx90a** (MI210 / MI250 / MI250X) next to gfx1030.
  A pre-gfx1030 card on that matrix does not by itself make KFD fail.

Identify your V620 reference boards:

```bash
lspci -nn | grep '1002:73a1'    # one line per V620, subsystem 1002:0e34
```

The full 4-tuple `1002:73a1:1002:0e34` uniquely identifies the V620 reference board and is what the
toolbox scripts match on. Other Navi 21 device IDs ([pci.ids](https://pci-ids.ucw.cz/read/PC/1002)): `0x73bf` RX 6800 / 6800 XT / 6900 XT, `0x73af` RX 6900 XT, `0x73a5` RX 6950 XT, `0x73a3` PRO W6800. Those need a different identity match.

## Readiness & verification

The toolbox ships diagnostics that gate on kernel config, hardware, ACS/IOMMU, and runtime state:

```bash
# Four-gate readiness check (kernel + hardware + ACS/IOMMU + runtime)
sudo ./powertuning/scripts/v620-p2p-readiness.sh

# End-to-end P2P verification
sudo ./pcie_p2p/scripts/verify-p2p.sh
```

A healthy system shows:

```bash
rocminfo | grep -c '^  Name:.*gfx1030'     # one per V620
amd-smi topology                            # all GPU<->GPU pairs: P2P ENABLED
```

For the full recipe (kernel config deltas, BIOS/IOMMU settings, what can go wrong), read
[`pcie_p2p/README.md`](https://github.com/opengfx1030/v620_toolbox/blob/master/pcie_p2p/README.md) and the
knowledge base
[`powertuning/docs/AMD_P2P.md`](https://github.com/opengfx1030/v620_toolbox/blob/master/powertuning/docs/AMD_P2P.md).

## ACS is several bits, not one switch {#acs-bits}

Bit names and the control word at offset `0x06` match [`include/uapi/linux/pci_regs.h`](https://github.com/torvalds/linux/blob/6c9e0328d1dee58cd2ebbcc34b43eefc342d6d62/include/uapi/linux/pci_regs.h) (`PCI_ACS_CTRL`, `PCI_ACS_SV` 0x1, `PCI_ACS_TB` 0x2, `PCI_ACS_RR` 0x4, `PCI_ACS_CR` 0x8, `PCI_ACS_UF` 0x10, `PCI_ACS_EC` 0x20, `PCI_ACS_DT` 0x40). `0x0019` is SV + CR + UF. Relaxed Ordering is `PCI_EXP_DEVCTL_RELAX_EN` (0x0010) in Device Control, not an ACS bit.

Wiki and toolbox prose still say **“ACS off”**. `#general` (25 Oct 2026): that is **not** a
single enable bit. PCIe **Access Control Services** is a per-port control word (`ACSCtl`).
Clearing **every** bit is a different recipe from “P2P Request Redirect is off.”

Community host that **passed** V620↔V620 after the toolbox readiness script still reported
**`ACSCtl = 0x0019`** on the relevant switch / root ports (nine ports on that machine):

| Bit | ACS control | That host | Why it matters |
|---:|---|:---:|---|
| 0 | Source Validation | **On** | Checks requester IDs against the port’s bus hierarchy. |
| 1 | Translation Blocking | Off | Blocks translated / ATS-related requests when enabled. |
| 2 | P2P Request Redirect | **Off** | When **on**, peer requests go **upstream** instead of local switch routing. Community: the **principal P2P obstacle**. |
| 3 | P2P Completion Redirect | **On** | Redirects peer completions upstream. |
| 4 | Upstream Forwarding | **On** | Enables upstream forwarding under ACS routing rules. |
| 5 | P2P Egress Control | Off | Extra peer-destination permissions. |
| 6 | Direct Translated P2P | Off | Lets already-translated requests skip peer-request redirection. Not required for ordinary P2P. |

Same thread, two recipes — **do not pick a winner** without a second host +
`verify-p2p.sh`:

| Recipe | Who / when | Result |
|---|---|---|
| **All ACS bits off** plus the rest of the toolbox path | Maintainer, `#general` 25 Oct | Works on the **Fedora + AMD CPU** wiki-validated host. “ACS off is one thing; the rest is in the toolbox.” |
| **Leave `0x0019`** (bits 0 / 3 / 4 on; bit 2 off) | Community, `#general` 25 Oct | Toolbox readiness said **ACS off** while those three bits stayed on. Clearing **all remaining** bits **broke** V620↔V620 on that host. |

Inspect without copying a personal BDF. Replace `00:00.0` with **your** switch or CPU
root port (not the GPU):

```sh
sudo setpci -s 00:00.0 ECAP_ACS+0x06.w
# 0019 = the community-passing mask above
```

Then run `v620-p2p-readiness.sh` and `verify-p2p.sh`. Treat a readiness “ACS off” line as
**incomplete** until you have `amd-smi topology` **P2P ENABLED** and a working TP serve.
**Needs verify** on a second topology.

`#general` (31 Oct): **adding GPUs** into a **passthrough VM** flipped **P2P
Request Redirect** and **Relaxed Ordering** **on** (community: ACS bits changed
when the extra cards appeared). Restoring those controls stopped **IOMMU page
faults** and a **PSU-group of cards disappearing**. **PP2/TP4** then worked;
**TP8** still failed. `#general` (2 Nov): **llama.cpp TP8** did not drop cards
on that host; **vLLM TP8** still did. Re-check ACS **inside the guest** after
you add or passthrough cards — see
[IOMMU / PSU-group drop](../troubleshooting/general.md#iommu-psu-group-drop).
Relaxed Ordering is a **Device Control** bit, not an ACS bit; still A/B it if
it flipped with the ACS word.

`#general` (3–4 Nov): **P2P Request Redirect** (ACS bit 2) does **not** block
peer DMA. It **hairpins** the request **up to the root complex and back down**
— **slower** P2P, not “no P2P.” One community host treated that hairpin as a
hard fail on a switch fabric; another reports **working P2P in a passthrough
VM**. Do not assume SR-IOV is required for guest P2P. Still A/B
`amd-smi topology` + a TP serve. **Needs verify.**

`#vllm-rdna` (2 Dec): a **CPU upgrade** that **reset BIOS** left **SR-IOV** and
**ACS** on, and peer traffic hairpinned through the CPU. The tok/s quoted for before and after had no receipt. Re-check ACS / SR-IOV after any CMOS, BIOS,
or CPU swap — same class of reset as
[lost BIOS settings](../setup/host-firmware.md).
Do not treat an agent RCCL dump as the diagnosis until those bits are
confirmed.

## When P2P helps — and when it does not

`amd-smi topology` saying **P2P ENABLED** is not the same as faster tokens. Always A/B with
`NCCL_P2P_DISABLE=1`. Community reports (`#general`, Ice Lake 4× V620 host):

| Host | What people report |
|---|---|
| **EPYC (multi-CCD / multi-die)** | P2P is the case that usually **wins** — cards skip Infinity Fabric / cross-die hops. This is the wiki-validated toolbox path. |
| **Intel Ice Lake (monolithic die)** | P2P can enumerate and still not speed inference. Cards already share one CPU PCIe root. A “~4% regression” figure had no receipt. |
| **Desktop Ryzen (e.g. 3950X)** | P2P **tanked** when cards trained at gen3 x4. Turn it back off. |
| **Chipset / southbridge slot** | P2P is **worse** if one card is on the chipset rather than CPU root ports. |
| **vLLM on RDNA2** | Kernel P2P alone is **not enough**. Fork author: vLLM still needs an RDNA-side patch (these cards are not CDNA). Treat "P2P works in `amd-smi`" as a prerequisite, not a finished vLLM speedup. |

If bandwidth tests pass but inference regresses:

```bash
export NCCL_P2P_DISABLE=1          # llama.cpp / RCCL tensor parallel
```

On the RDNA2 fork, the README also documents a flag to disable P2P all-reduce fusion
(`GGML_HIP_GFX1030_P2P_ALLREDUCE=off`). A chat “~25 GB/s” figure had no receipt. Link width and a single PCIe root can still make peer DMA no faster than the CPU path.

### Intel: do not disable IOMMU to "help" P2P

On Ice Lake, **disabling VT-d / IOMMU broke P2P** even though some generic docs say IOMMU-off is more
permissive. Leave IOMMU **on**, then run the toolbox readiness script and ACS checks. Fedora Server
**44** + kernel **6.19** + the powerfix has been reported working on 4× V620 (community; not the
Fedora 43 AMD validation). `#bios` (27 Nov): a CMOS reset on an **HP Z4 G4** left **Intel VT-d
off** and also dropped `STRATA_HIP_PROMPT_F16=1` from the Strata config — Strata prefill **halved**
until both were restored. Do not disable VT-d to “help” inference, and re-set
`STRATA_HIP_PROMPT_F16=1` after a BIOS/CMOS reset.

### PLX / PCIe switches

- Intra-switch P2P can stay full-width (e.g. 4× Gen4 x16 behind one PLX 88096). The **host↔switch
  uplink** (typically one x16) is the bottleneck. `#tools` (13 Dec): idle **wall** on an 8× V620
  dual-switch box was **~250–300 W** excluding the rest of the system while the cards themselves
  sat **~8–10 W** each — community **~75–100 W per PLX**. Size idle budget for the switches, not
  only GPU TDP. **Community / Needs verify.** `#general` (Sep 21): a **single gen4 x16** uplink
  to a PEX88096 is still “full speed to the switch”; cards talk to each other on the switch bus.
  Consumer **X570** boards that expose **two CPU x16** (bifurcated **x8x8 gen4** when both slots
  are filled) were called a cheaper host than a workstation board if you only need that uplink.
- `#general` (Sep 19): one gen4 x16 on the host → community suggestion is a **PEX88096** broken
  out to SlimSAS and **8** risers. **6** GPUs is still awkward (not a clean TP size; the
  open question was TP=8 vs TP=2 × PP=3). One camp says buy **2/4/8** only; another says any
  **even** count can work if you plan the split — do not add a third card assuming TP=3.
  `#general` (2 Dec): the old “dual-SP3 **Supermicro H12D-8D**, bifurcate all **4** ports
  to **x8x8 gen4**” line is **wrong**. **H12D-8D** is a **Huananzhi** **single-socket** SP3
  ATX board with **4× PCIe 4.0 x16** from the CPU (no chipset lanes) — [Huananzhi
  H12D-8D](https://www.huananzhi.com/en/list_6/177.html). Super Micro does **not** list that
  SKU. Closest dual-socket Super Micro H12D boards are
  [**H12DSi-N6**](https://www.supermicro.com/en/products/motherboard/h12dsi-n6) /
  [**H12DSi-NT6**](https://www.supermicro.com/en/products/motherboard/H12DSi-NT6): **3×**
  PCIe 4.0 x16 + **3×** x8, not four native x16s and not “x8x8 on four ports.” POST notes
  for the Super Micro **H12D** family vs the Huananzhi ATX board:
  [Host firmware](../setup/host-firmware.md#supermicro-h12d).
- **4-slot vs 5-slot** switch boards (`#general`, Sep 2026): a common **5-slot** PLX only fits
  **double-width** cards; a **4-slot** board can take **triple-width** GPUs (future cooler
  upgrades). Pick the board for card thickness, not just GPU count.
- **5 GPUs:** community prefers **TP=4** plus a **standalone** fifth card (draft / embedder /
  second model). Pipeline-parallel on 5 can work but is “not optimal.” Odd counts still have
  [TP3 crash notes](../llama-cpp/rdna2-serving.md#notable-limits).
- **Without tensor parallel**, a PLX box is usually **slower** than native CPU lanes: higher
  latency and less aggregate host bandwidth.
- **Do not tensor-split across a daisy-chained pair of switches** — that single inter-switch link
  is a TP bottleneck. Prefer TP **inside** one switch and pipeline-parallel **between** switches
  (vLLM can do TP+PP that way; llama.cpp generally cannot).
- `#general` (5–7 Dec): on a **Tyan S8030** class host with **two 5-GPU Broadcom PEX88096** switches on
  separate CPU x16 slots, the motherboard↔PLX cabling would not hold **PCIe 4** without
  errors. Community pinned that uplink to **gen3**. Intra-switch card↔card can still be gen4.
  **Community / Needs verify.**
- `#general` (4–5 Nov): **dual Broadcom PEX88096** **8× V620** still **Needs verify**.
  `NCCL_P2P_LEVEL=pix` only enables **intra-switch** P2P; **TP8** or **TP=4,PP=2**
  across the two switches forced host-staged DMA (community: KFD **userptr
  restore** storm) and crashed some hosts even with the TP-inside / PP-between
  split. A/B llama.cpp TP8 vs vLLM, vision off, `PLE=int4-disk` on ~128 GB —
  [IOMMU drop](../troubleshooting/general.md#iommu-psu-group-drop).
- `#vllm-rdna` (7 Nov): on a dual-**PEX88096** **TP=8** host, switch
  **register counters** did **not** show the inter-switch link saturating
  in the note that was posted. The GB/s figure had no receipt.
  Treat remaining TP8 pain as **latency / DMA**, not “the x16 uplink is
  full.” **Needs verify.** `#other` (5 Nov): P2P **config** on those boards
  was the **same** as a no-switch host — the switch does not replace the
  usual ACS / `amd-smi` checks.
- `#general` (7 Nov): BIOS **PCIe 10-bit + ARI** did **not** move tokens on
  a dual-PLX host. One “switch disappeared” A/B was a **loose SlimSAS**, not
  the 10-bit bit. Community kernel cmdline that *did* stick:
  **`pci=pcie_bus_perf`** (let the kernel pick MPS) instead of forcing
  **MRRS 4096** / **MPS 512** with `setpci`. V620 Max Payload is at least
  **256 B**; whether higher MPS helps is **Needs verify**. Do not chase
  10-bit as a serve recipe.
- Community: ACS often needs extra kernel cmdline fiddling; **`pcie surprise link down`** crashes
  were fixed by putting a small fan on the PLX heatsink (these boards often ship with no airflow
  notes).
- Workstation hosts that **do not POST** with V620 + PLX (Dell Precision MMIO High / SR-IOV;
  **Supermicro H12D** POST loop): [Host firmware](../setup/host-firmware.md).
- **External PCIe expansion** (`#general`, Sep 2026 — e.g. Cubix Xpander–class enclosures): each
  group of cards may get full-width slots **behind the switch**, while only **one x16** (often
  **PCIe 3.0**) returns to the host. A chat “~3 t/s at long context” figure had no receipt. Prefer **4 GPUs on one switch** + P2P / TP inside the
  switch over stretching TP across a narrow host uplink.

## Host topology

Community reports, not wiki-benched:

| Topology | What people report |
|---|---|
| **PCIe 4.0 x16** per card (CPU root ports) | Best case for TP4. Community known-good llama.cpp TP4 board: Gigabyte **MC62-G40**. |
| **PCIe 4.0 x8** per card | Practical floor for 8× V620 without a switch; expected to still scale. |
| **Three CPU x16 slots** | Enough bandwidth that community recommends trying **tensor split** before layer-only. Still watch [TP3 crash notes](../llama-cpp/rdna2-serving.md#notable-limits). |
| **PCIe 3.0 x4** | Throughput often **stops scaling at 3 cards** and can regress at 4. |
| **PLX / PCIe switch / Xpander** | See [PLX / PCIe switches](#plx--pcie-switches). |
| **Dual-socket (NUMA)** | TP across sockets can **halve prefill**. Bind workers to the NUMA node of their GPUs. P2P is typically **per socket**. vLLM with NUMA-aware TP workers is less painful than llama.cpp crossing UPI/Infinity Fabric. |
| **Rome 1P (e.g. EPYC 7402 / ROMED8-2T)** | `#motherboard` (1 Dec): 4× V620 can land on **several PCIe root complexes** even with one socket. One host said cross-root **reads** were the slow direction. No receipt for the GB/s. [ROMED8](#romed8-ubuntu). |
| **Odd GPU counts (TP3)** | llama.cpp tensor-split on **3** cards has caused driver crashes; prefer 2 or 4 when you can. |

### Layer split vs tensor split (quick)

Community explainer (`#benchmarks` thread, Sep 2026):

- **Layer / pipeline split** — VRAM grows with each card, but only one GPU works the model at a
  time (sequential stages). Less GPU↔GPU traffic.
- **Tensor (row) split** — all GPUs work together each step; needs much more interconnect bandwidth
  and often becomes **PCIe-limited** on narrow links.

On fat CPU roots (gen4 x16 × N), try tensor first. Behind a narrow switch uplink, prefer smaller
TP domains or layer/PP splits.

## Cabling / risers (community)

Not wiki-benched — common `#general` notes:

- **SlimSAS / SFF-8654** cables: **PCIe gen3** is usually fine at ~70 cm; **gen4** needs testing per
  cable/insulation. Prefer known-good gen4 kits over the cheapest Amazon/eBay passive ribbon risers.
- **Passive PCIe risers:** several community reports of timeouts / inability to hold **gen4 x16** with
  cheap passive risers under multi-GPU load, while the same slots work with cards seated directly.
  Brand-name gen4 risers (e.g. ADT-class) are often the next step — A/B one card first.
- **V620 + blower shroud length:** community measure ~**37 cm** with a common EFH-08E12W-style fan
  shroud installed — plan chassis / PLX slot spacing accordingly.
- **5-slot PCIe switch → ATX tray:** `#other` (Sep 30) published a Printables adapter
  ([PCIe switch to ATX mounting adapter](https://www.printables.com/model/1860633-pcie-switch-to-atx-mounting-adapter))
  for a **5-slot PCIe 4.0** switch on an ATX hole pattern. Community: it matched one common PLX
  board even when the listing photos differed. Mechanical only — not a P2P or POST fix.
