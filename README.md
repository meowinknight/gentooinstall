# gentoo-install

A menu-driven Gentoo Linux installer for 64-bit PCs, in the spirit of `archinstall`. Boot a Gentoo live medium, run one script, pick your options, and it does the rest of the Handbook.

> **Status: new, and not yet tested through a complete installation.** The menus, partitioning and configuration logic have been tested, but try it in a virtual machine before using it on a real computer. It can erase whole disks.

## Use

Boot the [Gentoo minimal ISO or LiveGUI](https://www.gentoo.org/downloads/), connect to the internet (`net-setup` or `nmtui` help with Wi-Fi), then as root:

```sh
git clone https://github.com/meowinknight/gentooinstall
cd gentooinstall
./gentoo-install
```

Nothing is written to any disk until you choose **Install**, review the summary and type `yes`.

| Option | Effect |
| --- | --- |
| `--dry-run` | Go through the menus, then print the commands and generated files without touching a disk |
| `--config FILE` | Start from a configuration saved in the menu |

## What you can choose

| Menu | Choices |
| --- | --- |
| Locale | Console keymap, desktop keyboard layout, locales, language, time zone, hardware clock |
| Mirror | CDN, the official mirror list by country, or your own |
| Disk | Erase a disk or use existing partitions; ext4, btrfs, xfs or f2fs; separate `/home`; LUKS2 encryption; swap file, partition or zram; TRIM |
| Base | OpenRC or systemd; standard, hardened or no-multilib |
| Packages | Binary packages or everything from source; packages to always compile; `-march`, `-O`, extra CFLAGS, LTO, parallel jobs, USE flags, graphics drivers, stable or testing, licenses |
| Kernel | Prebuilt (`gentoo-kernel-bin`), compiled with Gentoo's config (`gentoo-kernel`), or `gentoo-sources` with your own config and optional `menuconfig`; firmware; microcode; kernel options |
| Bootloader | GRUB (UEFI and BIOS), systemd-boot (UEFI) or none; detection of other systems |
| Accounts | Hostname, root password or locked root, any number of users, shells, `sudo` or `doas` |
| Network | NetworkManager, dhcpcd, iwd, systemd-networkd or none |
| Desktop | KDE Plasma, GNOME, Xfce, Cinnamon, MATE, LXQt, i3, Sway or none; login screen; PipeWire or PulseAudio |
| Services | SSH, cron, syslog, time sync, Bluetooth, printing, firewall, TLP, Docker, libvirt |
| Extra | Common packages from a list, plus any you type |

## When something fails

The installer stops at the failed step and offers to retry, open a shell so you can fix the problem, ignore it, or abort. After an abort, the new system stays mounted. Continue from the last unfinished step with:

```sh
chroot /mnt/gentoo /root/.gentoo-install/gentoo-install --chroot-stage
```

The log is `/tmp/gentoo-install.log` on the live system, and `/var/log/gentoo-install.log` on the installed one.

## Good to know

- Compiling a desktop from source takes many hours, sometimes days. Binary mode compiles only what has no matching binary package.
- Custom USE flags reduce how many binary packages match.
- Encryption covers the root filesystem. `/boot` is not encrypted.
- The stage 3 archive is unpacked only if it is signed by a Gentoo release key whose fingerprint is built into the script.
- Secure Boot is not set up. Turn it off in the firmware.
- Saved configurations never contain passwords. They are read as shell values, so load only files you trust.
- Hyprland is not offered because it is not in the main Gentoo repository.

## License

[MIT](LICENSE)
