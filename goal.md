# VutumOS --- Project Goal & Status

> **Project:** VutumOS  
> **Publisher:** MIHU BRO  
> **Base:** Arch Linux  
> **Kernel:** linux-cachyos  
> **Last updated:** 2026-12-13

## Mission
Personal, highly customized Arch-based OS with full system control, performance focus, and later custom GUI (Hyprland).

## Current Technical Stack
| Layer              | Technology       | Status      |
|--------------------|------------------|-------------|
| Base               | Arch Linux       | Selected    |
| Kernel             | linux-cachyos    | Selected    |
| Init               | systemd          | Selected    |
| Memory             | ZRAM             | Pending     |
| ISO framework      | Archiso          | In progress |
| Desktop            | Hyprland         | Later       |

## Actual File State (from VUTUM-OS.zip - 2026-12-13)

### Present
- packages.x86_64 contains `linux-cachyos`
- pacman.conf has [cachyos] repo
- Basic airootfs structure
- efiboot + partial syslinux + grub present

### Missing / Broken
- Branding still default Arch Linux
- All bootloader entries still point to `vmlinuz-linux` and `initramfs-linux.img`
- No ZRAM configuration
- hostname = archiso
- mkinitcpio still using xz compression
- No custom splash / logo applied yet

## Change Log

### 2026-12-13
- Received VUTUM-OS.zip from user
- Confirmed packages.x86_64 already has linux-cachyos
- Identified critical mismatch: bootloader configs still reference old kernel names
- Identified missing branding and ZRAM
- Starting fixes from core boot path + branding


### 2026-12-13 (Continued) — Core Branding + Boot Path Fix

**Changes made:**

1. **profiledef.sh**
   - iso_name → `vutum`
   - iso_label → `VUTUM_YYYYMM`
   - iso_publisher → `MIHU BRO`
   - iso_application → `VUTUM OS Live/Rescue System`
   - install_dir → `vutum`

2. **hostname**
   - Changed from `archiso` → `vutum`

3. **Bootloader kernel paths** (critical fix)
   - All references to `vmlinuz-linux` → `vmlinuz-linux-cachyos`
   - All references to `initramfs-linux.img` → `initramfs-linux-cachyos.img`
   - Updated in:
     - efiboot/loader/entries/01-archiso-linux.conf
     - efiboot/loader/entries/02-archiso-speech-linux.conf
     - syslinux/archiso_pxe-linux.cfg
     - grub/grub.cfg
     - grub/loopback.cfg

4. **Branding text**
   - "Arch Linux" → "VUTUM OS" in boot menus
   - motd updated

**Still pending:**
- ZRAM configuration
- mkinitcpio compression (still xz)
- Full syslinux files (some were missing in zip)
- Actual ISO build + QEMU test
- CachyOS keyring inside airootfs (may be needed)


### 2026-12-13 — ZRAM + mkinitcpio zstd

**ZRAM added:**
- Package added to `packages.x86_64`: `zram-generator`
- Config created: `airootfs/etc/systemd/zram-generator.conf`
  ```
  [zram0]
  zram-size = min(ram / 2, 8192)
  compression-algorithm = zstd
  swap-priority = 100
  ```
- This creates compressed swap using up to half of RAM (max 8GB) with zstd

**mkinitcpio compression changed:**
- File: `airootfs/etc/mkinitcpio.conf.d/archiso.conf`
- `COMPRESSION="xz"` + `COMPRESSION_OPTIONS=(-9e)` → `COMPRESSION="zstd"` + `COMPRESSION_OPTIONS=(-19)`
- Faster decompression at boot (important for fast boot goal)

**Note:** These are configuration changes only. Actual runtime behavior must be verified after ISO build + boot test.


### 2026-12-13 — Package expansion (Core + Performance)

Added to `packages.x86_64`:

**Critical for CachyOS:**
- linux-cachyos-headers
- cachyos-keyring
- cachyos-mirrorlist

**Performance / Stability:**
- zstd
- irqbalance
- earlyoom

**Network improvement:**
- iwd (modern Wi-Fi backend)

**Useful tools:**
- reflector
- btop
- git
- curl
- wget

Still keeping the list relatively lean. No GUI packages added.
Services (irqbalance, earlyoom, iwd, NetworkManager) enabling will be handled later after first successful boot test.


### 2026-12-13 — Services + CachyOS mirrorlist

**CachyOS mirrorlist:**
- Created `airootfs/etc/pacman.d/cachyos-mirrorlist`
- Updated `pacman.conf` to use `Include = /etc/pacman.d/cachyos-mirrorlist`

**Services to enable (live system):**
- NetworkManager.service
- iwd.service
- irqbalance.service
- earlyoom.service
- sshd.service
- pacman-init.service
- choose-mirror.service
- systemd-resolved.service

**Important note:**
In this environment symbolic links could not be created properly.
On your real Arch / WSL build machine, run this once before building ISO:

```bash
cd /path/to/vutum-os
WANTS=airootfs/etc/systemd/system/multi-user.target.wants
rm -f $WANTS/*
ln -sf /usr/lib/systemd/system/NetworkManager.service $WANTS/
ln -sf /usr/lib/systemd/system/iwd.service $WANTS/
ln -sf /usr/lib/systemd/system/irqbalance.service $WANTS/
ln -sf /usr/lib/systemd/system/earlyoom.service $WANTS/
ln -sf /usr/lib/systemd/system/sshd.service $WANTS/
ln -sf /usr/lib/systemd/system/pacman-init.service $WANTS/
ln -sf /usr/lib/systemd/system/choose-mirror.service $WANTS/
ln -sf /usr/lib/systemd/system/systemd-resolved.service $WANTS/
```

systemd-networkd has been removed from enabled services to avoid conflict with NetworkManager.

