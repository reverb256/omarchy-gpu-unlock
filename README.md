# omarchy-gpu-unlock

Build and maintain a [gpu-unlock](https://github.com/Zagitta/gpu-unlock) kernel
on Omarchy under UEFI Secure Boot.

Omarchy's signed `linux-omarchy` kernels trust only their built-in keys for
module signatures (the build-time key and Omarchy's module-signing key). They
ignore MOK and the UEFI `db` keyring for module verification, so a DKMS-signed
`gpu_unlock` is refused under Secure Boot. Omarchy's module-signing policy
covers hardware enablement, not performance modules.

This repo follows the alternative in `omarchy-pkgs` `docs/kernel-modules.md`
(option 2): a self-managed kernel signed by your own Secure Boot `db` key, with
its own boot entry outside `omarchy-boot-sync`.

Status: built and checked at build level on zephyr (RTX 3090) and nexus
(RTX 3060 Ti) with linux-omarchy 1:7.3.11-1. Reboot test pending.

## What it does

`bin/omarchy-gpu-unlock-build`:

1. Writes the kernel trusted-cert bundle `certs/omarchy-modules.pem` with:
   Omarchy's module-signing certificate, the stock kernel's build-time signing
   certificate (extracted from the stock `vmlinuz`, so the installed in-tree
   modules still verify) and this host's Secure Boot `db` certificate.
2. Builds `bzImage` from the configured Omarchy kernel source.
3. Builds `gpu_unlock.ko` for the same kernel release, signs it with the `db`
   key, installs it to `/usr/lib/modules/<kver>/extra/gpu_unlock.ko.zst`,
   runs `depmod`, and removes it again after the initramfs build so stock
   Omarchy images stay clean.
4. Builds the initramfs with mkinitcpio and gpu-unlock's own
   `zz-gpu-unlock.conf` drop-in (module order, overrides hook, firmware).
5. Signs `vmlinuz` with `sbctl`, installs `/boot/gpu-unlock/vmlinuz` and
   `/boot/gpu-unlock/initramfs.img`, and writes the systemd-boot entry
   `/boot/loader/entries/gpu-unlock.conf` with `gpu_unlock.targets=<TARGETS>`.

The stock Omarchy entry stays the default. Hold Space at boot and pick
"Omarchy (gpu-unlock)".

## Requirements

- Omarchy with Secure Boot enabled and `sbctl` keys enrolled
  (`/var/lib/sbctl/keys/db/db.key` and `db.pem`).
- A configured Omarchy `linux-omarchy` source tree that matches the installed
  `linux-omarchy` package (same release string). The custom kernel must keep
  the stock release string: it loads the stock module tree, and with
  `CONFIG_MODVERSIONS` off, `vermagic` must match the stock modules exactly.
- gpu-unlock 3.0.0-beta source (branch `3.0.0-beta`). Install its runtime
  pieces once as described in its README: the 610.43.03 firmware, overrides,
  modprobe.d file and the mkinitcpio drop-in (`zz-gpu-unlock.conf`). Do not
  rely on a DKMS-built module; this script builds, signs and installs its own
  copy in `extra/`.
- Build tools: gcc, make, binutils, zstd, openssl, python3, sbctl,
  sbsigntools, mkinitcpio.

## Install

```sh
git clone https://github.com/reverb256/omarchy-gpu-unlock
cd omarchy-gpu-unlock
sudo install -Dm755 bin/omarchy-gpu-unlock-build /usr/local/sbin/omarchy-gpu-unlock-build
sudo install -Dm755 bin/certbundle.py /usr/local/sbin/certbundle.py
sudo install -Dm644 share/omarchy-gpu-unlock.conf /etc/omarchy-gpu-unlock.conf
```

Edit `/etc/omarchy-gpu-unlock.conf` and set `LINUX_SRC` and `GPU_UNLOCK_SRC`.

Run the first build as root (the kernel build takes several minutes):

```sh
sudo omarchy-gpu-unlock-build
```

Reboot and pick "Omarchy (gpu-unlock)" in the boot menu (hold Space).

## Verify after reboot

```sh
cat /proc/cmdline | grep -o 'gpu_unlock.targets=[^ ]*'
lsmod | grep gpu_unlock
sudo journalctl -k -b | grep -i gpu_unlock
lspci -nnk -s <PCI BDF>
cat /proc/sys/kernel/tainted
```

The module log should show the target card unlocked. `tainted` 4096 is the
normal out-of-tree module bit. To make the entry the persistent default,
run `sudo bootctl set-default gpu-unlock.conf` after the test passes, and
install the pacman hook first so kernel upgrades rebuild the entry.

## Kernel updates

The custom kernel must be rebuilt for every `linux-omarchy` upgrade: the old
module tree is removed and the new modules carry a new `vermagic`.

Install the pacman hook to rebuild after each `linux-omarchy` upgrade:

```sh
sudo install -Dm644 share/pacman-hook/95-omarchy-gpu-unlock-rebuild.hook \
  /usr/share/libalpm/hooks/95-omarchy-gpu-unlock-rebuild.hook
```

The hook runs synchronously inside the pacman transaction and takes several
minutes. It needs `LINUX_SRC` to point at a source tree that already matches
the newly installed kernel; if it does not, the hook fails and you rebuild
after updating the source. Omit the hook if you prefer longer rebuilds only
when you choose.

## Why the entry is outside omarchy-boot-sync

`omarchy-boot-sync` publishes only kernels signed by Omarchy's CA and removes
entries in its namespace (`omarchy-<id>-*.conf`, `/boot/omarchy-<id>/*`) that
are not in its list. A kernel signed with your own `db` key would be removed
on the next sync. `gpu-unlock.conf` and `/boot/gpu-unlock/` are not in that
namespace and stay untouched.

## Rollback

```sh
sudo rm -f /boot/loader/entries/gpu-unlock.conf
sudo rm -rf /boot/gpu-unlock
sudo rm -f /usr/lib/modules/<kver>/extra/gpu_unlock.ko.zst
```

## Not yet

- Reboot test results.
- Automated kernel-source sync for new releases.
- Omarchy shell plugin front-end (`~/.config/omarchy/plugins/`) for status and
  actions.
