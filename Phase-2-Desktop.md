# Phase 2: the desktop

Phase 2 installs the programs the Jupiter desktop is made of and switches on the background services they need. It asks no questions. On the live ISO it runs straight after phase 1 and works inside the new system at `/mnt`; on an Arch system that is already installed, you run it as your own user and it uses `sudo`. The code is in `jupiter/phase2.py`, and the package list is `packages/core.txt`.

## The steps

1. **On the live ISO: is a new system mounted at `/mnt`?** If not, phase 2 stops and tells you to run phase 1 first.
2. **The system is brought up to date.**
   - Runs: `pacman -Syu --noconfirm`.
3. **The desktop's packages are installed.** They are listed below. If a package cannot be installed, it is skipped and named, and the rest are still installed ([Installer troubleshooting](Installer-troubleshooting#a-package-could-not-be-installed)).
   - Runs: `pacman -S --needed --noconfirm` with the names from `packages/core.txt`.
4. **System services are switched on** for every boot: the network, Bluetooth, power profiles (power saver, balanced, performance), and a weekly refresh of the list of download mirrors.
   - Runs: `systemctl enable NetworkManager bluetooth power-profiles-daemon reflector.timer`.
5. **Two services are switched on for every user's desktop session**: the agent that shows password prompts when a program needs administrator rights, and the SSH agent that remembers your SSH keys.
   - Runs: `systemctl --global enable hyprpolkitagent gcr-ssh-agent.socket`.
6. **The folders a new home folder gets are chosen**: only `Downloads` and `Screenshots`. Normally a new user also gets `Documents`, `Music`, `Pictures` and so on. Jupiter leaves those out on purpose, so that their names stay free for folders you sync from elsewhere, for example links to your Nextcloud folders. `Screenshots` is set as the pictures folder, which is where the screenshot tool saves. The two folders are created the first time you log in, not now.
   - Writes: `/etc/xdg/user-dirs.defaults`, with the lines `DOWNLOAD=Downloads` and `PICTURES=Screenshots`.
7. **Unencrypted system only: systemd's TPM bookkeeping is switched off.** At every boot systemd records what was started in the TPM chip. Only a disk that is unlocked by the TPM needs that record, and it costs about half a second per boot, so on a system without an encrypted disk the ten services that do it are disabled. If any disk holds an encrypted (LUKS) volume, this step is skipped. See [Boot time](Boot-time).
   - Runs: `systemctl mask` on the services listed at the end of this page.
8. **The Wi-Fi country is set** to the country of your time zone, so the Wi-Fi card may use the channels and transmit power allowed there. This is skipped if the time zone belongs to no country, as `UTC` does.
   - Changes: the line `WIRELESS_REGDOM="<country code>"` is switched on in `/etc/conf.d/wireless-regdom`.

A service is not switched on if its package was skipped in step 3, and step 6 is skipped if `xdg-user-dirs` was.

## The packages

From `packages/core.txt`. This list is what the dotfiles need; your own additions belong in [phase 3](Phase-3-Packages).

| Purpose | Packages |
|---|---|
| The desktop session | `hyprland`, `uwsm`, `quickshell`, `hyprpaper`, `hypridle`, `hyprsunset`, `hyprpolkitagent`, `xdg-desktop-portal-hyprland`, `xdg-desktop-portal-gtk`, `gnome-keyring`, `greetd` |
| Sound | `pipewire`, `pipewire-pulse`, `pipewire-jack`, `wireplumber`, `pavucontrol` |
| Network and Bluetooth | `networkmanager`, `network-manager-applet`, `bluez`, `blueman`, `wireless-regdb`, `iw` |
| Power and screen brightness | `upower`, `power-profiles-daemon`, `brightnessctl` |
| Tools the desktop shell uses | `libnotify`, `libsecret`, `libqalculate`, `qt6-imageformats`, `xdg-utils`, `xdg-user-dirs`, `cliphist`, `wl-clipboard`, `wf-recorder`, `zenity`, `python`, `python-dateutil`, `lua`, `adw-gtk-theme` |
| Fingerprint reader | `fprintd`, `libfprint` |
| Download mirrors | `reflector` |
| The apps the keyboard shortcuts open | `kitty`, `dolphin`, `archlinux-xdg-menu`, `hyprshot` |
| Qt apps in the desktop's colours | `qt5-wayland`, `qt6-wayland`, `qt6ct`, `kvantum`, `breeze-icons` |
| Fonts | `ttf-jetbrains-mono-nerd`, `noto-fonts`, `noto-fonts-emoji` |
| Terminal shell and editor | `zsh`, `zsh-autosuggestions`, `zsh-history-substring-search`, `zsh-syntax-highlighting`, `neovim`, `git`, `unzip` |

## The services switched off in step 7

`systemd-tpm2-setup-early.service`, `systemd-tpm2-setup.service`, `systemd-pcrphase-initrd.service`, `systemd-pcrphase-sysinit.service`, `systemd-pcrphase.service`, `systemd-pcrmachine.service`, `systemd-pcrproduct.service`, `systemd-pcrlogin@.service`, `systemd-pcrnvdone.service`, `systemd-pcrosseparator.service`.

## After phase 2

On the live ISO the installer now tells you to reboot. Take out the USB stick, reboot, and log in with the username and password from phase 1. An encrypted disk asks for its passphrase first. There is no desktop yet: you get a text login, and phases 3 and 4 are started from there.

```bash
~/Jupiter-installer/bootstrap.sh
```

---

Previous: [Phase 1: the base system](Phase-1-Base-system) · Next: [Phase 3: your packages](Phase-3-Packages)
