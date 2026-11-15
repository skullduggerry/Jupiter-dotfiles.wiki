# Scripts

The dotfiles' `scripts/`, run from the repo's root. Their linting and tests are [Jupiter-testing's](Development).

| Script | What it does |
|---|---|
| `scripts/install-system.sh` | Installs what lives outside the home, as root: the tablet pad's udev rule, the pacman hook for desktop entries uwsm refuses, the drop-ins that keep the portals, PipeWire and the polkit agent out of the login screen's session ([Boot time](Boot-time)), and root's copy of `install-greeter.sh` with greetd's config, the PAM stacks and their fingerprint helper, in `/usr/local/lib/jupiter/greeter`. Run it with `sudo` again after changing any of those; phase 4 does. |
| `scripts/install-greeter.sh` | Copies the [login screen](Login-screen), the shell's colours, the monitor layout (with the changes kept in Settings) and the current wallpaper into `/etc/greetd`, with greetd's config, its PAM files and their fingerprint helper. Settings → Lock Screen → Apply runs root's copy of it; run it with `sudo` to install straight from the repo. |
| `scripts/uwsm-desktop-entries.py` | Run by the pacman hook: keeps a copy of each desktop entry uwsm would refuse (Nextcloud's, say) in `/usr/local/share/applications`, without what uwsm stumbles on. |
| `scripts/kvantum-template.py` | Rebuilds the Kvantum theme's SVG template from the KvMojave theme that comes with Kvantum, so Qt apps follow light themes too. Run it again if a Kvantum update changes KvMojave. |

## System files

What `scripts/install-system.sh` installs, as root. Phase 4 of the installer runs it ([step 7](Phase-4-Dotfiles#setting-up-the-desktop)).

1. **A udev rule** for drawing tablets, `/etc/udev/rules.d/70-tablet-pad.rules`, which lets the desktop shell read the buttons on a tablet's pad.
2. **A pacman hook and its script**, `/etc/pacman.d/hooks/uwsm-desktop-entries.hook` and `/usr/local/lib/jupiter/uwsm-desktop-entries.py`. After every package change, the script repairs the launcher entries of apps that the session manager would otherwise refuse to start, such as Nextcloud's.
3. **Root's own copy of the login screen's installer**, in `/usr/local/lib/jupiter/greeter/`: `install-greeter.sh`, greetd's `config.toml`, the fingerprint helper `finger-asked` and the PAM files. Settings → Lock Screen → Apply runs this copy, so that nothing in your home folder decides what runs as root.
4. **Eleven small systemd settings files** that keep the desktop's background services from starting for the login screen, which does not need them ([Boot time](Boot-time)). Each is `/etc/systemd/user/<service>.d/10-not-greeter.conf`, for: `hyprpolkitagent.service`, `xdg-desktop-portal.service`, `xdg-desktop-portal-gtk.service`, `xdg-desktop-portal-hyprland.service`, `xdg-document-portal.service`, `xdg-user-dirs.service`, `at-spi-dbus-bus.service`, `pipewire.socket`, `pipewire.service`, `pipewire-pulse.socket`, `wireplumber.service`.
5. **The script from item 2 is run once**, for the apps that are already installed. Its repaired entries go to `/usr/local/share/applications`.
6. **The udev rule is applied at once**, so a tablet that is already plugged in works without replugging.
   - Runs: `udevadm control --reload`, then `udevadm trigger --subsystem-match=input --action=change`.

## Login screen files

What `scripts/install-greeter.sh` installs into `/etc/greetd`, as root. Phase 4 of the installer runs it ([step 8](Phase-4-Dotfiles#setting-up-the-desktop)), and so does Settings → Lock Screen → Apply. Everything that comes from your home folder is read with your own rights, not root's.

1. **It picks the background**: what you chose in Settings → Lock Screen (a picture of its own, none, or the desktop's wallpaper). A picture that cannot be found is left out; a fresh install has no wallpaper yet.
2. **greetd's settings**, `/etc/greetd/config.toml`: the login screen runs as the user `greeter` on the first virtual terminal.
3. **The fingerprint helper**, `/etc/greetd/finger-asked`: a tiny script by which the login can tell "Enter on an empty password field", which asks for your fingerprint, from a typed password.
4. **The login screen's Hyprland settings**: `hyprland.lua`, `monitors.lua` and `vconsole.lua` in `/etc/greetd/`.
5. **Your monitor layout and keyboard layouts**, if you changed them in Settings: they are added to the two files from item 4, so the login screen looks and types like your desktop.
6. **The login screen itself**, into `/etc/greetd/quickshell/`: its QML files and `greeter-env.py`.
7. **The desktop shell's design files** (colours, sizes, fonts), into `/etc/greetd/quickshell/style/`.
8. **Your current theme**, into `/etc/greetd/quickshell/theme/`: the colour palette, your Appearance settings and the theme's name.
9. **The background picture** from item 1, as `/etc/greetd/quickshell/wallpaper.jpg`.
10. **A record of what was installed**, `/etc/greetd/quickshell/lockscreen.json`, by which Settings can tell whether the login screen is up to date.
11. **Everything is made readable** for the `greeter` user.
    - Runs: `chmod -R a+rX /etc/greetd`.
12. **The login's PAM files**, `/etc/pam.d/greetd` and `/etc/pam.d/greetd-greeter`. They make the login accept a password or a fingerprint and open the login keyring. The previous files are kept as `greetd~` and `greetd-greeter~`.

The login screen is not restarted. It uses the new files the next time it starts: after you log out, or at the next boot.
