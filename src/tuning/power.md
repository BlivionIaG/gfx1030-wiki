# Power Tuning (120 W floor)

This page answers how to let a V620 accept a power cap below the VBIOS 250 W floor, and how the toolbox applies 180 W at boot.

AMD lists the V620 at **300 W** total board power
([product page](https://www.amd.com/en/products/accelerators/radeon-pro/amd-radeon-pro-v620.html)).
The toolbox’s 250 W figure is the driver floor, not that board-power number.
That's wasteful for inference, where the card spends most of its time memory-bound. This page summarizes
how to unlock a **120 W floor** and apply a **180 W boot cap**, following the
[`powertuning/`](https://github.com/opengfx1030/v620_toolbox/tree/master/powertuning) feature of the
[`v620_toolbox`](https://github.com/opengfx1030/v620_toolbox) repo.

> Validated on **Fedora 43** (kernels **6.17.6** pre-7 / **7.1.7** post-7) and **Ubuntu 26.04 LTS**
> (kernel `7.0.0-30-generic`). Community confirmation: **Fedora Server 44** + kernel **6.19**, 4× V620,
> powerfix + 180 W cap (`cap_min=120 W`). This involves patching and rebuilding a kernel module — do it
> at your own risk.

## Why it's needed

On current mainline, `sienna_cichlid_init_ppt_limits()` sets min = max = the pptable default when OverDrive power range is absent (`od_percent_lower` stays 0). The toolbox calls that advertised floor **250 W**. This wiki has no stock-card `power1_cap_min` log of its own. A lower cap is rejected until the patch lands:

```bash
echo 180000000 | sudo tee /sys/class/hwmon/hwmonX/power1_cap
# -> Invalid argument
```

Identify which stock image you have with `rocm-smi --showvbios` —
[hardware](../setup/hardware.md#v620-vbios). April **500** vs June **600** share the same
perf tables; do not flash between them for clocks or power.

The toolbox patch reports a 120 W minimum. That floor is what the toolbox validated on Fedora 43 (kernels 6.17.6 and 7.1.7) and Ubuntu 26.04 (`7.0.0-30-generic`). This page has no SMU firmware source for the 120 W number. The kernel is what rejects a lower cap before the patch.

`#general` (17 Oct 2026): that “Invalid argument” story is **not** universal. A **Debian 12.12 /
kernel 6.1** host accepted `echo 180000000` to `power1_cap` **without** the toolbox patch
(`power1_cap_min` stayed **0**, `power1_cap_max` stayed 250 W). Temps dropped vs stock 250 W.
The same thread pointed at the public
[r/linux_gaming report](https://www.reddit.com/r/linux_gaming/s/jtQJL5Wqt9) that AMD
sysfs power limiting is effectively broken on Linux **6.7+**.
Maintainer: forgot the pre-7.x behavior; the 180 W write did lower temps from 250 W on that
report; the toolbox path still **works on 7.x**.

Treat a successful write on an old kernel as a **soft cap only** — it does **not** unlock the
120 W floor (`power1_cap_min=0` means the driver never advertised 120 W). After a 6.7+ or 7.x
upgrade, expect the write to start failing again until you apply the patch. The supported
unlock is still this page’s toolbox path.

## The fix

Current mainline sets the Sienna Cichlid PPT range in `sienna_cichlid_init_ppt_limits()` in
`drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`. That function replaced
`sienna_cichlid_get_power_limit()` in
[`6c9e0328`](https://github.com/torvalds/linux/commit/6c9e0328d1dee58cd2ebbcc34b43eefc342d6d62)
(`drm/amd/pm: refactor PPT limits by controller and power source`). The minimum is
`default_limit * (100 - od_percent_lower) / 100`.

The toolbox patch still names the old function. On a tree that has the refactor, the 120 W clamp belongs in `sienna_cichlid_init_ppt_limits()`, and only
when the GPU matches the **V620 reference board** by PCI identity:

- PCI device `1002:73a1`, subsystem `1002:0e34`

It does **not** touch the VBIOS, `pp_table`, or `pp_features`. The published patch still names `sienna_cichlid_get_power_limit()` and was validated on kernels **6.17.6**, **7.1.7**, and Ubuntu **7.0.0-30**. It is not “any kernel ≥ 5.15”: current mainline uses `sienna_cichlid_init_ppt_limits()` instead. The canonical patch is
[`patches/v620-powercap-min-120W.patch`](https://github.com/opengfx1030/v620_toolbox/blob/master/powertuning/patches/v620-powercap-min-120W.patch)
(portable across pre-7 and post-7 kernels via `noinline`).

```diff
+		if (smu->adev->pdev->vendor == 0x1002 &&
+		    smu->adev->pdev->device == 0x73a1 &&
+		    smu->adev->pdev->subsystem_vendor == 0x1002 &&
+		    smu->adev->pdev->subsystem_device == 0x0e34)
+			sienna_cichlid_v620_min_powercap_fix(smu, min_power_limit);
```

> **Other gfx1030 boards** use different device IDs ([pci.ids](https://pci-ids.ucw.cz/read/PC/1002)): `0x73bf` RX 6800 / 6800 XT / 6900 XT, `0x73af` RX 6900 XT, `0x73a5` RX 6950 XT, `0x73a3` PRO W6800. Change the identity match before using the patch on those cards.

## Platform paths

| Platform | Toolbox path | How the patch lands |
|---|---|---|
| **Fedora 43** | [`powertuning/`](https://github.com/opengfx1030/v620_toolbox/tree/master/powertuning) | Kernel RPM bake or out-of-tree `amdgpu.ko` override |
| **Ubuntu 26.04** | [`ubuntu_powertuning/`](https://github.com/opengfx1030/v620_toolbox/tree/master/ubuntu_powertuning) | `v620-rebuild-amdgpu` — patches Ubuntu `amdgpu` source and installs to `/lib/modules/.../updates/` |

Both platforms share the same **120 W floor** patch logic, the same
[`v620-cap-apply.sh`](https://github.com/opengfx1030/v620_toolbox/blob/master/powertuning/scripts/v620-cap-apply.sh)
runtime script, and the same
[`v620-powercap.service`](https://github.com/opengfx1030/v620_toolbox/blob/master/powertuning/systemd/v620-powercap.service)
boot cap. Follow the README in the folder for your distro.

### Ubuntu quick path

```bash
git clone https://github.com/opengfx1030/v620_toolbox.git
cd v620_toolbox/ubuntu_powertuning

# Install deps (see ubuntu_powertuning/README.md), then:
sudo cp v620-rebuild-amdgpu /usr/local/sbin/
sudo cp ../powertuning/scripts/v620-cap-apply.sh /usr/local/sbin/
sudo chmod 755 /usr/local/sbin/v620-rebuild-amdgpu /usr/local/sbin/v620-cap-apply.sh

sudo /usr/local/sbin/v620-rebuild-amdgpu "$(uname -r)"
sudo reboot
```

After reboot: `sudo dmesg | grep -i 'V620 powerfix'` and
`../powertuning/scripts/v620-verify.sh`. Install the systemd unit and optional
`kernel/postinst.d/v620-amdgpu` hook so future kernel updates rebuild the module —
see [`ubuntu_powertuning/README.md`](https://github.com/opengfx1030/v620_toolbox/blob/master/ubuntu_powertuning/README.md).

> **Secure Boot:** disable it or sign the rebuilt module — unsigned overrides won't load with SB on.

## Two ways to apply it (Fedora)

The toolbox provides scripts under
[`powertuning/scripts/`](https://github.com/opengfx1030/v620_toolbox/tree/master/powertuning/scripts):

1. **Bake a kernel RPM** — `v620-kernel-bake.sh` builds a Fedora dist-git kernel RPM with the patch (and
   the P2P kernel-config delta) baked in. Survives cleanly across reboots.
2. **Out-of-tree module override** — `v620-module-install.sh` builds a patched `amdgpu.ko` against your
   *running* kernel and installs it as an override. Re-run after every kernel update.

Then apply the runtime cap at boot:

- `scripts/v620-cap-apply.sh` — writes the 180 W cap (matches the V620 by PCI ID).
- `systemd/v620-powercap.service` — a oneshot unit that runs `v620-cap-apply.sh 180` at boot.

## Verify

```bash
# The kernel logs the fix on match:
sudo dmesg | grep -i 'V620 powerfix'

# The reported minimum is now 120 W (120000000 µW):
cat /sys/class/hwmon/hwmon*/power1_cap_min

# The toolbox's own check:
sudo ./powertuning/scripts/v620-verify.sh
```

`v620-verify.sh` checks two things separately: at least one `V620 powerfix` dmesg line per V620, and `power1_cap_min=120000000` (120 W in µW) on each card. A non-zero exit means one of those checks failed. If the kernel log has rolled the notice off, read `power1_cap_min` itself. The floor is inactive only when that file is not `120000000`. `#tools` (13 Dec): one host reported **8–10 W** per V620 at idle on **nvtop/amdtop and wall**. An **8×** box with **PLX** switches sat **~250–300 W** idle excluding the rest of the system; community attributed **~75–100 W per switch**, not the cards. **Community / Needs verify.** Older chat ~7 W / ~50 W lines had no receipt.

### Token cost vs stock 250 W

The toolbox’s supported point is the **120 W floor** and the **180 W** boot cap (`v620-powercap.service` runs `v620-cap-apply.sh 180`). Cap lower than 180 W for PSU headroom, not because this wiki measured a speed cliff.

`#general` (19 Dec) plus public [`quark-stack/amd-v620-power-limit-llm`](https://github.com/quark-stack/amd-v620-power-limit-llm): one **1× V620** host (Ubuntu 26.04, **amdgpu-dkms 7.2.3**, ROCm **10.2**, Radiance) swept 250→120 W on Qwen4-35B-A3B and Gemma 4 26B-A4B. README: decode is memory-bound (Qwen4 ~195–203 W generating; Gemma 4 ~229–247 W); prefill uses the full cap. At **180 W** vs stock: Qwen4 decode **−1.3%**, Gemma 4 **−3.6%**, both prefill **~−12%**; energy per generated token **−7% / −19%**. At **150 W** decode drops further (Qwen4 **−3.9%**, Gemma 4 **−7.5%**) and prefill **~−19–21%**. That write-up keeps **180 W** as the daily cap so Gemma 4 stays within ~4% of uncapped decode. **Community / Needs verify** (one card, Radiance, ROCm 10.2 lab bucket). Discord tok/s that duplicate the README are not copied here.

The toolbox patch targets Ubuntu **in-tree** `amdgpu`. That host ran **ROCm amdgpu-dkms**, whose source does not match the toolbox anchors — the repo ships a **dkms 7.2.3-pinned** patch. Prefer [this page’s toolbox path](#the-fix) for in-tree kernels; use the dkms patch only if you actually run that DKMS version. Re-apply after dkms/kernel upgrades.

`#general` (19 Dec): modest undervolt still makes the card unstable; community **1075 MHz** memory OC can generate garbage tokens later. Leave clocks stock unless you are A/B-ing — [token loops](../troubleshooting/vllm.md#repeating-exclamation-tokens).

## Slot power and PSU transients

AMD lists the V620 at **300 W** total board power, with **two 8-pin** connectors, on a PCIe 4.0 x16 card
([product page](https://www.amd.com/en/products/accelerators/radeon-pro/amd-radeon-pro-v620.html)).
A PCIe x16 slot supplies at most **75 W** (66 W of that on +12 V at 5.5 A). The card does not reach 300 W from the slot.
The two 8-pin aux cables carry the rest. Missing aux power is a separate miss from the slot limit.
**Enumeration is separate:** `#general` (29 Oct): cards with only **one** 6+2 / 8-pin aux
cable plugged can light LEDs and still **never appear in the OS**. Community: **dual 8-pin**
(a single 8-pin from the PSU can Y-split) **and** slot power. Missing aux connectors is a
common “I have 8 cards but `lspci` only sees 5” miss.

- Prefill / tensor-split can trip old or miner PSUs even when average watts look fine — see
  [llama.cpp PSU troubleshooting](../troubleshooting/llama-cpp.md#psu-dies-the-moment-tensor-split-prefill-starts).
- If a new card hard-reboots the host on load, try a gentler SMU ramp before blaming the kernel:

  ```bash
  sudo rocm-smi --setperflevel standard   # community: ~80 W min / ~150 W max, softer ramp
  ```

  (`STANDARD` / `standard` — check `rocm-smi --help` on your ROCm; the enum name varies.)
- Cap at **160 W** or **140 W** if 180 W still trips protection.

### Multi-card PSU sizing (community)

`#forum` / `#general` (Sep 2026): an **8× V620 @ 180 W** build targets ~**1440 W** for GPUs alone,
leaving headroom for CPU/board. One reported pick that avoids sketchy splitters:
**SilverStone HELA 2050 Platinum** (`SST-AX2050MCPT-A`). US hosts often need a **240 V** circuit
for that class of load — stock **250 W × 8** on a 120 V / 20 A breaker is a non-starter. Prefer
the [120–180 W](#token-cost-vs-stock-250-w) caps for both thermals and wall power.

`#general` (Sep 22–23): **1600 W Platinum** was enough for **5× V620 at stock 250 W**
(~**1250 W** GPU TDP). A **1200 W** ATX 3.1 for **4×** at stock is **tight** (1000 W GPU TDP
before CPU/board). Same thread: **0.7 A** blowers were enough at **180 W**; stock **250 W**
full-power inference hit **~86 °C** on that host. Community is still unsure whether
`rocm-smi` caps catch brief transients — size the PSU for **stock TDP** if you have not
applied the floor yet.

`#general` (31 Oct): an **8× V620** host saw **IOMMU page faults** then **fatal
PCIe errors** during **TP8** or model load. The six cards on a **1500 W server
PSU → breakout board** dropped from the OS; the two cards powered entirely by a
**workstation PSU** stayed. Same-day follow-up: adding GPUs into a
**passthrough VM** flipped **ACS Request Redirect** and **Relaxed Ordering**
**on**; restoring those controls stopped the drop. **PP2/TP4** then worked;
**TP8** still failed. `#general` (2 Nov): **llama.cpp TP8** on that host held
**~99%** of the power cap **without** the drop; **vLLM TP8** still IOMMU-faulted
(load or mid-decode). Remaining TP8 fail is less likely a simple PSU trip.
Mixed PSU / breakout is still not a wiki default. **Needs verify.** Re-check
ACS in the guest after you add cards, then A/B aux power and `dmesg` — the
first card to log the fault is not necessarily the bad one. See
[general troubleshooting](../troubleshooting/general.md#iommu-psu-group-drop)
and [ACS bits](p2p.md#acs-bits).

`#general` (4–5 Nov): on another **8×** dual-PLX host, **MTP=2** caused an
**instant reset** while **MTP=0** held a **higher** sustained GPU wattage
(~951 W vs a 521–933 W trip band). Average `rocm-smi` draw is the wrong
signal for that fail — size for **speculative bursts**, or A/B MTP=0 until
the PSU/breakout is proven. **120 V** multi-PSU + add2PSU / chassis breakout
is still not a wiki default.

`#vllm-rdna` (6 Nov): on that **dual-PLX** 8× class of host, community ran
**two Seasonic PX1600** units — one fed the **motherboard**, and **each PSU
fed one switch plus the GPUs on that switch**. Cabling was **12VHPWR** plus
**8-pin → dual 8-pin** splitters. One PX1600 **without** a PCIe switch had
been fine at **250 W**; with **two switches** they dropped the cap to
**175 W**. **Needs verify.** Mixed / add2PSU / breakout is still not a wiki
default.

`#vllm-rdna` / `#general` (7–8 Nov): two dual-PLX **8×** hosts then stayed up
on **vLLM TP=8** and **TP=4,PP=2** after dropping to **~120 W** and **~1900 MHz**
core (one host had been crashing with last logs at **~950–970 W** wall). The tok/s quoted under that cap had no receipt. A **4×** host at **250 W**, no
undervolt, **2300 MHz** core / **1000 MHz** memory, still saw **~1250–1460 W**
wall for four cards + PLX + fans. Size 8× for **transients**, not the 4× average.
`#general` (9 Nov): one **8×** host’s **2100 MHz** burn passed after moving a
**third 750 W** PSU onto a **separate circuit** (two 750 W units had been sharing
one 15 A / 120 V circuit). Community chassis: **Octominer x12** breakout
load-shares for redundancy. Derate a 15 A / 120 V circuit to **80%** for
multi-hour load (~1800 W → two 750 W units). `#general` (10–11 Nov): on that
class of breakout, **balance GPU loads across strips** — overloading one strip
looked like a PSU limit. The same host still saw **load-share instability** on
**750 W** units; swapping those for **1200 W HP server PSUs** then held even at
**150 W** caps. **Needs verify.** Mixed 120 V multi-PSU / chassis breakout is
still not a wiki default —
[8× TP vs PP](../troubleshooting/vllm-flash-next.md#flash-next-8x-tp-vs-pp).

See the full recipe, prerequisites, and the deep-dive docs
([`docs/POWERCAP.md`](https://github.com/opengfx1030/v620_toolbox/blob/master/powertuning/docs/POWERCAP.md))
in the repo.

## Soft unlock (passthrough VMs) {#soft-unlock-passthrough-vms}

Different problem, different tool:
[`Tamalero/amd-v620-soft-unlock`](https://github.com/Tamalero/amd-v620-soft-unlock) unlocks **OverDrive
clock + power controls** on a V620 that is **PCIe-passthrough into a Linux VM** (Proxmox / QEMU /
libvirt). Stock passthrough often leaves OverDrive empty (LACT / CoreCtrl / sysfs), a fixed ~1825 MHz
core pstate, and a hard **250 W** power cap.

| Approach | What it changes | Typical use |
|---|---|---|
| **`v620_toolbox` power floor** (this page) | Kernel reports `power1_cap_min` **120 W**; boot-cap ~**180 W** | Baremetal or guest efficiency — lower watts for inference |
| **Soft unlock** (`amd-v620-soft-unlock`) | 4-byte PowerPlay OD **capability** patch via QEMU `romfile=` — no flash, **keeps 72 CUs** | VM passthrough: OD clocks and power range **232–275 W**. `--power-floor` accepts **125–232 W**. Only **170 W** is tested |
| **W6800 VBIOS flash** | Permanent signed cross-flash | **Avoid.** [Hardware](../setup/hardware.md) lists the W6800 at **60** CUs. A reported V620 flash result is **72 → 54** active CUs, which is not the W6800’s own count. |

How soft unlock works (summary — follow the upstream README):

1. Guest kernel: `amdgpu.ppfeaturemask=0xffffffff`
2. Dump the card's own VBIOS from the guest (`/sys/kernel/debug/dri/*/amdgpu_vbios`)
3. Patch with `make_odcaps_rom.py` (sets OD caps 0–3 + ATOM checksum; **no ROMs shipped**). `--power-floor W` accepts **125–232**. The script rejects values outside that range. Only a **170 W** floor is tested.
4. Attach as QEMU `romfile=` / Proxmox `hostpci…,romfile=` / libvirt `<rom file=…/>`
5. Verify `pp_od_clk_voltage` shows an `OD_RANGE`, then tune with sysfs / [`tools/v620`](https://github.com/Tamalero/amd-v620-soft-unlock/blob/main/tools/v620) / [LACT](https://github.com/ilya-zlobintsev/LACT)

The **120 W** floor on this page is the `v620_toolbox` **kernel** path (`power1_cap_min`), not the soft-unlock OD range. `#general` (10 Dec): a **4×** host at **150 W** was using this wiki’s limiter, not the 170 W OD floor. `#general` (11 Dec): the toolbox repo is [`opengfx1030/v620_toolbox`](https://github.com/opengfx1030/v620_toolbox). `github.com/blivioniag/v620_toolbox` redirects there.

**Warnings from upstream (do not skip):**

- Never write guest `pp_features` or sysfs `pp_table` on this card — can **wedge the SMU**; V620 has
  **no FLR**, so recovery is a **host** reboot.
- Soft unlock is **per-VM** (`romfile=`). Nothing is written to the physical flash; remove `romfile=`
  to revert.
- Passive baremetal **ACPI VFCT** delivery path is documented upstream as **experimental / untested**.
- Passive server cards need real airflow before raising clocks / 275 W.

`#general`: community reports of reliable use under Proxmox passthrough (weeks-long). This wiki has
**not** independently validated TFLOPS or power-range claims — treat benches in the upstream README
as community-reported.
