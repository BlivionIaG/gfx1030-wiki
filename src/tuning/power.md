# Power Tuning (120 W floor)

The **Radeon PRO V620** (gfx1030) ships with its power limit floor **locked to 250 W** in the VBIOS.
That's wasteful for inference, where the card spends most of its time memory-bound. This page summarizes
how to unlock a **120 W floor** and apply a **180 W boot cap**, following the
[`powertuning/`](https://github.com/blivioniag/v620_toolbox/tree/master/powertuning) feature of the
[`v620_toolbox`](https://github.com/blivioniag/v620_toolbox) repo.

> Validated on **Fedora 43** (kernels **6.17.6** pre-7 / **7.1.7** post-7) and **Ubuntu 26.04 LTS**
> (kernel `7.0.0-30-generic`). Community confirmation: **Fedora Server 44** + kernel **6.19**, 4× V620,
> powerfix + 180 W cap (`cap_min=120 W`). This involves patching and rebuilding a kernel module — do it
> at your own risk.

## Why it's needed

The V620's VBIOS declares 250 W as its *minimum* power limit, and the `amdgpu` driver trusts that number,
so any lower cap is rejected:

```bash
echo 180000000 | sudo tee /sys/class/hwmon/hwmonX/power1_cap
# -> Invalid argument
```

Identify which stock image you have with `rocm-smi --showvbios` —
[hardware](../setup/hardware.md#v620-vbios). April **500** vs June **600** share the same
perf tables; do not flash between them for clocks or power.

The SMU firmware actually accepts values down to 120 W — only the **kernel** is in the way.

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

A tiny patch to `sienna_cichlid_get_power_limit()` in
`drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c` clamps the reported minimum to 120 W — but only
when the GPU matches the **V620 reference board** by PCI identity:

- PCI device `1002:73a1`, subsystem `1002:0e34`

It does **not** touch the VBIOS, `pp_table`, or `pp_features`, and works on any kernel ≥ 5.15 with any
number of V620s in the host. The canonical patch is
[`patches/v620-powercap-min-120W.patch`](https://github.com/blivioniag/v620_toolbox/blob/master/powertuning/patches/v620-powercap-min-120W.patch)
(portable across pre-7 and post-7 kernels via `noinline`).

```diff
+		if (smu->adev->pdev->vendor == 0x1002 &&
+		    smu->adev->pdev->device == 0x73a1 &&
+		    smu->adev->pdev->subsystem_vendor == 0x1002 &&
+		    smu->adev->pdev->subsystem_device == 0x0e34)
+			sienna_cichlid_v620_min_powercap_fix(smu, min_power_limit);
```

> **Other gfx1030 boards** (RX 6900 XT / 6800 use device `0x73bf`) have different PCI IDs. To power-tune
> those, change the identity match in the patch accordingly.

## Platform paths

| Platform | Toolbox path | How the patch lands |
|---|---|---|
| **Fedora 43** | [`powertuning/`](https://github.com/blivioniag/v620_toolbox/tree/master/powertuning) | Kernel RPM bake or out-of-tree `amdgpu.ko` override |
| **Ubuntu 26.04** | [`ubuntu_powertuning/`](https://github.com/blivioniag/v620_toolbox/tree/master/ubuntu_powertuning) | `v620-rebuild-amdgpu` — patches Ubuntu `amdgpu` source and installs to `/lib/modules/.../updates/` |

Both platforms share the same **120 W floor** patch logic, the same
[`v620-cap-apply.sh`](https://github.com/blivioniag/v620_toolbox/blob/master/powertuning/scripts/v620-cap-apply.sh)
runtime script, and the same
[`v620-powercap.service`](https://github.com/blivioniag/v620_toolbox/blob/master/powertuning/systemd/v620-powercap.service)
boot cap. Follow the README in the folder for your distro.

### Ubuntu quick path

```bash
git clone https://github.com/blivioniag/v620_toolbox.git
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
see [`ubuntu_powertuning/README.md`](https://github.com/blivioniag/v620_toolbox/blob/master/ubuntu_powertuning/README.md).

> **Secure Boot:** disable it or sign the rebuilt module — unsigned overrides won't load with SB on.

## Two ways to apply it (Fedora)

The toolbox provides scripts under
[`powertuning/scripts/`](https://github.com/blivioniag/v620_toolbox/tree/master/powertuning/scripts):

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

`v620-verify.sh` confirms both the `V620 powerfix` dmesg marker and `power1_cap_min=120000000`.
After the override, idle around **~7 W per card** has been reported (Fedora 44, 4× V620). If idle
is still ~50 W, the floor/cap path is not active — re-run verify.

### Token cost vs stock 250 W

`#llamacpp`: at the **stock 250 W** floor, V620 inference can look ~15% more expensive per token than a
high-end Nvidia reference; with a **180 W** cap after the floor unlock, the same report called V620
**~20% cheaper** per token, with falloff "undetectable" down to ~200 W and only small percentages below
that. Cap at **160 / 140 W** mainly for PSU headroom, not because 180 W is slow. `#general` (Sep 2026)
similarly calls **~120–170 W** the practical sweet spot — little gained above that for the extra watts.

`#vllm-rdna` (18 Nov): on one **4× V620** MoE **TP4** host, **decode did not scale with the
power cap**. Concurrency-1 decode sat at **~30–42 W** and stayed flat (**median ~131 tok/s**)
from **125 W** upward. Prefill did: **~1724 → ~2495** tok/s from the floor to **250 W**
(independent pass **~1681 → ~2510**). tok/s per watt peaked at the **120 W** floor. Community
follow-up: **250 → 300 W** can add ~**10%** prefill only when the kernel is well optimized.
Matches the **120–170 W** sweet-spot advice for decode-heavy work. **Needs verify.**

Undervolt experiments exist; community: about **−25 mV** was stable for one host, while more aggressive
settings started emitting **random tokens**. `#vllm-rdna` (27 Oct): looping **`!!!!`** tokens
reproduced on one host with **undervolt larger than ~20 mV** or **core above ~2479 MHz**.
Other community clocks that did **not** show that loop: **2350 MHz** core / **1050 MHz**
memory at stock **250 W**, and **2400 / 1075 MHz** at **160 W**. Treat UV / high-core as
optional and A/B carefully — [token loops](../troubleshooting/vllm.md#repeating-exclamation-tokens).

## Slot power and PSU transients

Unlike many gaming cards, a **V620 can reach TDP from the PCIe slot** once it has enumerated.
That makes the **+12 V rail** and slot power delivery more sensitive than a 3080-class swap-in.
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
core (one host had been crashing with last logs at **~950–970 W** wall). Decode
barely moved (community ~**900** tok/s prefill / ~**100** t/s decode under that
cap — **Needs verify**, not a tok/s recipe). A **4×** host at **250 W**, no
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
([`docs/POWERCAP.md`](https://github.com/blivioniag/v620_toolbox/blob/master/powertuning/docs/POWERCAP.md))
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
| **Soft unlock** (`amd-v620-soft-unlock`) | 4-byte PowerPlay OD **capability** patch via QEMU `romfile=` — no flash, **keeps 72 CUs** | VM passthrough: expose OD clocks (core / VRAM) and power range **232–275 W**, or **170 W** with `--power-floor` |
| **W6800 VBIOS flash** | Permanent signed cross-flash | **Avoid** — drops V620 CUs (**72 → 54**). See [hardware](../setup/hardware.md) |

How soft unlock works (summary — follow the upstream README):

1. Guest kernel: `amdgpu.ppfeaturemask=0xffffffff`
2. Dump the card's own VBIOS from the guest (`/sys/kernel/debug/dri/*/amdgpu_vbios`)
3. Patch with `make_odcaps_rom.py` (sets OD caps 0–3 + ATOM checksum; **no ROMs shipped**). Optional `--power-floor 170` lowers the **232 W** OD minimum — upstream README (updated `#general` 10 Dec) only claims **170 W** as tested; the patcher refuses lower.
4. Attach as QEMU `romfile=` / Proxmox `hostpci…,romfile=` / libvirt `<rom file=…/>`
5. Verify `pp_od_clk_voltage` shows an `OD_RANGE`, then tune with sysfs / [`tools/v620`](https://github.com/Tamalero/amd-v620-soft-unlock/blob/main/tools/v620) / [LACT](https://github.com/ilya-zlobintsev/LACT)

The **120 W** floor on this page is still the `v620_toolbox` **kernel** path (`power1_cap_min`), not the soft-unlock OD range. `#general` (10 Dec): a **4×** host at **150 W** was using this wiki’s limiter, not the 170 W OD floor.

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
