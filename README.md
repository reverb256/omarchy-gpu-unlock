# omarchy-gpu-unlock

Unified NVIDIA Tensor Core unlock manager for Omarchy. One tool bridges two
upstream projects and keeps the unlock alive across kernel and package updates:

| Backend | Upstream | Method | Covers |
| --- | --- | --- | --- |
| `uefi` (default) | [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) | UEFI pre-driver loader, chainloads the OS bootloader | GTX 16 / RTX 20 / RTX 30 / RTX 40, any bootloader, Secure Boot on or off, no kernel builds |
| `kmod` | [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) | `gpu_unlock` kernel module in a self-managed Omarchy kernel | Ampere, Ada, Turing, CMP; needs a kernel rebuild per `linux-omarchy` update |

`BACKEND=auto` picks `uefi` when every NVIDIA GPU is supported by
nv-uefi-unlocker (our Ampere and Ada fleet included), otherwise `kmod` when
supported. Set `BACKEND=uefi` or `BACKEND=kmod` in
`/etc/omarchy-gpu-unlock.conf` to override.

## How it works

`bin/omarchy-gpu-unlock` is the single entry point:

1. **`install`** detects GPUs, Secure Boot and bootloader. For the `uefi`
   backend it builds a layout from a pinned official release (or takes a
   prebuilt one), verifies the upstream loader SHA-256, signs the loader with
   the host's `sbctl` `db` key (`sbsign` + `sbverify`), writes a pristine
   root-only cache under `/var/lib/omarchy-gpu-unlock/nv-uefi/`, copies the
   assets and signed loader to the ESP, stages the stable rollback layout
   (`/boot/EFI/nvunlock/<version>-rollback/`), records SHA-256 hashes, creates
   the `NVUnlock` UEFI entry, clears any systemd-boot `LoaderEntryDefault` /
   `LoaderEntryOneShot` override, and arms a **one-shot test boot**
   (`efibootmgr -n <NVUnlock>`). The `kmod` backend builds or verifies the
   custom kernel, module, initramfs and `gpu-unlock.conf` entry and arms
   `bootctl set-oneshot gpu-unlock.conf`.
2. **First reboot.** The one-shot path runs. The normal bootloader entry stays
   in place behind it.
3. **Automatic commit.** `omarchy-gpu-unlock-autocommit.service` runs
   `verify --commit --auto` after boot. For `uefi` it checks that
   `/boot/loader.log` is from this boot, shows a completed transaction, all
   target GPUs were processed and `SS0=0x88888888` is live, the loader
   signature verifies against the current `db` cert, the chain target exists
   and the ESP files match the manifest. On success it moves `NVUnlock` to the
   front of `BootOrder` and clears `BootNext`. For `kmod` it checks the
   `gpu_unlock.targets=` cmdline, loaded module, kernel log completion and
   signature, then sets `LoaderEntryDefault=gpu-unlock.conf`. If checks fail,
   stock boot order stays untouched.
4. **Updates.**
   - `uefi`: kernel updates do not affect the unlock. Pacman hook
     `96-omarchy-gpu-unlock-repair.hook` runs `repair` after `systemd-boot`,
     `limine` or `sbctl` upgrades; the repair service runs it on every boot.
     Repair restores missing or modified ESP files from the pristine cache,
     re-signs the loader if the `db` cert changed or the signature is invalid,
     recreates a missing `NVUnlock` entry and restores `BootOrder` priority.
     Firmware/CMOS resets of NVRAM are repaired on the next boot. If the
     firmware keeps resetting `BootOrder`, repair records the drift and
     `fix-bootorder` renumbers the entry (see below).
   - `kmod`: pacman hook `95-omarchy-gpu-unlock-rebuild.hook` runs
     `hook-rebuild` after each `linux-omarchy` upgrade. It syncs the matching
     `linux-omarchy` source from `omacom/omarchy-pkgs` (sparse clone, version
     matched commit, `makepkg --nobuild`), rebuilds the kernel, signed module,
     initramfs and entry, and keeps `gpu-unlock.conf` as the default. If sync
     or build fails, it falls back to the stock boot entry and logs the reason.
     The hook is a no-op while the active backend is `uefi`.

## Security model

- Release archives and loaders are pinned by SHA-256 to official
  `physicsdolphin/nv-uefi-unlocker` releases (`v2.3.0-rc6` active,
  `v2.2.1` stable rollback). A layout whose loader does not match the pinned
  upstream binary is rejected before signing.
- The loader is signed with the host's Secure Boot `db` key and verified with
  `sbverify`; Secure Boot is never disabled and no kernel looks weaker.
  If Secure Boot is enabled and `sbctl` keys are missing, install fails closed.
- On-disk layout files are root-only (`0600`/`0700`). The pristine copy and
  manifests live outside the ESP in root-only storage. The ESP remains
  root-writable by nature; keep the host trusted.
- Stock kernel entries and the rollback layout stay installed; `rollback`
  restores stock boot selection.
- The `kmod` path still embeds only Omarchy's module-signing cert, the stock
  build-time cert and this host's `db` cert in the custom kernel.

## Install

```sh
git clone https://github.com/reverb256/omarchy-gpu-unlock
cd omarchy-gpu-unlock
sudo install -Dm755 bin/omarchy-gpu-unlock /usr/local/sbin/omarchy-gpu-unlock
sudo install -Dm755 bin/omarchy-gpu-unlock-uefi-layout /usr/local/sbin/omarchy-gpu-unlock-uefi-layout
sudo install -Dm755 bin/omarchy-gpu-unlock-kernel-sync /usr/local/sbin/omarchy-gpu-unlock-kernel-sync
sudo install -Dm755 bin/omarchy-gpu-unlock-build /usr/local/sbin/omarchy-gpu-unlock-build
sudo install -Dm755 bin/certbundle.py /usr/local/sbin/certbundle.py
sudo install -Dm644 share/omarchy-gpu-unlock.conf /etc/omarchy-gpu-unlock.conf
```

Edit `/etc/omarchy-gpu-unlock.conf` if needed (`BACKEND`, `BUILD_USER`, `LINUX_SRC`,
`GPU_UNLOCK_SRC`, `UEFI_AUTO_RUN`, `UEFI_OUTPUT`, `UEFI_CONSOLE`, `UEFI_CHAIN_TARGET_DISK`). `UEFI_CHAIN_TARGET_DISK=<GPT part GUID>` pins the chainload volume on hosts with more than one ESP. `UEFI_CONSOLE=off`
hides the NVUnlock boot screen (`loader.log` keeps recording; keep auto-run armed). Then:

```sh
sudo omarchy-gpu-unlock install              # auto-detects backend, stages and arms one-shot test
# reboot
sudo omarchy-gpu-unlock verify --commit      # also runs automatically on first boot
sudo omarchy-gpu-unlock status
```

To use a prebuilt layout instead of downloading/building on the host:

```sh
sudo omarchy-gpu-unlock install --backend uefi \
  --layout-dir /path/to/rc5-layout --rollback-dir /path/to/221-layout
```

## Commands

| Command | Purpose |
| --- | --- |
| `status` | GPUs, detected backend, Secure Boot, bootloader, ESP, UEFI entries/order/BootNext, signature, files, services, last verify |
| `install [--backend auto\|uefi\|kmod] [--layout-dir DIR] [--rollback-dir DIR] [--no-arm] [--rebuild]` | Stage backend, sign, cache, install hooks/services, arm one-shot test boot |
| `verify [--commit]` | Check live boot evidence; `--commit` makes the unlock persistent |
| `repair [--auto]` | Restore files/signature/entry/BootOrder from cache and current state; record firmware reset of `BootOrder` |
| `fix-bootorder` | Recreate the `NVUnlock` entry with fresh `Boot####` numbers so firmware that resets `BootOrder` refreshes its default order |
| `rollback [--purge]` | Remove active boot selection (`--purge` removes files, hooks, units, state) |
| `hook-rebuild` | Pacman hook entry point for `linux-omarchy` upgrades (kmod only) |

## Firmware that resets BootOrder

Some firmware (AMI on MSI boards, Insyde on HP boards, and others) accepts
`BootOrder` writes and then puts its own default order back at the next power
on. The NVUnlock loader still boots once through `BootNext`, so the commit
succeeds, but the next normal boot returns to the old loader.

`repair` detects this. When `phase=committed` and the NVUnlock entry is not
first in `BootOrder`, it counts the boot, records `BootCurrent`, `BootOrder`
and the AMI `DefaultBootOrder` hint in state, and re-applies the order. After
two such boots, `status` and the log recommend the fix.

`fix-bootorder` recreates the NVUnlock `Boot####` entry with a fresh
firmware-assigned number, sets `BootOrder` to put it first, and deletes the old
entry. Affected firmware refreshes its private default order on the next boot
when the old entry is gone. The command uses standard UEFI operations only and
never writes vendor variables. Reboot after running it, then check `status`.

If the renumber does not stick, set `NVUnlock` first in firmware setup (on
MSI: `Settings > Boot > UEFI Hard Disk Drive BBS Priorities > Boot Option #1 >
NVUnlock > F10`).

Reference: [Reefy A/B EFI boot findings and
fix](https://github.com/reefyai/reefy/blob/main/docs/a-b-efi-boot-findings-and-fix.md)
(fresh-entry renumbering on AMI/MSI firmware).

## Rollback

```sh
sudo omarchy-gpu-unlock rollback          # stock boot selection, files kept
sudo omarchy-gpu-unlock rollback --purge  # remove backend files, hooks and state
```

Manual fallback: keep the normal boot entry ahead of `NVUnlock` in the
firmware boot menu, or use the stable `v2.2.1-rollback` layout staged at
`/boot/EFI/nvunlock/v2.2.1-rollback/`.

## Layout builder and kernel sync

- `bin/omarchy-gpu-unlock-uefi-layout --version v2.3.0-rc6 --families ga102,ad102 --chain-target '\EFI\systemd\systemd-bootx64.efi' --out DIR`
  downloads the pinned release, verifies SHA-256, and runs upstream
  `make-usbroot.sh` non-interactively (`tx.ini` with `chain_target`,
  `i_know_what_i_am_doing`, and optional `--output quiet|ultrafast` /
  `--console off`).
- `bin/omarchy-gpu-unlock-kernel-sync` points `LINUX_SRC` at a source tree that
  matches the installed `linux-omarchy` (fast path if it already matches;
  otherwise fetches the matching Omarchy PKGBUILD and patches and runs
  `makepkg --nobuild` as `BUILD_USER`).

## Upstream status notes (2026-12-29)

- `gpu-unlock` `3.0.0-beta` supports Ampere, Ada Lovelace and Turing; the
  desktop RTX 4060 (`10de:2882`) has open failure issue #413 (`-34`) and open
  fix PR #361. nv-uefi-unlocker documents first-hand `2882` success, which is
  why `auto` selects the `uefi` backend for RTX 40 hosts.
- Sources: [gpu-unlock](https://github.com/Zagitta/gpu-unlock),
  [nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker),
  [nv-uefi compatibility](https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/docs/compatibility.en.md).
