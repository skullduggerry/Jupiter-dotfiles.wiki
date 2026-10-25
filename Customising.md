# Customising

The core idea is customisation: the installer and the dotfiles are both meant to be forked from `main` and made your own, by adding packages, changing the dotfiles, or changing setup steps entirely.

## Forking

1. Fork [Jupiter-installer](https://codeberg.org/skullduggery/Jupiter-installer) and [Jupiter-dotfiles](https://codeberg.org/skullduggery/Jupiter-dotfiles) (and [Jupiter-testing](https://codeberg.org/skullduggery/Jupiter-testing), if you change what it checks).
2. Point the installer at your forks: the URL in `bootstrap.sh`, and the ones in `jupiter/config.py`. Or set them in the environment:

   | Variable | What |
   |---|---|
   | `INSTALLER_REPO` | Where `bootstrap.sh` fetches the installer |
   | `DOTFILES_REPO` | Where phase 4 clones the dotfiles from, over HTTPS (no keys needed) |
   | `DOTFILES_PUSH_URL` | Where your clone of the dotfiles pushes, over SSH |
   | `TESTING_REPO` | Where `check.sh` clones Jupiter-testing from, when it is missing |

3. Add your own packages to `packages/pacman.txt` and `packages/aur.txt`: one per line, `#` starts a comment.

Changes to the dotfiles can then be pushed, and come back with the next install.

## Keeping up with upstream

Leave the installer's own files (`jupiter/`, except `config.py`) as they are unless you know what you are doing: then upstream's updates merge without conflicts. The package lists and `config.py` are yours.

In the dotfiles, per-machine choices (keyboard layouts, monitor rules, the main bar's screen) are kept outside the repo, in `~/.local/state/quickshell/`, so they never conflict with upstream either.
