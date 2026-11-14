# Dotfiles

[Jupiter-dotfiles](https://codeberg.org/skullduggery/Jupiter-dotfiles) is the desktop: Hyprland, a shell written in QML on Quickshell, and the configs of the apps around it. `.config/*` is linked into `~/.config/` by the installer's [phase 4](Installer-trace#phase-4-the-dotfiles), so the clone in your home *is* the live session: Quickshell and Hyprland reload as soon as a file they loaded changes.

## Folders

| Folder | What |
|---|---|
| `.config/quickshell/` | The shell: bar, OSD (volume and brightness), lock screen, notifications, overview, quick menu, Settings app |
| `.config/hypr/` | Hyprland, configured in Lua: keybinds, monitors, window rules, workspaces, autostart |
| `.config/wallust/` | The theme: palettes and templates, rendered for every app below |
| `.config/kitty/` | The terminal, in the theme's colours |
| `.config/nvim/` | Neovim, following the theme's colours live |
| `.config/Kvantum/` | The Qt widget style Dolphin and other Qt apps are drawn with |
| `.config/uwsm/` | The session's environment (the Qt theme variables), read by uwsm when it starts Hyprland |
| `etc/greetd/` | The [login screen](Login-screen) |
| `etc/udev/`, `etc/pacman.d/` | System files, installed as root by `scripts/install-system.sh` |
| `scripts/` | Installing the system files and the login screen, and generators ([Scripts](Scripts)) |

A new folder in `.config/` is linked the next time phase 4 runs; nothing needs to be added to the installer.

## Wallpapers

Wallpapers are not part of the repo: Settings → Appearance → Wallpapers shows `~/Wallpapers`, whose subfolders are its tabs. It can be a link to a synced folder:

```bash
ln -s ~/Nextcloud/Home/Wallpapers ~/Wallpapers
```

The login screen shows the chosen wallpaper once you press Apply in Settings → Lock Screen.

## Themes

Settings → Appearance → Themes, or by hand:

```bash
~/.config/wallust/apply.sh Nord                 # a theme, everywhere
~/.config/wallust/apply.sh --shell-only Nord    # the shell alone, terminals untouched
~/.config/wallust/apply.sh --from IMAGE         # a theme from a picture, saved in colorschemes/
```

The shell, open terminals and GTK apps change at once; Qt and KDE apps at their next start. How the colours get from a theme to each app is in the repo's `.github/THEMING.md`.

## Packages

What the dotfiles need is installed by the installer: `packages/core.txt` (phase 2) and `aur.txt` (phase 3), not anything in this repo.
