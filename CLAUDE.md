# kiro-bootloader-grub

Pacman hooks keeping a **GRUB** Kiro install bootable across upgrades.
Production package; the `-nemesis` variant is the development testbed.

## Layout
- `usr/bin/kiro-grub-is-active` — shared guard: exits 0 only when GRUB is the
  **live** bootloader (`/boot/efi/loader/loader.conf` absent AND
  `/boot/grub/grub.cfg` present). Both hooks call it.
- `usr/bin/kiro-grub-install` — firmware-aware `grub-install` wrapper; BIOS
  disk is **discovered** (`grub-probe` + `lsblk`), never hardcoded.
- `etc/pacman.d/hooks/*.hook` — installed to `/usr/share/libalpm/hooks/` by
  the PKGBUILD (build dir: `KIRO-PKG-BUILD-APPS/kiro-bootloader-grub`).

## Invariants — do not break
- The hooks MUST guard via `kiro-grub-is-active`. `grub` is part of archiso, so
  it is **always installed** — package presence proves nothing; key on the live
  bootloader. Without the guard the hooks would write a stray `grub.cfg` / grub
  EFI entry onto a systemd-boot system.
- Never hardcode a boot disk (`/dev/sda`). Resolve from where `/boot` lives — the
  whole point vs. the old ArcoLinux hook (works on sda/vda/nvme/mmcblk).
- The install hook re-uses the existing `EFI/<id>` on the ESP; do not pass a fixed
  `--bootloader-id` that could create a duplicate UEFI entry.

## Lifecycle
Shipped in the ISO `packages.x86_64`; `kiro_final` removes it together with
`grub` on systemd-boot installs (it `depends=grub`), keeps it on BIOS /
UEFI-GRUB. Audited by `kiro-audit`'s GRUB boot-safety check.
