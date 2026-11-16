# Phase 3: your packages

Phase 3 installs the programs you want on top of the desktop: one list from Arch's official repositories and one from the AUR, the community's collection of build recipes. You run it as your own user on the installed system, and it uses `sudo` where it needs to. The lists are yours to edit before you run it ([Customising](Customising)). The code is in `jupiter/phase3.py`; the lists are `packages/pacman.txt` and `packages/aur.txt`.

## The steps

Before phase 3 starts, the installer checks that there is a network connection, and stops with a clear message if there is none ([Installing](Installing#what-happens-when-you-start-it), step 7).

1. **The AUR list is read.** If it names any package, the tools needed to build AUR packages, `base-devel` and `git`, are added to what step 5 installs.
2. **The system is brought up to date.**
   - Runs: `sudo pacman -Syu --noconfirm`.
3. **The `[multilib]` repository is switched on if a package needs it.** Some packages, such as `steam`, are only in `[multilib]`, which a fresh Arch has switched off. If a package on your list is in none of the repositories that are switched on, and `[multilib]` is still switched off, the installer switches it on in `/etc/pacman.conf` and updates the system again. The previous file is kept as `/etc/pacman.conf~`.
4. **If a package from `[multilib]` is on your list, matching 32-bit graphics drivers are added.** Programs from `[multilib]`, such as `steam`, are 32-bit and need a 32-bit copy of the graphics driver. The installer looks at which graphics drivers phase 1 installed and adds the 32-bit version of each to what step 5 installs: `lib32-mesa`, `lib32-vulkan-radeon`, `lib32-vulkan-intel`, `lib32-vulkan-nouveau` or `lib32-nvidia-utils`. Without this, pacman would pick NVIDIA's on every machine.
5. **Your packages from the official repositories are installed.** If a package cannot be installed, it is skipped and named, and the rest are still installed ([Installer troubleshooting](Installer-troubleshooting#a-package-could-not-be-installed)).
   - Runs: `sudo pacman -S --needed --noconfirm` with the names from `packages/pacman.txt`.
6. **KDE Connect is let through the firewall**, if both `kdeconnect` and the firewall `ufw` are installed. Four rules allow KDE Connect from local networks only (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` and `fe80::/10`), never from the internet.
   - Runs: `sudo ufw allow from <network> to any app KDEConnect` for each network.
7. **paru is built, if there are AUR packages and paru is not installed yet.** paru is the program that installs AUR packages. The installer downloads paru's build recipe (its PKGBUILD), prints it so you can read what will run, and asks `Build and install paru from it? [y/N]`. If you say no, or the download or the build fails, all AUR packages are skipped and named, and phase 3 ends here.
   - Runs: `git clone https://aur.archlinux.org/paru.git`, then `makepkg --syncdeps --install --noconfirm`.
8. **Each AUR package is installed, one at a time.** For every package, paru shows you its build recipe and asks before building it; the questions are listed below. A package that fails is skipped and named.
   - Runs: `paru --sync --aur --needed <package>`.

> [!NOTE]
> The firewall is installed but not switched on. Do that yourself when you want it: `sudo ufw enable`.

> [!NOTE]
> Building paru needs about 4 GB of memory, counting swap.

## What you are asked

Phase 3 is not unattended: the AUR part asks for confirmation several times. In the order you meet them:

| You see | What to answer |
|---|---|
| `[sudo] password for <user>:` | Your own password. sudo forgets it after a few minutes, so expect to be asked about four times over phases 3 and 4 |
| `Build and install paru from it? [y/N]`, below paru's build recipe | `y`, unless you do not want any AUR packages |
| A numbered list of packages that can each provide something another package needs, asking you to enter a number | Press Enter to take the default. One of these menus is for Java, which `revanced-cli-bin` needs |
| `Proceed to review? [Y/n]`, once for each AUR package | Press Enter. paru then shows the package's build recipe; if it opens in a viewer, leave it with `q` |
| `Accept changes? [Y/n]`, once for each AUR package | Press Enter to build and install it, or `n` to skip this package |

Lines that look like errors but are not are listed in [Installer troubleshooting](Installer-troubleshooting#messages-you-can-ignore).

## The packages

These are the lists as they come. Remove what you do not want and add your own, one package per line.

From `packages/pacman.txt`:

| Purpose | Packages |
|---|---|
| Apps | `docker`, `nextcloud-client`, `zed`, `obsidian`, `keepassxc`, `prismlauncher`, `btop`, `fastfetch`, `steam`, `mpv`, `android-tools` |
| KDE Connect, to link a phone | `kdeconnect`, `sshfs`, `oxygen-sounds` |
| Firewall | `ufw` |
| Firmware updates, with Secure Boot's list of revoked boot loaders; running them is yours (`fwupdmgr refresh && fwupdmgr update`) | `fwupd` |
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
