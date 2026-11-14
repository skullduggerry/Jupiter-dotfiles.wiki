# Jupiter

Arch Linux with Hyprland and a desktop shell of its own, in three repos:

| Repo | What |
|---|---|
| [Jupiter-installer](https://codeberg.org/skullduggery/Jupiter-installer) | Installs Arch and the desktop, in four phases |
| [Jupiter-dotfiles](https://codeberg.org/skullduggery/Jupiter-dotfiles) | The desktop: the Quickshell shell, Hyprland, the theme and the apps' configs |
| [Jupiter-testing](https://codeberg.org/skullduggery/Jupiter-testing) | The linters and tests of both, and the command that runs them |

This wiki is the three repos' shared documentation. Each README says how to get started; the pages here say how things work.

## Pages

- [Installing](Installing): running the installer, the four phases at a glance, and what happens when a package fails
  - [Installer trace](Installer-trace): every step of `bootstrap.sh` and the four phases, in order
- [Disk encryption](Disk-encryption): how the encrypted disk, Secure Boot, the TPM and the fingerprint fit together, and a checklist for real hardware with the way back from each step
- [Customising](Customising): forking the installer and the dotfiles, and keeping up with upstream
- [Dotfiles](Dotfiles): what phase 4 sets up, the folders, wallpapers and themes
- [Login screen](Login-screen): the greeter, how it is installed and how to switch back
- [Scripts](Scripts): the dotfiles' scripts and when to run them
- [Boot time](Boot-time): what is set up to reach the login screen sooner, what it is worth, and how to undo it
- [Development](Development): checking the repos, the hooks, the test suites, writing a test

How the code itself is built, and the rules it follows, is in each repo's `.github/` folder, next to the code it describes.
