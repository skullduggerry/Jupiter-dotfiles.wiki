# Phase 3: your packages

Phase 3 installs the programs you want on top of the desktop: one list from Arch's official repositories and one from the AUR, the community's collection of build recipes. You run it as your own user on the installed system, and it uses `sudo` where it needs to. The lists are yours to edit before you run it ([Customising](Customising)). The code is in `jupiter/phase3.py`; the lists are `packages/pacman.txt` and `packages/aur.txt`.

## The steps

1. **The AUR list is read.** If it names any package, the tools needed to build AUR packages, `base-devel` and `git`, are added to what step 4 installs.
2. **The system is brought up to date.**
   - Runs: `sudo pacman -Syu --noconfirm`.
3. **The `[multilib]` repository is switched on if a package needs it.** Some packages, such as `steam`, are only in `[multilib]`, which a fresh Arch has switched off. If a package on your list is in none of the repositories that are switched on, and `[multilib]` is still switched off, the installer switches it on in `/etc/pacman.conf` and updates the system again. The previous file is kept as `/etc/pacman.conf~`.
4. **Your packages from the official repositories are installed.** If a package cannot be installed, it is skipped and named, and the rest are still installed ([Installer troubleshooting](Installer-troubleshooting#a-package-could-not-be-installed)).
   - Runs: `sudo pacman -S --needed --noconfirm` with the names from `packages/pacman.txt`.
5. **KDE Connect is let through the firewall**, if both `kdeconnect` and the firewall `ufw` are installed. Four rules allow KDE Connect from local networks only (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` and `fe80::/10`), never from the internet.
   - Runs: `sudo ufw allow from <network> to any app KDEConnect` for each network.
6. **paru is built, if there are AUR packages and paru is not installed yet.** paru is the program that installs AUR packages. The installer downloads paru's build recipe (its PKGBUILD), prints it so you can read what will run, and asks `Build and install paru from it? [y/N]`. If you say no, or the download or the build fails, all AUR packages are skipped and named, and phase 3 ends here.
   - Runs: `git clone https://aur.archlinux.org/paru.git`, then `makepkg --syncdeps --install --noconfirm`.
7. **Each AUR package is installed, one at a time.** For every package, paru shows you its build recipe and asks before building it. A package that fails is skipped and named.
   - Runs: `paru --sync --aur --needed <package>`.

> [!NOTE]
> The firewall is installed but not switched on. Do that yourself when you want it: `sudo ufw enable`.

> [!NOTE]
> Building paru needs about 4 GB of memory, counting swap.

## The packages

These are the lists as they come. Remove what you do not want and add your own, one package per line.

From `packages/pacman.txt`:

| Purpose | Packages |
|---|---|
| Apps | `docker`, `nextcloud-client`, `zed`, `obsidian`, `keepassxc`, `prismlauncher`, `btop`, `fastfetch`, `steam`, `mpv`, `android-tools` |
| KDE Connect, to link a phone | `kdeconnect`, `sshfs`, `oxygen-sounds` |
| Firewall | `ufw` |
| Tools for working on Jupiter itself ([Development](Development)) | `ruff`, `mypy`, `python-types-python-dateutil`, `python-coverage`, `shellcheck`, `shfmt`, `stylua`, `lua-language-server` |
| Tools for testing the installer in a virtual machine | `qemu-system-x86`, `swtpm`, `edk2-ovmf` |

From `packages/aur.txt`:

| Purpose | Packages |
|---|---|
| The desktop's colour themes, which phase 4 needs | `wallust` |
| Apps | `onlyoffice-bin`, `brave-origin-bin`, `vesktop-bin`, `claude-desktop`, `revanced-cli-bin` |
| Controlling the computer from a phone with KDE Connect | `hypr-kdeconnect-fix-git` |

---

Previous: [Phase 2: the desktop](Phase-2-Desktop) · Next: [Phase 4: the dotfiles](Phase-4-Dotfiles)
