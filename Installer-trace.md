# Installer trace

Every step of [Jupiter-installer](https://codeberg.org/skullduggery/Jupiter-installer), in the order the code runs it: what is asked or done, the command or file, and what it leaves on the system. The overview is in [Installing](Installing).

| Section | Code | Run by, from |
|---|---|---|
| [Bootstrap](#bootstrap) | `bootstrap.sh` | whoever starts it |
| [The runner](#the-runner) | `jupiter/__main__.py`, `jupiter/common.py` | the same |
| [Phase 1: the base system](#phase-1-the-base-system) | `jupiter/phase1.py`, `jupiter/secureboot.py` | root, from the live ISO |
| [Phase 2: the desktop](#phase-2-the-desktop) | `jupiter/phase2.py`, `packages/core.txt` | root from the live ISO, or your user on an installed system |
| [Phase 3: your packages](#phase-3-your-packages) | `jupiter/phase3.py`, `packages/pacman.txt`, `packages/aur.txt` | your user, on the installed system |
| [Phase 4: the dotfiles](#phase-4-the-dotfiles) | `jupiter/phase4.py`, `jupiter/config.py`, `jupiter/keyring.py`, `jupiter/tpm.py`, and the dotfiles' `scripts/install-system.sh` and `scripts/install-greeter.sh` | your user, on the installed system |

Steps are numbered by phase (0 is what runs before any phase). `<disk>`, `<user>` and the like stand for your answers.

## Bootstrap

`bootstrap.sh`, which fetches the installer and starts it.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 0.1 | Called as `bootstrap.sh check`, `lint` or `test`: hands over to the checks and does nothing below | `check.sh`, next to `bootstrap.sh`, with the same arguments | Nothing; the clones are not updated ([Development](Development)) |
| 0.2 | Decide where the installer is: the clone `bootstrap.sh` is in, or, piped from curl, a folder in the home named after the repo | `INSTALLER_REPO`, by default `https://codeberg.org/skullduggery/Jupiter-installer.git` | Nothing yet. From the live ISO that folder is `/root/Jupiter-installer` |
| 0.3 | Install git if it is missing (the live ISO has Python, not git) | `pacman -Sy --noconfirm git` | git, on the system it runs on |
| 0.4 | Update the installer if the folder is a git clone. If that fails (offline, or commits its origin lacks), say so and run it as it is | `git pull --ff-only` | The installer at its origin's latest commit, or unchanged |
| 0.5 | Otherwise clone it, unless the folder already holds the installer | `git clone <repo> <folder>` | The clone |
| 0.6 | Start the installer from its folder, reading answers from the terminal (piped from curl, stdin is the script) | `python3 -m jupiter <arguments>`, with `/dev/tty` as stdin | The installer running |

## The runner

`python3 -m jupiter [phase ...]`, which `bootstrap.sh` starts and which runs the phases.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 0.7 | Read the phases to run, 1 to 4, in the order given. None given: 1 and 2 on the live ISO, 3 and 4 anywhere else | The live ISO is recognised by `/run/archiso` | Nothing |
| 0.8 | Refuse phase 3 or 4 as root, before any phase runs | | An error, and nothing changed |
| 0.9 | Run each phase in turn, printing `==> Phase <n>` before it | | What the phases below leave |
| 0.10 | A command fails: stop with `Failed: <the command>`. Ctrl+C: stop with exit status 130 | | The phases after it do not run; nothing is rolled back |
| 0.11 | However it ended, name the packages that were skipped ([When a package fails](Installing#when-a-package-fails)) | | `Failed to install and skipped: ...` |
| 0.12 | On the live ISO, after the phases ran: say what comes next. It does not unmount `/mnt` or reboot | | `Reboot, log in as your user and run ~/Jupiter-installer/bootstrap.sh for phases 3 and 4.` |

## Phase 1: the base system

Root, from the live ISO. The steps are the Arch installation guide's, with archinstall's defaults. Nothing on any disk changes before step 1.17, and a disk you do not choose is never written to or opened.

The system is encrypted unless you decline it (1.6). A step marked **Encrypted** runs only then, **Unencrypted** only otherwise, and **Data disk** once for each data disk you chose (1.8). How the pieces fit together is in [Disk encryption](Disk-encryption).

### Checks

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 1.1 | Stop unless this is the live ISO | `/run/archiso` | |
| 1.2 | Stop unless it was booted in UEFI mode | `/sys/firmware/efi` | |
| 1.3 | Unmount whatever an earlier run left at `/mnt` | `umount --recursive /mnt` | `/mnt` free |
| 1.4 | Read the firmware's Secure Boot state. Not in Setup Mode: say that the keys cannot be enrolled now, and how to get there. No Secure Boot at all: say that an encrypted system then asks for its passphrase at every boot. The install goes on either way | `SetupMode` and `SecureBoot` in `/sys/firmware/efi/efivars` | The state, for step 1.50 |

### Questions

A wrong answer is asked again. Enter takes the default in brackets, and a yes-or-no question takes anything starting with `y` as yes.

| # | Question | Default | Accepted |
|---|---|---|---|
| 1.5 | Disk, from a list with size and model | the first listed | A whole disk of 16 GiB or more with nothing on it mounted (`lsblk`). None: the phase stops |
| 1.6 | `Encrypt <disk>? [Y/n]` | yes | No skips 1.7 and 1.8 |
| 1.7 | **Encrypted.** Passphrase for the disk, typed twice | none | Not empty, the same both times |
| 1.8 | **Encrypted.** For every other disk of 1 GiB or more: `Erase and encrypt <disk> for data? [y/N]`, then `Mount it at`, then `Erase everything on <disk>? [y/N]`. A disk with a partition table or a file system (Windows', say) or anything mounted is listed as `left alone` and not asked about | no; `/data`, then `/data2` and so on | A mount point of lower-case folder names that is not in a folder the system owns (`/home`, `/var`, `/etc` and the like) and not another data disk's. Without the second yes the disk is left alone |
| 1.9 | Hostname | `archlinux` | Lower-case letters, digits and hyphens, at most 63, not starting with a hyphen |
| 1.10 | Username | none | Lower-case letters, digits, `_` and `-`, at most 32, starting with a letter or `_`. Not `greeter` (the login screen runs as it), nor an account the live ISO has, such as `root` |
| 1.11 | Password for `<user>`, typed twice | none | Not empty, the same both times |
| 1.12 | Password for `root`, typed twice | none | The same |
| 1.13 | Time zone | `UTC` | One of `timedatectl list-timezones` |
| 1.14 | Locale | `en_US.UTF-8` | A UTF-8 locale listed in the live ISO's `/etc/locale.gen` |
| 1.15 | Keymap | `us` | One of `localectl list-keymaps` |
| 1.16 | `Erase everything on <disk>? [y/N]` | no | No ends the installer: `Nothing was changed.` |

### Disk

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 1.17 | Wipe the disk and partition it, then wait for the device nodes | `sfdisk --wipe always --wipe-partitions always <disk>`, `udevadm settle`, `sfdisk --json <disk>` | A GPT with a 1 GiB EFI system partition and a Linux root partition over the rest |
| 1.18 | **Encrypted.** Encrypt the root partition and open it. The passphrase goes in on stdin | `cryptsetup luksFormat --type=luks2 --batch-mode --uuid=<new> --key-file=-`, then `cryptsetup open --key-file=- <partition> root` | LUKS2 with the passphrase in its first slot, open as `/dev/mapper/root`, which is "the root" in the steps below |
| 1.19 | Format the EFI system partition | `mkfs.fat -F 32` | FAT32 |
| 1.20 | Format the root | `mkfs.btrfs --force` | Btrfs |
| 1.21 | Create the subvolumes | `mount`, `btrfs subvolume create`, `umount` | `@`, `@home`, `@log`, `@pkg` |
| 1.22 | Mount the subvolumes | `mount --mkdir -o compress=zstd,subvol=<name>` | `@` at `/mnt`, `@home` at `/mnt/home`, `@log` at `/mnt/var/log`, `@pkg` at `/mnt/var/cache/pacman/pkg`, zstd compressed |
| 1.23 | Mount the EFI system partition | `mount --mkdir -o fmask=0077,dmask=0077` | It at `/mnt/boot`, readable by root alone |

### Settings

Written before the packages, so the kernel image that `pacstrap` builds already follows them. Paths are under `/mnt`.

| # | Step | File | Leaves |
|---|---|---|---|
| 1.24 | The initramfs's hooks | `/etc/mkinitcpio.conf.d/jupiter.conf` | Unencrypted: `HOOKS=(base udev autodetect microcode modconf keyboard block filesystems)`. Encrypted: `HOOKS=(systemd keyboard autodetect microcode modconf sd-vconsole block sd-encrypt filesystems)`, a systemd initramfs that opens the root and asks for the passphrase in your keymap, on any keyboard ([Boot time](Boot-time)) |
| 1.25 | The hostname | `/etc/hostname` | `<hostname>` |
| 1.26 | The language | `/etc/locale.conf` | `LANG=<locale>` |
| 1.27 | The keymap, and the X layout that goes with it, as `localectl set-keymap` would write it | `/etc/vconsole.conf`, from the live ISO's `/usr/share/systemd/kbd-model-map` | `KEYMAP=<keymap>`, and `XKBLAYOUT`, `XKBMODEL`, `XKBVARIANT`, `XKBOPTIONS` where the map has them: the desktop's and the login screen's keyboard layout |
| 1.28 | Swap on zram | `/etc/systemd/zram-generator.conf` | `[zram0]`, with zram-generator's defaults |
| 1.29 | The time zone | `/etc/localtime` | A link to `/usr/share/zoneinfo/<time zone>` |
| 1.30 | **Encrypted.** The kernel command line, which goes into the kernel image | `/etc/kernel/cmdline` | `root=UUID=<the Btrfs's> rootflags=subvol=@ rw zswap.enabled=0 quiet loglevel=3` |
| 1.31 | **Encrypted.** Have mkinitcpio build one unified kernel image and nothing else: no separate initramfs, no fallback image | `/etc/mkinitcpio.d/linux.preset` | The preset for `/boot/EFI/Linux/arch-linux.efi` |

### Data disks

**Data disk**: these five steps run for each disk chosen in 1.8, in the order asked. `<name>` is the mount point without its first slash and with `-` for the others: `data` for `/data`.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 1.32 | Wipe the disk and give it one partition | `sfdisk --wipe always --wipe-partitions always <disk>`, `udevadm settle`, `sfdisk --json <disk>` | A GPT with one Linux partition over the whole disk |
| 1.33 | Encrypt it with the same passphrase and open it | `cryptsetup luksFormat` and `cryptsetup open`, as in 1.18 | LUKS2, open as `/dev/mapper/<name>` |
| 1.34 | Make a key file for it on the encrypted system | `/mnt/etc/cryptsetup-keys.d/<name>.key`, 64 random bytes, mode 0400 in a folder of mode 0700 | A key only root can read, and only once the system's disk is open |
| 1.35 | Add the key file to the disk, in slot 1, tried first | `cryptsetup luksAddKey --batch-mode --pbkdf=pbkdf2 --pbkdf-force-iterations=1000 --new-key-slot=1 --key-file=- <partition> <key file>`, `cryptsetup config --key-slot=1 --priority=prefer` | The disk opens by its key file at boot, at no cost in time, or by the passphrase |
| 1.36 | Format it | `mkfs.btrfs --force --uuid=<new> /dev/mapper/<name>` | Btrfs |

### Packages

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 1.37 | Find the drivers this machine needs | `/proc/cpuinfo`, and the display devices in `/sys/bus/pci/devices` | The list in the table below |
| 1.38 | Only where NVIDIA's own driver is the only one chosen: the session variables Hyprland's wiki asks for | `/mnt/etc/xdg/uwsm/env-hyprland` | `LIBVA_DRIVER_NAME=nvidia`, `__GLX_VENDOR_LIBRARY_NAME=nvidia`, `NVD_BACKEND=direct`, exported for Hyprland by uwsm |
| 1.39 | Install the base system and the drivers | `pacstrap -K /mnt ...` | `base`, `linux`, `mkinitcpio`, `linux-firmware`, `sof-firmware`, `btrfs-progs`, `zram-generator`, `networkmanager`, `sudo`, `git`, `python`, the drivers, and a first kernel image. Encrypted, also `sbctl` and `tpm2-tss` |
| 1.40 | Record the mounts | `genfstab -U /mnt`, appended to `/mnt/etc/fstab`, then a line for each data disk | The four subvolumes and `/boot`, by UUID. A data disk: `UUID=<its Btrfs's> <mount point> btrfs compress=zstd,nofail,x-systemd.device-timeout=10s 0 0` |
| 1.41 | **Encrypted.** Say what to open at boot | `/mnt/etc/crypttab` | `root UUID=<its LUKS's> none discard,x-initrd.attach,tpm2-measure-pcr=yes`, opened in the initramfs. A data disk: `<name> UUID=<its LUKS's> /etc/cryptsetup-keys.d/<name>.key discard,nofail,x-systemd.device-timeout=10s`: if it is missing, the boot waits 10 seconds in the background and goes on without it |

| Found | Installed |
|---|---|
| An Intel CPU | `intel-ucode` |
| An AMD CPU | `amd-ucode` |
| An Intel GPU | `mesa`, `vulkan-intel`, `intel-media-driver` |
| An AMD GPU | `mesa`, `vulkan-radeon` |
| An NVIDIA GPU, Turing (device ID `0x1E00`) or newer | `nvidia-open`, `libva-nvidia-driver` |
| An older NVIDIA GPU | `mesa`, `vulkan-nouveau` |

Every GPU found gets its drivers; a GPU of another vendor gets none.

### System

Run inside the new system (`arch-chroot -S /mnt`).

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 1.42 | Generate the locale | Its line uncommented in `/etc/locale.gen`, then `locale-gen` | `<locale>` |
| 1.43 | Set the hardware clock from the system's | `hwclock --systohc` | `/etc/adjtime`, the hardware clock in UTC |
| 1.44 | Create your user | `useradd --create-home --groups wheel <user>` | `<user>`, in `wheel`, with a home |
| 1.45 | Set both passwords | `chpasswd`, fed on stdin | The passwords of `<user>` and `root` |
| 1.46 | Give `wheel` sudo | `/etc/sudoers.d/10-wheel`, mode 0440 | `%wheel ALL=(ALL:ALL) ALL` |
| 1.47 | Enable the network and time synchronisation | `systemctl enable NetworkManager systemd-timesyncd` | Both started at boot |
| 1.48 | **Data disk.** Mount it where it goes and give its top folder to your user | `mount --mkdir -o compress=zstd /dev/mapper/<name> /mnt<mount point>`, `chown <user>: <mount point>` | A folder you can write to |

### Boot loader

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 1.49 | **Encrypted.** Make Secure Boot keys of the system's own | `sbctl create-keys`, in the new system | The keys, in `/var/lib/sbctl` |
| 1.50 | **Encrypted**, and the firmware is in Setup Mode (1.4): enrol the keys, Microsoft's beside them. If that fails, warn and go on | `sbctl enroll-keys --microsoft` | The firmware trusts this system's keys, and still Windows and graphics cards' firmware. Otherwise [phase 4](#tpm-unlock) says what is left |
| 1.51 | **Encrypted.** Sign systemd-boot | `sbctl sign --save --output /usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed /usr/lib/systemd/boot/efi/systemd-bootx64.efi` | A signed copy, which sbctl signs again whenever systemd is updated |
| 1.52 | Install systemd-boot | `bootctl install`, in the new system | systemd-boot on the EFI system partition (the signed copy where there is one), and its entry in the firmware |
| 1.53 | **Unencrypted.** Write the boot entry. Encrypted, systemd-boot finds the kernel image by itself | `/mnt/boot/loader/entries/arch.conf` | `Arch Linux`: `/vmlinuz-linux`, `/initramfs-linux.img`, and the options `root=UUID=<root's> rootflags=subvol=@ rw zswap.enabled=0 quiet loglevel=3` |
| 1.54 | No wait at the boot menu, unless a timeout is already set | `/mnt/boot/loader/loader.conf` | `timeout 0`; holding Space at power-on still shows the menu |
| 1.55 | **Encrypted.** Build the kernel image again: the one from 1.39 had no `crypttab` to open the root by, and no keys to be signed with | `mkinitcpio --allpresets`, in the new system | `/boot/EFI/Linux/arch-linux.efi`: kernel, initramfs and command line in one file, signed. The bare kernel is never signed, so under Secure Boot nothing else starts Linux |
| 1.56 | **Encrypted.** Keep the installed systemd-boot up to date | `systemctl enable systemd-boot-update.service` | An updated, signed systemd-boot is copied to the EFI system partition at the next boot |

### The installer's copy

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 1.57 | Copy the installer into the new home and make it your user's | A copy of the installer's folder, its git history included, then `chown --recursive <user>:` | `~/Jupiter-installer`, to run phases 3 and 4 from |

## Phase 2: the desktop

From the live ISO it works inside the new system (`arch-chroot -S /mnt`); on an installed system the same commands go through `sudo`.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 2.1 | On the live ISO, stop unless a system is mounted at `/mnt` | | `Run phase 1 first, or mount the new system at /mnt.` |
| 2.2 | Update the system | `pacman -Syu --noconfirm` | Every package current |
| 2.3 | Install the desktop's packages | `pacman -S --needed --noconfirm`, with `packages/core.txt` | The packages in the table below, less any that failed ([When a package fails](Installing#when-a-package-fails)) |
| 2.4 | Enable the system services | `systemctl enable NetworkManager bluetooth power-profiles-daemon reflector.timer` | Network, Bluetooth, power profiles, and a weekly refresh of pacman's mirrorlist |
| 2.5 | Enable the session's services, for every user | `systemctl --global enable hyprpolkitagent gcr-ssh-agent.socket` | The polkit agent, and the SSH agent the dotfiles point `SSH_AUTH_SOCK` at |
| 2.6 | Mask systemd's TPM measurements, unless a disk holds a LUKS volume (phase 1's, or one set up by hand): an encrypted system keeps them for its TPM binding | `lsblk --noheadings -o FSTYPE`, then `systemctl mask` on the ten units below | Unencrypted, about half a second less at boot ([Boot time](Boot-time)) |
| 2.7 | Set the Wi-Fi country to the time zone's, unless the time zone has none (`UTC`) or `/etc/localtime` is not a link | `/etc/localtime` looked up in tzdata's `zone.tab`; its line uncommented in `/etc/conf.d/wireless-regdom` | `WIRELESS_REGDOM="<country>"`: that country's power and channel rules |

A service whose package was skipped is left out of 2.4 and 2.5, and 2.7 is skipped without `wireless-regdb`.

The units of 2.6: `systemd-tpm2-setup-early.service`, `systemd-tpm2-setup.service`, `systemd-pcrphase-initrd.service`, `systemd-pcrphase-sysinit.service`, `systemd-pcrphase.service`, `systemd-pcrmachine.service`, `systemd-pcrproduct.service`, `systemd-pcrlogin@.service`, `systemd-pcrnvdone.service`, `systemd-pcrosseparator.service`.

### Core packages

`packages/core.txt`, by what they are for.

| For | Packages |
|---|---|
| The session | `hyprland`, `uwsm`, `quickshell`, `hyprpaper`, `hypridle`, `hyprsunset`, `hyprpolkitagent`, `xdg-desktop-portal-hyprland`, `xdg-desktop-portal-gtk`, `gnome-keyring`, `greetd` |
| Sound | `pipewire`, `pipewire-pulse`, `pipewire-jack`, `wireplumber`, `pavucontrol` |
| Network and Bluetooth | `networkmanager`, `network-manager-applet`, `bluez`, `blueman`, `wireless-regdb`, `iw` |
| Power and brightness | `upower`, `power-profiles-daemon`, `brightnessctl` |
| What else the shell reads and drives | `libnotify`, `libsecret`, `libqalculate`, `qt6-imageformats`, `xdg-utils`, `xdg-user-dirs`, `cliphist`, `wl-clipboard`, `wf-recorder`, `zenity`, `python`, `python-dateutil`, `lua`, `adw-gtk-theme` |
| The fingerprint reader | `fprintd`, `libfprint` |
| The mirrorlist | `reflector` |
| The apps the keybinds open | `kitty`, `dolphin`, `archlinux-xdg-menu`, `hyprshot` |
| Qt apps in the shell's colours | `qt5-wayland`, `qt6-wayland`, `qt6ct`, `kvantum`, `breeze-icons` |
| Fonts | `ttf-jetbrains-mono-nerd`, `noto-fonts`, `noto-fonts-emoji` |
| Terminal shell and editor | `zsh`, `zsh-autosuggestions`, `zsh-history-substring-search`, `zsh-syntax-highlighting`, `neovim`, `git`, `unzip` |

## Phase 3: your packages

Your user, on the installed system. The lists are yours to change ([Customising](Customising)); these are the ones upstream ships.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 3.1 | Read the AUR list. If it names anything, `base-devel` and `git` join step 3.4 | `packages/aur.txt` | |
| 3.2 | Update the system | `sudo pacman -Syu --noconfirm` | Every package current |
| 3.3 | Where a package of the list is in no enabled repository (`steam`) and `[multilib]` is commented out, as a fresh install has it: enable `[multilib]`, then update again, so no repository is newer than the others | `pacman -Slq`; `[multilib]` and its `Include` line uncommented in `/etc/pacman.conf`, installed with `sudo install -b -m 0644`; `sudo pacman -Syu --noconfirm` | `[multilib]` enabled; the old file kept as `/etc/pacman.conf~` |
| 3.4 | Install your packages from the official repositories | `sudo pacman -S --needed --noconfirm`, with `packages/pacman.txt` | The packages in the table below, less any that failed ([When a package fails](Installing#when-a-package-fails)) |
| 3.5 | Where `kdeconnect` is in the list and was not skipped, and `ufw` is installed: let KDE Connect in from local networks only. The firewall is not turned on: that, and its other rules, are yours (`sudo ufw enable`) | `sudo ufw allow from <network> to any app KDEConnect`, for `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` and `fe80::/10` | Four firewall rules |
| 3.6 | Where there are AUR packages and no `paru`: fetch paru, print its PKGBUILD and ask `Build and install paru from it? [y/N]` | `git clone https://aur.archlinux.org/paru.git` into a temporary folder, then `makepkg --syncdeps --install --noconfirm` | `paru`. If the clone or the build fails, or the answer is not `y`: paru and every AUR package are skipped, and the phase ends here |
| 3.7 | Install each AUR package, one at a time. paru shows its PKGBUILD for review and asks before building | `paru --sync --aur --needed <package>` | The packages of `packages/aur.txt`, less any that failed |

### Official packages

`packages/pacman.txt`.

| For | Packages |
|---|---|
| Apps | `docker`, `nextcloud-client`, `zed`, `obsidian`, `keepassxc`, `prismlauncher`, `btop`, `fastfetch`, `steam`, `mpv`, `android-tools` |
| KDE Connect, and what it needs outside Plasma | `kdeconnect`, `sshfs`, `oxygen-sounds` |
| A firewall, left for you to turn on | `ufw` |
| What the [checks](Development) run | `ruff`, `mypy`, `python-types-python-dateutil`, `python-coverage`, `shellcheck`, `shfmt`, `stylua`, `lua-language-server` |
| What Jupiter-testing's `scripts/vm.sh` installs Jupiter in: a virtual machine with Secure Boot firmware and a TPM | `qemu-system-x86`, `swtpm`, `edk2-ovmf` |

### AUR packages

`packages/aur.txt`.

| For | Packages |
|---|---|
| The dotfiles' theme | `wallust` |
| Apps | `onlyoffice-bin`, `brave-origin-bin`, `vesktop-bin`, `claude-desktop`, `revanced-cli-bin` |
| KDE Connect's remote input | `hypr-kdeconnect-fix-git` |

## Phase 4: the dotfiles

Your user, on the installed system. Safe to run again, and worth running again after a firmware update that made the disk ask for its passphrase (4.22).

### Fetching and linking

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 4.1 | Update the dotfiles if their clone is there; if that fails (offline, or commits its origin lacks), warn and set up the clone as it is. Otherwise clone them, over HTTPS | `git pull --ff-only`, or `git clone <DOTFILES_REPO>`, from `jupiter/config.py` | `~/Jupiter-dotfiles` |
| 4.2 | Point the clone's pushes at SSH, unless `DOTFILES_PUSH_URL` is empty | `git remote set-url --push origin <DOTFILES_PUSH_URL>` | Fetching needs no key, pushing uses yours |
| 4.3 | Link everything in the clone's `.config/` whose name has no leading dot into `~/.config/` (or `XDG_CONFIG_HOME`), and `.config/.zshrc` to `~/.zshrc`. A link that is already right is left alone; anything else in the way is moved first | Symbolic links | The links, and what they replaced in `~/.dotfiles-backup/<date>-<time>/`, under the path it had in the home (its whole path, where `XDG_CONFIG_HOME` is outside the home) |
| 4.4 | Remove the links in `~/.config/` that point into the clone at something it no longer has | | No dangling links |

### Around the dotfiles

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 4.5 | Mask other notification daemons, which D-Bus would start in the shell's place | `systemctl --user mask dunst.service mako.service swaync.service` | The shell's own notifications |
| 4.6 | Render the theme, where `wallust` is installed; otherwise warn, and the first login after installing it renders it | `.config/wallust/apply.sh` | The colours for the shell, kitty, nvim, Qt and GTK apps: Oxocarbon-Dark at first, the last applied theme on a later run |
| 4.7 | Install the dotfiles' system files | `sudo scripts/install-system.sh` | [System files](#system-files) |
| 4.8 | Install the login screen | `sudo scripts/install-greeter.sh` | [Login screen files](#login-screen-files) |
| 4.9 | Enable greetd, unless another display manager is enabled: that one stays, and the installer says so | `sudo systemctl enable greetd`; `/etc/systemd/system/display-manager.service` | The [login screen](Login-screen) at the next boot |

A dotfiles fork without one of the two scripts skips its step, and 4.9 with `install-greeter.sh`.

### Login keyring

A finger at the login screen gives gnome-keyring no password to open the login keyring with, so on an encrypted disk the keyring is kept unencrypted and opens however you logged in. No password passes through the installer, and a keyring is never written over or deleted.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 4.10 | Check whether `/` is on a LUKS volume. If not, say that the keyring stays as it is, and skip to 4.14 | `findmnt`, `lsblk` | Unencrypted disk: nothing made or changed. A finger at the login screen then leaves the keyring locked |
| 4.11 | No login keyring yet: make an empty, unencrypted one | `~/.local/share/keyrings/login.keyring`, mode 0600, and `default` beside it, naming it (under `XDG_DATA_HOME`, where that is set) | A keyring any login opens |
| 4.12 | A keyring encrypted with your password, and phase 4 is not running in the desktop: warn that it has to be run from there. One that is already unencrypted is left alone | `WAYLAND_DISPLAY`, `DBUS_SESSION_BUS_ADDRESS` | Nothing changed |
| 4.13 | A keyring encrypted with your password, from the desktop: ask `Store it unencrypted on the encrypted disk, keeping its secrets? [Y/n]`. On yes, copy it, then have gnome-keyring's own dialog change its password: type the current one, leave the new one empty, confirm | `gdbus call` on `org.freedesktop.secrets` (`ChangeWithPrompt`), and `gdbus monitor` for the dialog's answer | The keyring unencrypted with its secrets kept, and the encrypted original beside it as `login.keyring.<date>-<time>`. If the dialog was cancelled or given a new password: the copy removed, the keyring as it was, and a warning |

### Fingerprint and shell

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 4.14 | Look for a fingerprint reader. Without fprintd, or without a reader, steps 4.15 to 4.17 are skipped | `fprintd-list <user>` | |
| 4.15 | With no finger enrolled, ask `Enroll a fingerprint, to log in, unlock, and for sudo and polkit? [Y/n]`. If enrolling fails, warn and go on | `fprintd-enroll` | A fingerprint. The lock screen takes it, and the login screen for Enter on an empty password field ([Login screen](Login-screen)) |
| 4.16 | Let sudo take a fingerprint, unless it already does. Also when 4.15 was answered `n` | `auth sufficient pam_fprintd.so`, first in `/etc/pam.d/sudo`, installed with `sudo install -b -m 0644` | sudo takes a finger, and asks for the password after three failed matches, a timeout or with none enrolled. The old file is kept as `/etc/pam.d/sudo~` |
| 4.17 | The same for polkit's prompts, such as `pkexec` | The same line, first in `/etc/pam.d/polkit-1`, made from the package's `/usr/lib/pam.d/polkit-1` where `/etc` has none | polkit takes a finger. An old `/etc/pam.d/polkit-1` is kept as `polkit-1~` |
| 4.18 | Make zsh your login shell, where it is installed and not yet yours | `sudo chsh --shell /usr/bin/zsh <user>` | zsh, from the next login |

### TPM unlock

Last, and only on an encrypted system: bind the disk to the TPM so it opens at boot with nothing typed, or say what is still missing. Until it is bound, the passphrase opens the disk. Run again, it changes nothing while the binding still matches.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 4.19 | Find the LUKS volume under `/`. None: the stage ends here, silently | `findmnt`, `lsblk` | |
| 4.20 | No TPM 2.0: say so, and end | `/sys/class/tpm/tpm0/tpm_version_major` | The passphrase unlocks the disk |
| 4.21 | Check that Secure Boot is on with this system's keys and that this boot came from the signed kernel image. The first thing missing is said, with what to do, and the stage ends | The table below | Nothing changed, except the keys enrolled where the firmware is in Setup Mode |
| 4.22 | Bind the disk to the TPM, unless it is bound to the TPM's present state already. Asks for the passphrase or the recovery key. After a firmware or revocation-list (dbx) update changed that state, this enrols again | `sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto --tpm2-pcrs=7+15:sha256=<zero> <partition>`; the present state from `/sys/class/tpm/tpm0/pcr-sha256/7` and `sudo cryptsetup luksDump --dump-json-metadata` | A TPM slot that gives the key only while Secure Boot's state and keys are these (PCR 7) and no volume has been opened yet in this boot (PCR 15 zero) |
| 4.23 | Have the initramfs try the TPM, and refuse any volume but this one. If this boot did not measure the volume's key, the last option is left out and the installer says to reboot and run phase 4 again | In `/etc/crypttab`, the root's line gets `tpm2-device=auto`, `tpm2-measure-pcr=yes` and `fixate-volume-key=<hash>`, the hash from `/run/log/systemd/tpm2-measure.log`; installed with `sudo install -b -m 0600`, then `sudo mkinitcpio --allpresets` | The new line in a rebuilt, signed kernel image; the old file as `/etc/crypttab~`. A volume put in this one's place is refused before any passphrase is typed into it |
| 4.24 | Add a recovery key, once. Asks for the passphrase | `sudo systemd-cryptenroll --recovery-key <partition>` | A recovery key in a slot of its own, shown once and saved nowhere: write it down |
| 4.25 | If 4.22 to 4.24 changed anything, offer a backup of the LUKS header: `Write a header backup to (a new file; empty: skip):`. Otherwise say `The TPM unlocks the disk; nothing to change` | `sudo cryptsetup luksHeaderBackup <partition> --header-backup-file <file>`, then made yours, mode 0400 | The file, to copy off this computer and delete here |

What 4.21 checks, in this order:

| Missing | Said, or done |
|---|---|
| The firmware has no Secure Boot | Says so |
| This system has no Secure Boot keys (`sudo sbctl status --json`) | Says to make them with `sudo sbctl create-keys`, then run `bootstrap.sh 4` again |
| The firmware is in Setup Mode | Enrols the keys now, Microsoft's beside them (`sudo sbctl enroll-keys --microsoft`), then says to reboot, turn Secure Boot on in the firmware's setup if it is not, and run `bootstrap.sh 4` again |
| Secure Boot is off | Says to turn it on in the firmware's setup, erasing the firmware's own keys there first if it still has them, then run `bootstrap.sh 4` again |
| This boot did not start from `/boot/EFI/Linux/arch-linux.efi` | Says to boot it, then run `bootstrap.sh 4` again |

### System files

Step 4.7: `scripts/install-system.sh`, as root, from the dotfiles' clone.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 4.7.1 | The udev rules | `etc/udev/rules.d/*.rules` | `/etc/udev/rules.d/70-tablet-pad.rules`: a drawing tablet's pad, readable by the shell |
| 4.7.2 | The pacman hook and the script it runs | `etc/pacman.d/hooks/*.hook`, `scripts/uwsm-desktop-entries.py` | `/etc/pacman.d/hooks/uwsm-desktop-entries.hook`, `/usr/local/lib/jupiter/uwsm-desktop-entries.py` |
| 4.7.3 | Root's copy of the login screen's installer and of what it installs to run as root. Settings → Lock Screen → Apply runs this copy | `scripts/install-greeter.sh`, `etc/greetd/config.toml`, `etc/greetd/finger-asked`, `etc/pam.d/greetd*` | The same paths under `/usr/local/lib/jupiter/greeter/` |
| 4.7.4 | The drop-ins that keep the session's services out of the login screen | `etc/systemd/user/not-greeter.conf` | `/etc/systemd/user/<unit>.d/10-not-greeter.conf` for the eleven units below ([Boot time](Boot-time)) |
| 4.7.5 | Run the hook's script once, for the apps already installed | `/usr/local/lib/jupiter/uwsm-desktop-entries.py` | In `/usr/local/share/applications`, a copy of each desktop entry uwsm would refuse (Nextcloud's), without what it refuses |
| 4.7.6 | Apply the udev rules to the devices connected now | `udevadm control --reload`, `udevadm trigger --subsystem-match=input --action=change` | A connected tablet's pad readable at once |

The units of 4.7.4: `hyprpolkitagent.service`, `xdg-desktop-portal.service`, `xdg-desktop-portal-gtk.service`, `xdg-desktop-portal-hyprland.service`, `xdg-document-portal.service`, `xdg-user-dirs.service`, `at-spi-dbus-bus.service`, `pipewire.socket`, `pipewire.service`, `pipewire-pulse.socket`, `wireplumber.service`.

### Login screen files

Step 4.8: `scripts/install-greeter.sh`, as root, from the dotfiles' clone. Everything from your home is read as you, not as root. `~/.local/state` and `~/.cache` are those folders unless `XDG_STATE_HOME` and `XDG_CACHE_HOME` say otherwise.

| # | Step | Command or file | Leaves |
|---|---|---|---|
| 4.8.1 | Choose the background: the Lock Screen tab's choice (an image of its own, none, or the desktop's wallpaper). One that is missing or not an image is left out | `~/.local/state/quickshell/lockscreen.json`; the wallpaper from `~/.local/state/quickshell/hyprpaper.conf`, or the clone's `.config/hypr/hyprpaper.conf` | Nothing yet; a fresh install has no wallpaper |
| 4.8.2 | greetd's config | `etc/greetd/config.toml` | `/etc/greetd/config.toml`: the greeter under Hyprland, as the `greeter` user, on VT 1 |
| 4.8.3 | The helper by which the login's PAM stack tells Enter on an empty field, which asks for a finger, from a typed password | `etc/greetd/finger-asked` | `/etc/greetd/finger-asked`, mode 0755 |
| 4.8.4 | The greeter's Hyprland config | `etc/greetd/hyprland.lua`, `monitors.lua`, `vconsole.lua` | The same in `/etc/greetd/` |
| 4.8.5 | Add this machine's monitor rules and keyboard layouts, where Settings kept any | `~/.local/state/quickshell/monitors.lua`, `keyboard.lua` | Appended to `/etc/greetd/monitors.lua` and `/etc/greetd/hyprland.lua` |
| 4.8.6 | The greeter itself | `etc/greetd/quickshell/`: `qmldir`, `*.qml`, `greeter-env.py` | The same in `/etc/greetd/quickshell/`; the `greetd-auth.py` of older versions removed |
| 4.8.7 | The shell's design system | `.config/quickshell/style/`: `*.qml`, `qmldir` | `/etc/greetd/quickshell/style/` |
| 4.8.8 | The desktop's theme, where it was rendered (step 4.6) | `~/.cache/wallust/quickshell.json`, `~/.local/state/quickshell/appearance.json`, `~/.local/state/wallust/theme` | `palette.json`, `appearance.json` and `theme` in `/etc/greetd/quickshell/theme/`; one that is missing is removed there too |
| 4.8.9 | The background of 4.8.1, or none | | `/etc/greetd/quickshell/wallpaper.jpg`, or it removed |
| 4.8.10 | Record what was installed, by which the Lock Screen tab tells whether the login screen is up to date | | `/etc/greetd/quickshell/lockscreen.json` |
| 4.8.11 | Make it all readable by the `greeter` user | `chmod -R a+rX /etc/greetd` | |
| 4.8.12 | The PAM stacks: the password, or a finger for an empty answer, and the keyring opened at login | `etc/pam.d/greetd`, `etc/pam.d/greetd-greeter`, installed with `install -b` | `/etc/pam.d/greetd`, `/etc/pam.d/greetd-greeter`; the previous ones kept as `greetd~` and `greetd-greeter~` |

greetd is not restarted: the login screen takes this up the next time it starts, at logout or boot.
