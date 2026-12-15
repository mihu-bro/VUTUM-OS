# VutumOS — Goal & Status

> Publisher: MIHU BRO  
> Updated: 2026-12-15

## Mission
Personal hyper-performance Arch-based OS. Core first, GUI later.

## Completed core work
- Performance cmdline + sysctl + ZRAM + I/O udev
- Boot lightened
- Tools: vutum-status, vutum-perf, vutum-test

## This batch (6 items)

1. [x] Post-install performance script → `vutum-post-install`
2. [x] Network stability → NetworkManager + iwd configs
3. [x] Power profiles → `power-profiles-daemon` + `vutum-power`
4. [x] Logging helpers → journald tweak + `vutum-logs`
5. [x] Guided installer → `vutum-install` (Btrfs layout, destructive)
6. [x] Btrfs snapshot helpers → snapper package + `vutum-snapshot`

## Important notes
- `vutum-install` **erases the target disk**. Type YES / DESTROY deliberately.
- Installer is guided CLI, not a full polished GUI installer.
- Snapper full workflow is completed during install on real Btrfs root.
- Always run `vutum-test` on live ISO before using installer.

## Commands
```bash
vutum-test              # full live test report
vutum-status            # status overview
vutum-power status      # power profile
vutum-logs              # recent errors
vutum-install           # guided disk install (DANGEROUS)
vutum-snapshot list     # on installed system
vutum-post-install      # re-apply performance defaults
```

## Next after testing
- Harden/fix installer edge cases
- Rollback documentation / easy recovery path
- Then GUI (Hyprland)

## Installer update (dual-boot)
- Mode 1: Dual-boot (use existing EFI + chosen root partition; does not wipe whole disk)
- Mode 2: Full-disk erase (optional)
- Minimum root size enforced: 25G (recommended 40G+)
- os-prober enabled for detecting other OS in GRUB
