# Changelog

## 2026.06.08

### What Changed
- **Initial production release of `kiro-bootloader-grub`** — promoted from the
  `-nemesis` development variant after validation on VirtualBox (BIOS, `sda`),
  QEMU (BIOS, `vda`), and worf bare metal. Pacman hooks that keep a GRUB Kiro
  install bootable across `grub`/kernel upgrades, closing the classic Arch
  `grub_*` symbol brick (a `grub` upgrade refreshes `/boot/grub` modules but not
  the on-disk boot image until `grub-install` re-runs).

### Technical Details
- Two hooks installed to `/usr/share/libalpm/hooks/`:
  - `kiro-grub-install.hook` — `Type=Package`, `Target=grub`; runs
    `/usr/bin/kiro-grub-install` to re-flash the boot image on grub upgrade.
  - `kiro-grub-mkconfig.hook` — runs `grub-mkconfig`. Kernels matched by the
    file every kernel installs (`Type=Path`, `Target=usr/lib/modules/*/vmlinuz`)
    so it catches every kernel variant with no list to maintain; a second
    `Type=Package` trigger covers `grub` + microcode.
- `/usr/bin/kiro-grub-is-active` — shared guard both hooks call: acts only when
  GRUB is the **live** bootloader (`loader.conf` absent AND `grub.cfg` present),
  *not* on whether the `grub` package is installed (`grub` is part of archiso, so
  it is always present). On systemd-boot the hooks fire but guard-exit to a no-op.
- `/usr/bin/kiro-grub-install` discovers the target rather than assuming
  `/dev/sda`: UEFI uses `--efi-directory=/boot/efi` and re-uses the existing
  `EFI/<id>`; BIOS resolves the boot disk via `grub-probe` + `lsblk -no pkname`
  (handles `vda`/`nvme*`/`mmcblk*` and RAID).
- Helper scripts intentionally off the Kiro flow-script template (no banner
  logging / sleep-on-error — they run inside a pacman hook).
- Lifecycle: shipped in the ISO `packages.x86_64`; `kiro_final` removes it with
  `grub` on systemd-boot installs (it `depends=grub`), keeps it on BIOS/UEFI-GRUB.

### Files
- `usr/bin/kiro-grub-is-active`, `usr/bin/kiro-grub-install`
- `etc/pacman.d/hooks/kiro-grub-install.hook`, `etc/pacman.d/hooks/kiro-grub-mkconfig.hook`
- `README.md`, `CHANGELOG.md`, `CLAUDE.md`
