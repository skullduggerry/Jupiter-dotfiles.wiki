# Phase 1: the base system

Phase 1 runs as root on the Arch live ISO. It asks you a handful of questions, then erases the disk you chose and installs a small, bootable Arch Linux on it: partitions, file system, the base packages, your user account and the boot loader. Unless you say no, the system is encrypted. The steps follow the official Arch installation guide. The code is in `jupiter/phase1.py`.

> [!WARNING]
> Nothing on any disk changes before step 18. From step 18 on, the disk you chose is erased. A disk you did not choose is never written to.

Some steps only happen on an encrypted system, some only on an unencrypted one, and some once for every extra data disk you chose. Those steps say so in their first words. What the encryption pieces are for is explained in [Disk encryption](Disk-encryption).

## Before the questions

1. **Is this the Arch live ISO?** If not, phase 1 stops: it only installs from the ISO.
2. **Was the ISO booted in UEFI mode?** If not, phase 1 stops. Reboot and choose the UEFI entry for the USB stick in the firmware's boot menu.
3. **Is something still mounted at `/mnt`?** If an earlier attempt left the new system mounted there, it is unmounted with `umount --recursive /mnt`.
4. **You are asked for your keyboard layout, `Keymap`, and it is switched on at once.** This comes first so that every password and passphrase you type afterwards is typed in the same layout the computer will use when it asks for them at boot. Press Enter for `us`, or type a name from `localectl list-keymaps`, such as `de-latin1`. The layout also becomes the one for the login screen and the desktop.
   - Runs: `loadkeys <keymap>`. Over SSH or a serial cable this has no effect, and that is fine: there the characters arrive as your own computer typed them.
5. **The installer checks what state Secure Boot is in.** If the firmware is not in Setup Mode, it prints a notice that the Secure Boot keys cannot be enrolled now, and how to get into Setup Mode. If the firmware has no Secure Boot at all, it prints that an encrypted disk will ask for its passphrase at every boot. Either way the install goes on; these are notices, not errors.
6. **Anything an earlier attempt left open is closed.** If a previous run of phase 1 failed halfway, encrypted disks it had unlocked may still be open. They are closed again, so their disks can be erased afresh. The live ISO itself never opens an encrypted disk, so this only ever touches what the installer opened.
   - Runs: `cryptsetup close` for each.

## The questions

All questions are asked before anything is changed. If you just press Enter you get the default. An answer that is not accepted is asked again. For a yes-or-no question, anything starting with `y` means yes.

| # | You are asked | If you just press Enter | What is accepted |
|---|---|---|---|
| 7 | `Disk`, below a list of the disks with their size, model and what they hold | The disk, if only one is listed. With more than one there is no default, so that Enter can never pick the wrong disk | Disks of at least 16 GiB with nothing mounted. If there is none, phase 1 stops |
| 8 | `Encrypt <disk>? [Y/n]` | Yes | If you say no, questions 9 and 10 are skipped |
| 9 | `Passphrase for the disk`, then `Repeat it` | Nothing: you must type one | Any passphrase that is not empty, typed the same twice. *Only when encrypting* |
| 10 | For each other empty disk: `Erase and encrypt <disk> for data? [y/N]` | No | See "Data disks" below. *Only when encrypting* |
| 11 | `Hostname`, the computer's name on the network | `archlinux` | Lower-case letters, digits and hyphens, at most 63 characters, not starting with a hyphen |
| 12 | `Username` | Nothing: you must type one | Lower-case letters, digits, `_` and `-`, at most 32 characters, starting with a letter or `_`. Not `greeter`, which the login screen uses, and not a name the system already has, such as `root` |
| 13 | `Password for <user>`, then `Repeat it` | Nothing: you must type one | Any password that is not empty, typed the same twice |
| 14 | `Password for root`, then `Repeat it` | Nothing: you must type one | The same |
| 15 | `Time zone` | `UTC` | A name from `timedatectl list-timezones`, such as `Europe/Berlin` |
| 16 | `Locale`, the system's language and formats | `en_US.UTF-8` | A UTF-8 locale, such as `de_DE.UTF-8` |
| 17 | `Erase everything on <disk>? [y/N]` | No | If you do not say yes, the installer ends with `Nothing was changed.` |

**What a disk holds (question 7).** After each disk's size and model, the list shows in brackets what is on it: for example `(gpt, vfat, ntfs)` for a disk with Windows on it, or `(empty)`. A disk with something on it is still listed, as long as nothing on it is mounted, so read the list before you type a name.

**Data disks (question 10).** Besides the system disk, other disks in the computer can be set up as encrypted storage. The installer goes through every other disk of at least 1 GiB:

- A disk that already has a partition table or a file system on it, such as a Windows disk, or that has something mounted, is printed as `left alone` and is not asked about. To use such a disk, wipe it yourself first.
- There is one exception: a disk that an earlier, failed attempt from the same live session had already started to set up as a data disk is offered again, instead of being left alone.
- For an empty disk it asks `Erase and encrypt <disk> for data? [y/N]`.
- If you say yes, it asks `Mount it at`, the folder where the disk will appear. The default is `/data` for the first one, `/data2` for the second, and so on. The folder must be a new one, written in lower-case letters, and must not be inside a folder the system itself uses, such as `/home`, `/etc` or `/var`.
- Then it asks `Erase everything on <disk>? [y/N]` for that disk. Only a yes here makes it a data disk.

## Preparing the disk

18. **The disk is wiped and split into two partitions**: a 1 GiB EFI system partition, which the computer boots from, and one partition over all the rest for the system.
    - Runs: `sfdisk --wipe always --wipe-partitions always <disk>`, then `udevadm settle` to wait for the new partitions to appear.
19. **Encrypted system only: the system partition is encrypted** with LUKS2, using your passphrase, and unlocked so the following steps can write to it. From here on, "the system partition" means the unlocked one, `/dev/mapper/root`.
    - Runs: `cryptsetup luksFormat --type=luks2`, then `cryptsetup open <partition> root`.
20. **The EFI system partition is formatted** as FAT32.
    - Runs: `mkfs.fat -F 32`.
21. **The system partition is formatted** as Btrfs.
    - Runs: `mkfs.btrfs --force`.
22. **Four Btrfs subvolumes are created**: `@` for the system, `@home` for home folders, `@log` for logs and `@pkg` for pacman's package cache. This is the layout Arch's own installer, archinstall, uses. Keeping them apart means a snapshot of the system does not include your files, the logs or the cache.
    - Runs: `btrfs subvolume create`.
23. **The subvolumes are mounted** under `/mnt`, where the new system is built, with zstd compression: `@` at `/mnt`, `@home` at `/mnt/home`, `@log` at `/mnt/var/log` and `@pkg` at `/mnt/var/cache/pacman/pkg`.
    - Runs: `mount --mkdir -o compress=zstd,subvol=<name>` for each.
24. **The EFI system partition is mounted** at `/mnt/boot`, readable by root only.
    - Runs: `mount --mkdir -o fmask=0077,dmask=0077`.

## Settings written before the packages

These files are written into the new system before any package is installed, because installing the kernel builds the boot image, and the boot image has to be built with these settings.

| # | File in the new system | What is written, and why |
|---|---|---|
| 25 | `/etc/mkinitcpio.conf.d/jupiter.conf` | The list of parts ("hooks") that go into the initramfs, the small system that starts first and finds the real one. Unencrypted: `HOOKS=(base udev autodetect microcode modconf keyboard block filesystems)`, the minimum needed to find the disk. Encrypted: `HOOKS=(systemd keyboard autodetect microcode modconf sd-vconsole block sd-encrypt filesystems)`, which can also unlock the disk and ask for the passphrase in your keyboard layout |
| 26 | `/etc/hostname` | Your hostname |
| 27 | `/etc/locale.conf` | `LANG=` and your locale: the system's language |
| 28 | `/etc/vconsole.conf` | `KEYMAP=` and your keymap, plus the matching layout for graphical programs (`XKBLAYOUT` and related lines), looked up in systemd's table of keymaps |
| 29 | `/etc/systemd/zram-generator.conf` | `[zram0]`, which turns on compressed swap in memory. There is no swap partition |
| 30 | `/etc/localtime` | A link to your time zone |
| 31 | `/etc/kernel/cmdline` | *Encrypted system only.* The options the kernel starts with: which device is the root (`root=/dev/mapper/root`, the unlocked disk, never a file system's UUID, which an unencrypted disk could copy; `rootflags=subvol=@`), `rw`, `zswap.enabled=0` because zram is used instead, and `quiet loglevel=3` for a boot without scrolling messages |
| 32 | `/etc/mkinitcpio.d/linux.preset` | *Encrypted system only.* Tells mkinitcpio to build a single file, `/boot/EFI/Linux/arch-linux.efi`, that holds the kernel, the initramfs and the options from step 31. One file can be signed as a whole for Secure Boot |

## Data disks

These steps happen once for each data disk you chose in question 10, and not at all if you chose none. The disk gets a short name made from its folder: `data` for `/data`.

33. **The disk is noted as one this session is erasing**, in `/run/jupiter-erased`, and then wiped and given one partition over its whole size. The note is what lets a rerun offer the disk again (see question 10); it disappears when the live ISO shuts down.
    - Runs: `sfdisk --wipe always --wipe-partitions always <disk>`.
34. **The partition is encrypted and unlocked**, with the same passphrase as the system disk.
    - Runs: `cryptsetup luksFormat` and `cryptsetup open`, as in step 19.
35. **A key file is created for it** on the system disk: 64 random bytes in `/etc/cryptsetup-keys.d/<name>.key`, readable by root only. Because the system disk is itself encrypted, the key file can only be read once that disk has been unlocked.
36. **The key file is added to the data disk** as a second way to unlock it, and marked as the one to try first. At boot the data disk is then unlocked with the key file, without asking you anything. The passphrase still works too.
    - Runs: `cryptsetup luksAddKey --new-key-slot=1`, then `cryptsetup config --key-slot=1 --priority=prefer`.
37. **The data disk is formatted** as Btrfs.
    - Runs: `mkfs.btrfs --force`.

## Installing the packages

38. **The installer looks at the hardware** to choose drivers: the processor's maker for microcode updates, and every graphics card in the computer. The table below shows what each one gets.
39. **Only if the only graphics card is a recent NVIDIA one**: three environment variables that Hyprland needs for NVIDIA's driver are written to `/etc/xdg/uwsm/env-hyprland`.
40. **The base system is installed** into `/mnt`. This is the long step. It also builds the first boot image.
    - Runs: `pacstrap -K /mnt` with the packages below.
    - Packages: `base`, `linux`, `mkinitcpio`, `linux-firmware`, `sof-firmware`, `btrfs-progs`, `zram-generator`, `networkmanager`, `sudo`, `git`, `python`, and the drivers from step 38. An encrypted system also gets `sbctl`, which handles Secure Boot keys, and `tpm2-tss`, which talks to the TPM.
41. **The mounts are recorded in `/etc/fstab`**, so the installed system mounts the same subvolumes and the EFI system partition at boot. Each data disk gets a line too, with options that let the boot go on if the disk is missing.
    - Runs: `genfstab -U /mnt`.
42. **Encrypted system only: `/etc/crypttab` is written.** It lists the encrypted disks to unlock at boot: the system partition, unlocked in the initramfs, and each data disk with its key file. A data disk that is missing is waited for 10 seconds and then skipped, so it never blocks the boot.

| Hardware found | Packages installed for it |
|---|---|
| Intel processor | `intel-ucode` |
| AMD processor | `amd-ucode` |
| Intel graphics | `mesa`, `vulkan-intel`, `intel-media-driver` |
| AMD graphics | `mesa`, `vulkan-radeon` |
| NVIDIA graphics, GTX 16 and RTX 20 series ("Turing") or newer | `nvidia-open`, `libva-nvidia-driver` |
| Older NVIDIA graphics | `mesa`, `vulkan-nouveau` |

## Setting up the new system

These commands run inside the new system, through `arch-chroot`.

43. **The locale is generated**: your locale is switched on in `/etc/locale.gen`, then `locale-gen` runs.
44. **The hardware clock is set** from the current time, with `hwclock --systohc`.
45. **Your user is created**, with a home folder, as a member of the `wheel` group.
    - Runs: `useradd --create-home --groups wheel <user>`.
46. **Both passwords are set**, yours and root's, with `chpasswd`.
47. **The `wheel` group is allowed to use sudo**, so your user can. The rule `%wheel ALL=(ALL:ALL) ALL` is written to `/etc/sudoers.d/10-wheel`.
48. **Networking and time synchronisation are switched on** for every boot.
    - Runs: `systemctl enable NetworkManager systemd-timesyncd`.
49. **The Wi-Fi you joined on the live ISO is carried over**, so the new system connects by itself after the reboot and phases 3 and 4 can download what they need. Each network you connected to with `iwctl` becomes a NetworkManager connection in `/etc/NetworkManager/system-connections/`, readable by root only. This works for ordinary home Wi-Fi: a network protected by a password (WPA), whose name contains only letters, digits, spaces, `_` and `-`. Other networks, such as company Wi-Fi with a user name, hidden networks or names with other characters, are not carried over; connect to them after the reboot with `nmtui`.
50. **Each data disk is mounted at its folder, and the folder is given to your user**, so you can write to it without sudo.

## Making it bootable

51. **Encrypted system only: Secure Boot keys are created** for this system, with `sbctl create-keys`. They are kept in `/var/lib/sbctl`, which is on the encrypted disk.
52. **Encrypted system, and the firmware is in Setup Mode: the keys are enrolled** in the firmware, together with Microsoft's, which are needed for Windows and for the firmware of graphics cards. From then on the firmware only starts software signed with one of these keys. If the firmware is not in Setup Mode this step is skipped, and [phase 4](Phase-4-Dotfiles) tells you what to do. If enrolling fails, the installer warns and goes on.
    - Runs: `sbctl enroll-keys --microsoft`.
53. **Encrypted system only: the boot loader is signed** with the new keys. sbctl remembers this and signs it again after every update.
    - Runs: `sbctl sign --save` on systemd-boot.
54. **The boot loader, systemd-boot, is installed** on the EFI system partition and registered with the firmware as "Linux Boot Manager", first in the order the firmware tries. On a computer with Windows on another disk, systemd-boot does not list Windows: start Windows from the firmware's own boot menu instead (see [Installer troubleshooting](Installer-troubleshooting#after-the-install)).
    - Runs: `bootctl install`.
55. **Unencrypted system only: a boot menu entry is written**, `/boot/loader/entries/arch.conf`, naming the kernel, the initramfs and the same kernel options as in step 31. An encrypted system needs no entry: systemd-boot finds the single image from step 32 by itself.
56. **The boot menu is set not to wait**: `timeout 0` in `/boot/loader/loader.conf`. To see the menu, hold Space while the computer starts.
57. **Encrypted system only: the boot image is built again.** The one built in step 40 did not yet know which disk to unlock, and could not be signed because the keys did not exist yet. The new one, `/boot/EFI/Linux/arch-linux.efi`, is complete and signed.
    - Runs: `mkinitcpio --allpresets`.
58. **Encrypted system only: boot loader updates are switched on**, so that a newer systemd-boot is copied to the EFI system partition at the next boot after an update.
    - Runs: `systemctl enable systemd-boot-update.service`.

## The installer's copy

59. **The installer copies itself into your new home folder**, as `~/Jupiter-installer`, and makes it yours. After rebooting, you run phases 3 and 4 from there.

Phase 1 ends here. The new system stays mounted at `/mnt`, and [phase 2](Phase-2-Desktop) continues in it.

---

Previous: [Installing](Installing) · Next: [Phase 2: the desktop](Phase-2-Desktop)
