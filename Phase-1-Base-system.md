# Phase 1: the base system

Phase 1 runs as root on the Arch live ISO. It asks you a handful of questions, then erases the disk you chose and installs a small, bootable Arch Linux on it: partitions, file system, the base packages, your user account and the boot loader. Unless you say no, the system is encrypted. The steps follow the official Arch installation guide. The code is in `jupiter/phase1.py`.

> [!WARNING]
> Nothing on any disk changes before step 17. From step 17 on, the disk you chose is erased. A disk you did not choose is never written to.

Some steps only happen on an encrypted system, some only on an unencrypted one, and some once for every extra data disk you chose. Those steps say so in their first words. What the encryption pieces are for is explained in [Disk encryption](Disk-encryption).

## Checks before anything is asked

1. **Is this the Arch live ISO?** If not, phase 1 stops: it only installs from the ISO.
2. **Was the ISO booted in UEFI mode?** If not, phase 1 stops. Reboot and choose the UEFI entry for the USB stick in the firmware's boot menu.
3. **Is something still mounted at `/mnt`?** If an earlier attempt left the new system mounted there, it is unmounted with `umount --recursive /mnt`.
4. **What state is Secure Boot in?** The installer reads this from the firmware. If the firmware is not in Setup Mode, it prints a notice that its Secure Boot keys cannot be enrolled now, and how to get into Setup Mode. If the firmware has no Secure Boot at all, it prints that an encrypted disk will ask for its passphrase at every boot. Either way the install goes on; these are notices, not errors.

## The questions

All questions are asked first, before anything is changed. If you just press Enter you get the default. An answer that is not accepted is asked again. For a yes-or-no question, anything starting with `y` means yes.

| # | You are asked | If you just press Enter | What is accepted |
|---|---|---|---|
| 5 | `Disk`, below a list of disks with their size and model | The first disk in the list | Only disks of at least 16 GiB with nothing mounted are listed. If there is none, phase 1 stops |
| 6 | `Encrypt <disk>? [Y/n]` | Yes | If you say no, questions 7 and 8 are skipped |
| 7 | `Passphrase for the disk`, then `Repeat it` | Nothing: you must type one | Any passphrase that is not empty, typed the same twice. *Only when encrypting* |
| 8 | For each other empty disk: `Erase and encrypt <disk> for data? [y/N]` | No | See "Data disks" below. *Only when encrypting* |
| 9 | `Hostname` | `archlinux` | Lower-case letters, digits and hyphens, at most 63 characters, not starting with a hyphen |
| 10 | `Username` | Nothing: you must type one | Lower-case letters, digits, `_` and `-`, at most 32 characters, starting with a letter or `_`. Not `greeter`, which the login screen uses, and not a name the system already has, such as `root` |
| 11 | `Password for <user>`, then `Repeat it` | Nothing: you must type one | Any password that is not empty, typed the same twice |
| 12 | `Password for root`, then `Repeat it` | Nothing: you must type one | The same |
| 13 | `Time zone` | `UTC` | A name from `timedatectl list-timezones`, such as `Europe/Berlin` |
| 14 | `Locale` | `en_US.UTF-8` | A UTF-8 locale, such as `de_DE.UTF-8` |
| 15 | `Keymap` | `us` | A name from `localectl list-keymaps`, such as `de-latin1`. It becomes the keyboard layout of the console, the login screen and the desktop |
| 16 | `Erase everything on <disk>? [y/N]` | No | If you do not say yes, the installer ends with `Nothing was changed.` |

**Data disks (question 8).** Besides the system disk, other disks in the computer can be set up as encrypted storage. The installer goes through every other disk of at least 1 GiB:

- A disk that already has a partition table or a file system on it, such as a Windows disk, or that has something mounted, is printed as `left alone` and is not asked about. To use such a disk, wipe it yourself first.
- For an empty disk it asks `Erase and encrypt <disk> for data? [y/N]`.
- If you say yes, it asks `Mount it at`, the folder where the disk will appear. The default is `/data` for the first one, `/data2` for the second, and so on. The folder must be a new one, written in lower-case letters, and must not be inside a folder the system itself uses, such as `/home`, `/etc` or `/var`.
- Then it asks `Erase everything on <disk>? [y/N]` for that disk. Only a yes here makes it a data disk.

## Preparing the disk

17. **The disk is wiped and split into two partitions**: a 1 GiB EFI system partition, which the computer boots from, and one partition over all the rest for the system.
    - Runs: `sfdisk --wipe always --wipe-partitions always <disk>`, then `udevadm settle` to wait for the new partitions to appear.
18. **Encrypted system only: the system partition is encrypted** with LUKS2, using your passphrase, and unlocked so the following steps can write to it. From here on, "the system partition" means the unlocked one, `/dev/mapper/root`.
    - Runs: `cryptsetup luksFormat --type=luks2`, then `cryptsetup open <partition> root`.
19. **The EFI system partition is formatted** as FAT32.
    - Runs: `mkfs.fat -F 32`.
20. **The system partition is formatted** as Btrfs.
    - Runs: `mkfs.btrfs --force`.
21. **Four Btrfs subvolumes are created**: `@` for the system, `@home` for home folders, `@log` for logs and `@pkg` for pacman's package cache. This is the layout Arch's own installer, archinstall, uses. Keeping them apart means a snapshot of the system does not include your files, the logs or the cache.
    - Runs: `btrfs subvolume create`.
22. **The subvolumes are mounted** under `/mnt`, where the new system is built, with zstd compression: `@` at `/mnt`, `@home` at `/mnt/home`, `@log` at `/mnt/var/log` and `@pkg` at `/mnt/var/cache/pacman/pkg`.
    - Runs: `mount --mkdir -o compress=zstd,subvol=<name>` for each.
23. **The EFI system partition is mounted** at `/mnt/boot`, readable by root only.
    - Runs: `mount --mkdir -o fmask=0077,dmask=0077`.

## Settings written before the packages

These files are written into the new system before any package is installed, because installing the kernel builds the boot image, and the boot image has to be built with these settings.

| # | File in the new system | What is written, and why |
|---|---|---|
| 24 | `/etc/mkinitcpio.conf.d/jupiter.conf` | The list of parts ("hooks") that go into the initramfs, the small system that starts first and finds the real one. Unencrypted: `HOOKS=(base udev autodetect microcode modconf keyboard block filesystems)`, the minimum needed to find the disk. Encrypted: `HOOKS=(systemd keyboard autodetect microcode modconf sd-vconsole block sd-encrypt filesystems)`, which can also unlock the disk and ask for the passphrase in your keyboard layout |
| 25 | `/etc/hostname` | Your hostname |
| 26 | `/etc/locale.conf` | `LANG=` and your locale: the system's language |
| 27 | `/etc/vconsole.conf` | `KEYMAP=` and your keymap, plus the matching layout for graphical programs (`XKBLAYOUT` and related lines), looked up in systemd's table of keymaps |
| 28 | `/etc/systemd/zram-generator.conf` | `[zram0]`, which turns on compressed swap in memory. There is no swap partition |
| 29 | `/etc/localtime` | A link to your time zone |
| 30 | `/etc/kernel/cmdline` | *Encrypted system only.* The options the kernel starts with: which file system is the root (`root=UUID=...`, `rootflags=subvol=@`), `rw`, `zswap.enabled=0` because zram is used instead, and `quiet loglevel=3` for a boot without scrolling messages |
| 31 | `/etc/mkinitcpio.d/linux.preset` | *Encrypted system only.* Tells mkinitcpio to build a single file, `/boot/EFI/Linux/arch-linux.efi`, that holds the kernel, the initramfs and the options from step 30. One file can be signed as a whole for Secure Boot |

## Data disks

These five steps happen once for each data disk you chose in question 8, and not at all if you chose none. The disk gets a short name made from its folder: `data` for `/data`.

32. **The disk is wiped and given one partition** over its whole size.
    - Runs: `sfdisk --wipe always --wipe-partitions always <disk>`.
33. **The partition is encrypted and unlocked**, with the same passphrase as the system disk.
    - Runs: `cryptsetup luksFormat` and `cryptsetup open`, as in step 18.
34. **A key file is created for it** on the system disk: 64 random bytes in `/etc/cryptsetup-keys.d/<name>.key`, readable by root only. Because the system disk is itself encrypted, the key file is only readable once that disk has been unlocked.
35. **The key file is added to the data disk** as a second way to unlock it, and marked as the one to try first. At boot the data disk is then unlocked with the key file, without asking you anything. The passphrase still works too.
    - Runs: `cryptsetup luksAddKey --new-key-slot=1`, then `cryptsetup config --key-slot=1 --priority=prefer`.
36. **The data disk is formatted** as Btrfs.
    - Runs: `mkfs.btrfs --force`.

## Installing the packages

37. **The installer looks at the hardware** to choose drivers: the processor's maker for microcode updates, and every graphics card in the computer. The table below shows what each one gets.
38. **Only if the only graphics card is a recent NVIDIA one**: three environment variables that Hyprland needs for NVIDIA's driver are written to `/etc/xdg/uwsm/env-hyprland`.
39. **The base system is installed** into `/mnt`. This is the long step. It also builds the first boot image.
    - Runs: `pacstrap -K /mnt` with the packages below.
    - Packages: `base`, `linux`, `mkinitcpio`, `linux-firmware`, `sof-firmware`, `btrfs-progs`, `zram-generator`, `networkmanager`, `sudo`, `git`, `python`, and the drivers from step 37. An encrypted system also gets `sbctl`, which handles Secure Boot keys, and `tpm2-tss`, which talks to the TPM.
40. **The mounts are recorded in `/etc/fstab`**, so the installed system mounts the same subvolumes and the EFI system partition at boot. Each data disk gets a line too, with options that let the boot go on if the disk is missing.
    - Runs: `genfstab -U /mnt`.
41. **Encrypted system only: `/etc/crypttab` is written.** It lists the encrypted disks to unlock at boot: the system partition, unlocked in the initramfs, and each data disk with its key file. A data disk that is missing is waited for 10 seconds and then skipped, so it never blocks the boot.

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

42. **The locale is generated**: your locale is switched on in `/etc/locale.gen`, then `locale-gen` runs.
43. **The hardware clock is set** from the current time, with `hwclock --systohc`.
44. **Your user is created**, with a home folder, as a member of the `wheel` group.
    - Runs: `useradd --create-home --groups wheel <user>`.
45. **Both passwords are set**, yours and root's, with `chpasswd`.
46. **The `wheel` group is allowed to use sudo**, so your user can. The rule `%wheel ALL=(ALL:ALL) ALL` is written to `/etc/sudoers.d/10-wheel`.
47. **Networking and time synchronisation are switched on** for every boot.
    - Runs: `systemctl enable NetworkManager systemd-timesyncd`.
48. **Each data disk is mounted at its folder, and the folder is given to your user**, so you can write to it without sudo.

## Making it bootable

49. **Encrypted system only: Secure Boot keys are created** for this system, with `sbctl create-keys`. They are kept in `/var/lib/sbctl`, which is on the encrypted disk.
50. **Encrypted system, and the firmware is in Setup Mode: the keys are enrolled** in the firmware, together with Microsoft's, which are needed for Windows and for the firmware of graphics cards. From then on the firmware only starts software signed with one of these keys. If the firmware is not in Setup Mode this step is skipped, and [phase 4](Phase-4-Dotfiles) tells you what to do. If enrolling fails, the installer warns and goes on.
    - Runs: `sbctl enroll-keys --microsoft`.
51. **Encrypted system only: the boot loader is signed** with the new keys. sbctl remembers this and signs it again after every update.
    - Runs: `sbctl sign --save` on systemd-boot.
52. **The boot loader, systemd-boot, is installed** on the EFI system partition and registered with the firmware.
    - Runs: `bootctl install`.
53. **Unencrypted system only: a boot menu entry is written**, `/boot/loader/entries/arch.conf`, naming the kernel, the initramfs and the same kernel options as in step 30. An encrypted system needs no entry: systemd-boot finds the single image from step 31 by itself.
54. **The boot menu is set not to wait**: `timeout 0` in `/boot/loader/loader.conf`. To see the menu, hold Space while the computer starts.
55. **Encrypted system only: the boot image is built again.** The one built in step 39 did not yet know which disk to unlock, and could not be signed because the keys did not exist yet. The new one, `/boot/EFI/Linux/arch-linux.efi`, is complete and signed.
    - Runs: `mkinitcpio --allpresets`.
56. **Encrypted system only: boot loader updates are switched on**, so that a newer systemd-boot is copied to the EFI system partition at the next boot after an update.
    - Runs: `systemctl enable systemd-boot-update.service`.

## The installer's copy

57. **The installer copies itself into your new home folder**, as `~/Jupiter-installer`, and makes it yours. After rebooting, you run phases 3 and 4 from there.

Phase 1 ends here. The new system stays mounted at `/mnt`, and [phase 2](Phase-2-Desktop) continues in it.

---

Previous: [Installing](Installing) · Next: [Phase 2: the desktop](Phase-2-Desktop)
