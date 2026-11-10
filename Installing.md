# Installing

[Jupiter-installer](https://codeberg.org/skullduggery/Jupiter-installer) runs in four phases, written in Python with nothing beyond its standard library. Phases 1 and 2 run as root from the live ISO; 3 and 4 as your own user after rebooting.

```bash
# From the live ISO, as root: phases 1 and 2
curl -fsSL https://codeberg.org/skullduggery/Jupiter-installer/raw/branch/main/bootstrap.sh | bash
# After rebooting, as your user: phases 3 and 4
~/Jupiter-installer/bootstrap.sh
# Any phases, in the order given
~/Jupiter-installer/bootstrap.sh 4
```

`bootstrap.sh` updates the installer first (fast-forward only), then runs `python3 -m jupiter`. In a clone, `python3 -m jupiter [phase ...]` runs phases without updating.

## Phase 1: the base system

Runs from the live ISO, booted in UEFI mode. It erases the disk you pick and follows the Arch installation guide with archinstall's defaults:

- GPT with a 1 GiB EFI system partition at `/boot`, the rest Btrfs with `@`, `@home`, `@log` and `@pkg` subvolumes, zstd compressed
- swap on zram, systemd-boot, NetworkManager, CPU microcode
- a short boot: no boot menu wait, an initramfs that only finds the root, a quiet kernel ([Boot time](Boot-time))
- graphics drivers for the GPUs it finds: `nvidia-open` and `libva-nvidia-driver` for NVIDIA Turing and newer, plus the session variables Hyprland's wiki asks for when that is the only GPU
- your user, with sudo through `wheel`. Any free name but `greeter`, which the login screen runs as
- the keymap you pick, which is also the desktop's and the login screen's keyboard layout, as `localectl set-keymap` would make it

It asks every question first, and changes nothing until you confirm the disk. Skip it if you install Arch by hand or with archinstall. It leaves a copy of the installer in the new home, to run phases 3 and 4 from.

## Phase 2: the desktop

Installs `packages/core.txt`: Hyprland (started through uwsm), Quickshell, PipeWire, greetd and the apps the dotfiles use. Enables NetworkManager, Bluetooth, power-profiles-daemon, reflector's weekly mirrorlist refresh, the Wi-Fi rules of your time zone's country, the polkit agent and the SSH agent (gcr-ssh-agent). Masks systemd's TPM measurements, unless a disk holds a LUKS volume ([Boot time](Boot-time)). From the ISO it installs into `/mnt`, on an installed system through sudo.

## Phase 3: your packages

Installs `packages/pacman.txt` with pacman, and `packages/aur.txt` with paru, which is built first if it is missing. It shows paru's own PKGBUILD and asks before building it; paru then shows every package's PKGBUILD for review before building it. `aur.txt` starts with `wallust`, which the dotfiles' theming needs. Where ufw is installed, it lets KDE Connect in from local networks only (its own `KDEConnect` profile, for the private address ranges).

Building paru takes about 4 GB of memory, swap included. If the build fails, for that or any other reason, phase 3 skips the AUR packages and names them.

## Phase 4: the dotfiles

Clones [Jupiter-dotfiles](https://codeberg.org/skullduggery/Jupiter-dotfiles) into your home, and links every folder of its `.config/` into `~/.config/` and `.config/.zshrc` to `~/.zshrc`, moving whatever was in the way to `~/.dotfiles-backup/<time>/`. Then it:

- masks other notification daemons, which D-Bus would otherwise start in the shell's place
- renders the default theme, Oxocarbon-Dark, for kitty, nvim, Qt and GTK apps and the shell
- installs the dotfiles' system files (`scripts/install-system.sh`: udev rules, pacman hooks, the drop-ins that keep the session's services out of the login screen, and root's copy of the login screen's installer)
- installs the [login screen](Login-screen) and enables greetd, unless another display manager is enabled
- where fprintd finds a fingerprint reader, offers to enroll a finger and lets sudo take one; the lock screen takes it too, while logging in stays with the password, which unlocks the keyring
- makes zsh your login shell

It is safe to run again: it only does what is missing.

## When a package fails

A package that fails to install in phases 2 and 3, because it left the repositories or its AUR build broke, is skipped instead of stopping the install. The installer names it when it happens and again at the end, so you can install it later.
