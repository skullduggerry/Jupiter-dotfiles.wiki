# Scripts

The dotfiles' `scripts/`, run from the repo's root. Their linting and tests are [Jupiter-testing's](Development).

| Script | What it does |
|---|---|
| `scripts/install-system.sh` | Installs what lives outside the home, as root: the tablet pad's udev rule, the pacman hook for desktop entries uwsm refuses, the drop-ins that keep the portals, PipeWire and the polkit agent out of the login screen's session ([Boot time](Boot-time)), and root's copy of `install-greeter.sh` with greetd's config, the PAM stacks and their fingerprint helper, in `/usr/local/lib/jupiter/greeter`. Run it with `sudo` again after changing any of those; phase 4 does. |
| `scripts/install-greeter.sh` | Copies the [login screen](Login-screen), the shell's colours, the monitor layout (with the changes kept in Settings) and the current wallpaper into `/etc/greetd`, with greetd's config, its PAM files and their fingerprint helper. Settings → Lock Screen → Apply runs root's copy of it; run it with `sudo` to install straight from the repo. |
| `scripts/uwsm-desktop-entries.py` | Run by the pacman hook: keeps a copy of each desktop entry uwsm would refuse (Nextcloud's, say) in `/usr/local/share/applications`, without what uwsm stumbles on. |
| `scripts/kvantum-template.py` | Rebuilds the Kvantum theme's SVG template from the KvMojave theme that comes with Kvantum, so Qt apps follow light themes too. Run it again if a Kvantum update changes KvMojave. |
