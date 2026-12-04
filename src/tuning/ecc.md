# Disabling ECC (Pro VRAM)

This page answers how to turn off on-board ECC on a Pro Navi 21 card so `rocm-smi` shows the full 32 GB.

The procedure is from [lunnova's W6800 guide](https://lunnova.dev/articles/amdgpu-disabling-ecc/) (updated 2024-09-10): `amdgpu.ras_enable=0` and two reboots. Lunnova’s numbers are **30700 MiB → 32768 MiB**. That is **2068 / 32768 ≈ 6.3%**, which the article calls about 7%. Lunnova tested W6800 on 1–2 cards, not a V620. Treat the same steps on a V620 as something you confirm with `rocm-smi` on your card.

Lunnova’s article is the W6800 measurement: on-board ECC on, about **7%** of VRAM. Consumer RX 6800 / 6900 cards have **no ECC**. A V620 is the same Navi 21 generation; this wiki has not repeated a V620 `rocm-smi` log, so confirm the before/after totals on your card.

| ECC | Typical `rocm-smi` VRAM (32 GB Pro card) |
|---|---|
| **On** (factory default) | ~30 700 MiB (~30 GB) |
| **Off** | ~32 768 MiB (full 32 GB) |

That is about **2 GB** on a 32 GB card (lunnova’s W6800 numbers). Some people keep ECC on for bit-flip protection. A chat note that the extra VRAM held more MoE experts had no receipt and is not a speed recipe. Stress-test VRAM before you turn ECC off.

`#general` (Sep 23): **stress-test VRAM before turning ECC off.** One returned V620 only showed a
**single correctable ECC error** in `dmesg`; a Vulkan memtest-class load produced **many** errors in
minutes. Community: the extra **~2 GB is not worth it** if the card is already throwing ECC errors
— leave ECC **on** and RMA / replace. Do not treat a quiet `dmesg` as a clean card.

`#general` (Sep 26): **Flash-Next can surface ECC that a 27B serve does not.** One host only saw
correctable errors in `dmesg` while running Qwen3.8 Flash-Next; the same cards stayed quiet on
Qwen3.8-27B. A follow-up Vulkan memtest of about **5–8 minutes per GPU** (wait until temps
stabilize) was enough to catch a bad card that then started erroring immediately. A replacement
passed. Leave ECC **on** when `dmesg` reports errors even if a short 27B smoke looks fine.

## Check whether ECC is on

```bash
sudo dmesg | grep -i ecc
# "GECC is enabled"            → ECC is on
# "GECC is disabled"           → ECC is off (this is the line that matters)
# "MEM ECC is not presented"   → consumer card / no ECC

rocm-smi --showmeminfo vram
# lunnova, W6800: ~30700 MiB with ECC on, ~32768 MiB with ECC off
```

Lunnova’s second-boot log still contains `MEM ECC is active` **and** `GECC is disabled`, with full VRAM. Do not treat `MEM ECC is active` alone as “ECC is still on” after the second reboot.

## Linux: `amdgpu.ras_enable=0` (two reboots)

There is no Radeon control-panel toggle on Linux. The community path (lunnova, 6.x kernels) is:

1. Add the kernel parameter **`amdgpu.ras_enable=0`**.
2. Reboot **twice**, leaving the parameter in place both times.

**GRUB (Ubuntu / Debian / Fedora):**

```bash
# Ubuntu/Debian: edit GRUB_CMDLINE_LINUX_DEFAULT in /etc/default/grub
# Fedora: sudo grubby --update-kernel=ALL --args="amdgpu.ras_enable=0"
sudo nano /etc/default/grub
# …add amdgpu.ras_enable=0 to GRUB_CMDLINE_LINUX_DEFAULT, then:
sudo update-grub   # Ubuntu/Debian
# Fedora uses grubby above instead of update-grub
sudo reboot
```

After the **first** reboot, dmesg should mention that GECC will be disabled on the next boot:

```text
GECC will be disabled in next boot cycle if set amdgpu_ras_enable and/or amdgpu_ras_mask to 0x0
```

Reboot again. On the **second** boot you want:

```text
amdgpu: GECC is disabled
```

and `rocm-smi --showmeminfo vram` should report the full ~32 768 MiB.

**To turn ECC back on:** remove the kernel parameter and reboot twice.

> An older `amdgpu-no-ecc.patch` is **not** needed on 6.x kernels. Keep it only if you are still on 5.x
> and the two-reboot path does nothing — details in
> [lunnova's article](https://lunnova.dev/articles/amdgpu-disabling-ecc/).

## Notes

- **Consumer gfx1030** (RX 6800 / 6800 XT / 6900 XT / 6950 XT): skip this page.
- **Secure Boot / signed kernels:** same caveats as [power tuning](./power.md) — unsigned module
  overrides will not load.
- This does **not** replace the [120 W power-cap patch](./power.md). ECC and the VBIOS power floor are
  independent.

## Related

- [Supported Hardware](../setup/hardware.md)
- [Power Tuning](./power.md)
- [Getting Started](../setup/getting-started.md)
