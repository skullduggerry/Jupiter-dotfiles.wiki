# Installing

[Jupiter-installer](https://codeberg.org/skullduggery/Jupiter-installer) installs Arch Linux and the desktop in four phases. This page is the overview; [Installer trace](Installer-trace) lists every step of every phase, in the order the code runs it. Preparing the firmware and the live ISO is in the installer's [README](https://codeberg.org/skullduggery/Jupiter-installer#installing); the encrypted disk has a page of its own, [Disk encryption](Disk-encryption).

## Running it

From the live ISO, as root, for phases 1 and 2:

```bash
curl -fsSL https://codeberg.org/skullduggery/Jupiter-installer/raw/branch/main/bootstrap.sh | bash
```

After rebooting, as your user, for phases 3 and 4:

```bash
~/Jupiter-installer/bootstrap.sh
```

Any phases, in the order given:

```bash
~/Jupiter-installer/bootstrap.sh 4
```

`bootstrap.sh` fetches or updates the installer, then runs `python3 -m jupiter` with the same arguments ([trace](Installer-trace#bootstrap)). In a clone, `python3 -m jupiter [phase ...]` runs phases without updating.

## The four phases

| Phase | What | Run by | From | Asks | Trace |
|---|---|---|---|---|---|
| 1 | The base system: erases the disk you pick, then Btrfs (on LUKS2 unless you decline), systemd-boot, on an encrypted system one signed kernel image and Secure Boot keys of its own, swap on zram, drivers and your user. Other empty disks only if you choose them, as encrypted data disks | root | the live ISO, in UEFI mode | disk, whether to encrypt it, a passphrase, each empty disk for data, hostname, user, two passwords, time zone, locale, keymap, then to confirm | [Phase 1](Installer-trace#phase-1-the-base-system) |
| 2 | The desktop: `packages/core.txt` and its services | root, into `/mnt`; or your user, through sudo | the live ISO; or an installed Arch | nothing | [Phase 2](Installer-trace#phase-2-the-desktop) |
| 3 | Your packages: `packages/pacman.txt`, with `[multilib]` enabled where one needs it, and `packages/aur.txt` through paru | your user | the installed system | to build paru, then paru's own reviews | [Phase 3](Installer-trace#phase-3-your-packages) |
| 4 | The dotfiles: cloned, linked into place, with the login screen, a fingerprint and zsh. On an encrypted system also an unencrypted login keyring, and last the TPM bound to open the disk, or what is still missing for it | your user | the installed system | to enroll a finger, where there is a reader; on an encrypted system, to store the keyring unencrypted, the disk's passphrase, and where to write a header backup | [Phase 4](Installer-trace#phase-4-the-dotfiles) |

With no phase named, the live ISO runs 1 and 2 and an installed system runs 3 and 4. Phases 3 and 4 refuse to run as root.

Skip phase 1 if you install Arch by hand or with archinstall: clone the installer and run `bootstrap.sh 2 3 4` as your user. A system that phase 1 installed before it encrypted can be [encrypted in place](Disk-encryption#an-existing-install).

## Running a phase again

| Phase | Again |
|---|---|
| 1 | Starts over: it erases the disk again |
| 2, 3 | Updates the system (`pacman -Syu`) and installs what is missing from the lists |
| 4 | Updates the dotfiles, links what is not yet linked, and installs the system files and the login screen afresh. On an encrypted system it binds the TPM once what was missing is there, and again after a firmware update changed what it is bound to |

## When a package fails

Phases 2 and 3 install a list in one pacman transaction. If that fails, each package is tried on its own, and those that still fail (gone from the repositories, a broken AUR build) are skipped instead of stopping the install. The installer names them when it happens and again at the end, so you can install them later. A service is not enabled when its package was skipped.

Phase 1's `pacstrap` is not covered by this: a package that fails there stops the install.

Building paru in phase 3 takes about 4 GB of memory, swap included. If the build fails, for that or any other reason, phase 3 skips the AUR packages and names them.

## When a command fails

Any other command that fails stops the installer with `Failed: <the command>`, and the phases after it do not run. Nothing is rolled back: fix the cause and run the phase again.
