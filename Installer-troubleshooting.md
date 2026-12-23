# Installer troubleshooting

This page lists every message the installer prints when something stops, is skipped or needs your attention, with what it means and what to do. Messages are grouped by where they appear. Two rules hold everywhere: the installer never undoes what it has already done, and phases 2, 3 and 4 can simply be run again once the cause is fixed.

## The installer stopped

**`Failed: <a command>`**
A command the installer ran returned an error. The lines printed just above this one are that command's own error message, and they say what went wrong; the most common cause is a lost internet connection. Later phases were not run. Fix the cause and run the phase again:

```bash
~/Jupiter-installer/bootstrap.sh 3
```

On the live ISO, starting again means phase 1 from the beginning, which erases the disk again. If phase 1 had finished and only phase 2 failed, run phase 2 alone instead:

```bash
~/Jupiter-installer/bootstrap.sh 2
```

**`No network: phases 3 and 4 download packages and the dotfiles. Connect with nmtui ...`**
There was no network connection after waiting 30 seconds, so nothing was started. This usually means the Wi-Fi from the live ISO was not carried over (see [phase 1](Phase-1-Base-system#setting-up-the-new-system), step 49). Connect, then run the installer again:

```bash
nmtui
```

Choose "Activate a connection", pick your network and type its password. Then:

```bash
~/Jupiter-installer/bootstrap.sh
```

**`run phases 3 and 4 as your own user, not as root`**
Phases 3 and 4 set up your home folder. Log in as the user you created in phase 1 and run `bootstrap.sh` without `sudo`.

**You pressed Ctrl+C**
The installer stops at once. What was done so far stays.

## A package could not be installed

**`Failed to install, skipping: <packages>`** and, at the very end, **`Failed to install and skipped: <packages>`**
In phases 2 and 3, a list of packages is installed in one go. If that fails, the installer tries each package on its own and skips the ones that still fail, usually because a package was renamed or removed from the repositories, or an AUR build is broken. Everything else is installed normally. Install the named packages later by hand, or remove them from the list.

If the skipped package is one the desktop needs (from phase 2), the service that belongs to it is not switched on either. Install the package, then run phase 2 again.

Phase 1 is the exception: if a base package cannot be installed there, the install stops with `Failed: pacstrap ...`.

**`Failed to install, skipping: paru <all AUR packages>`**
paru, the program that installs AUR packages, was not built: you answered no to `Build and install paru from it?`, or its download or build failed. Building it needs about 4 GB of memory, counting swap. Run phase 3 again to retry.

## Messages you can ignore

These appear during a normal install. They look like warnings or errors, but nothing is wrong and there is nothing to do.

| Message | Where | Why it is harmless |
|---|---|---|
| `==> WARNING: Possibly missing firmware for module: 'xhci_pci_renesas'` (also `qat_6xxx` and others) | Whenever the boot image is built: in phase 1, in phase 4 on an encrypted system, and after kernel updates | The kernel has drivers for hardware you do not have, and says their firmware files are not installed. Hardware you do have is not affected |
| `warning: <package> is up to date -- skipping` | Phases 2 and 3 | The package is already installed |
| `==> WARNING: Using existing $srcdir/ tree` | AUR builds in phase 3 | The build reuses files it already downloaded |
| Lines about debug symbols or a `-debug` package while a package is built | AUR builds in phase 3 | The build tool also makes a package of debugging data. It is not needed |
| `libfakeroot internal error: payload not recognized!` | AUR builds in phase 3 | A known quirk of the build tool. The package is still built correctly |

## Phase 1

| Message | What it means | What to do |
|---|---|---|
| `Phase 1 runs from the Arch Linux live ISO.` | You started phase 1 on an installed system | Boot the Arch ISO. On an installed system, run `bootstrap.sh 2 3 4` |
| `Boot the live ISO in UEFI mode to install.` | The ISO was started in the old BIOS mode | Reboot and pick the entry for the USB stick that says UEFI in the firmware's boot menu |
| `The firmware is not in Setup Mode, ...` | A notice, not an error. The installer cannot put its own Secure Boot keys into the firmware right now | Either reboot into the firmware's setup, erase its Secure Boot keys and start again, or carry on and let [phase 4](Phase-4-Dotfiles) guide you afterwards |
| `This firmware has no Secure Boot: ...` | A notice. Without Secure Boot the TPM cannot unlock the disk | Carry on. An encrypted disk will ask for its passphrase at every boot |
| `No unused disk has 16 GiB or more.` | Every disk is too small or has something mounted | Unmount the disk you want to use (`umount`), or attach a larger one |
| `'<answer>' is not a valid hostname.` (or username, time zone, locale, keymap, disk) | The answer does not fit the rules in [the questions](Phase-1-Base-system#the-questions) | Type another answer; the question is asked again |
| `The passwords were empty or did not match.` (or `The passphrases ...`) | The two entries differ, or nothing was typed | Type the password again, twice |
| `<disk>: left alone (...)` | A notice. This disk already has data on it or is in use, so it is not offered as a data disk | Nothing. To use it for data, wipe it yourself first and start again |
| `Nothing was changed.` | You did not answer yes to `Erase everything on <disk>?` | Start again when you are sure |
| `Could not enrol the Secure Boot keys: phase 4 says what is left` | The firmware refused the keys | Carry on. Phase 4 tries again and tells you what is missing |

## Phase 2

| Message | What it means | What to do |
|---|---|---|
| `Run phase 1 first, or mount the new system at /mnt.` | On the live ISO, phase 2 installs into `/mnt`, and nothing is mounted there | Run phase 1, or mount your system at `/mnt` by hand first |

## Phase 3

| Message | What it means | What to do |
|---|---|---|
| `Enabled [multilib] in /etc/pacman.conf, for <packages>` | A notice. A package on your list needed the `[multilib]` repository | Nothing. The old file is `/etc/pacman.conf~` |

## Phase 4

| Message | What it means | What to do |
|---|---|---|
| `Could not update <folder>: setting it up as it is` | The dotfiles could not be updated: you are offline, or your copy has changes of its own that do not fit | Nothing now. To update later, run `git pull` in `~/Jupiter-dotfiles` and sort out what it reports |
| `Moved <path> to <path>` | A notice. A file of yours was in the way of a link and was moved to `~/.dotfiles-backup/` | Copy back anything you still need from there |
| `wallust is missing: the first login after installing it renders the theme` | The theme tool was not installed in phase 3 | Install `wallust` (from the AUR). Until then apps keep their default colours |
| `<name> stays the display manager` | Another login manager is already switched on, so Jupiter's login screen was installed but not switched on | See [Login screen](Login-screen) to switch |
| `No fingerprint enrolled: run fprintd-enroll later` | Enrolling a fingerprint failed or was cancelled | Run `fprintd-enroll` when you want to try again |
| `The disk is not encrypted: the login keyring stays as it is, ...` | A notice. Nothing was changed about your keyring | Nothing |
| `Your login keyring is encrypted with your password, ...: run bootstrap.sh 4 from the desktop ...` | The keyring can only be changed through a dialog window, and phase 4 is running in a text login | Log in to the desktop, open a terminal and run `~/Jupiter-installer/bootstrap.sh 4` |
| `The login keyring is still encrypted (the dialog was cancelled, or a new password given): ...` | The dialog was closed without leaving the new password empty | Run phase 4 again and leave the new password empty |

Messages about unlocking the disk, at the end of phase 4 on an encrypted system. After each of them the installer adds `Until then the passphrase unlocks the disk at boot.`

| Message | What it means | What to do |
|---|---|---|
| `No TPM 2.0 here: the passphrase unlocks the disk at boot` | The computer has no TPM chip, or it is switched off in the firmware's setup | Switch the TPM on in the firmware's setup if there is one, then run phase 4 again |
| `This firmware has no Secure Boot, which the TPM needs.` | Unlocking by TPM is not possible on this computer | Nothing. Keep typing the passphrase |
| `This system has no Secure Boot keys of its own: ...` | The system was not installed by phase 1 with encryption, or the keys were deleted | Run `sudo sbctl create-keys`, then phase 4 again |
| `Enrolled the Secure Boot keys, with Microsoft's`, then `Reboot, turn Secure Boot on ...` | Good news: the keys are now in the firmware | Reboot, switch Secure Boot on in the firmware's setup if it is not, then run phase 4 again |
| `sbctl could not enrol the keys: see what it said above.` | The firmware refused the keys | Read sbctl's message above it. Usually the firmware still has some of its own keys: erase all Secure Boot keys in its setup again. If sbctl says some files are immutable, see "The keys cannot be enrolled" below |
| `Secure Boot is off: ...` | Secure Boot has keys but is not enforcing them | Switch it on in the firmware's setup. If the firmware still has its factory keys, erase them first, then run phase 4 again |
| `This boot did not start from the signed kernel image ...` | The computer was started some other way, for example from an old boot entry | Reboot and choose the normal Arch entry, then run phase 4 again |
| `PCR 7 changed since the TPM was enrolled: enrolling it again` | A notice. A firmware update changed what the TPM checks, so the disk is bound again | Type the passphrase when asked |
| `The TPM was reset since it was enrolled: enrolling it again` | A notice. The TPM was cleared (from Windows, say) or switched off and on in the firmware's setup, so it no longer has the key the disk was bound to | Type the passphrase when asked |
| `Reboot and run bootstrap.sh 4 again: the volume key's hash is measured from the next boot on` | One protection could not be completed in this boot | Reboot and run phase 4 once more |

## After the install

**The disk suddenly asks for its passphrase at boot.** This is expected after a firmware update: the TPM noticed that the boot changed and holds the key back. It also happens when the TPM was cleared or reset, from Windows or in the firmware's setup. If `systemd-analyze has-tpm2` says `no`, the firmware has switched the TPM off: switch it on in the firmware's setup first. Type the passphrase, log in and run phase 4 again:

```bash
~/Jupiter-installer/bootstrap.sh 4
```

**You forgot the passphrase and the TPM does not unlock.** Type the recovery key from phase 4 at the passphrase prompt.

**The boot waits about 10 seconds and a data disk is missing.** The disk is not connected. The system starts without it. If the disk is gone for good, remove its line from `/etc/crypttab` and from `/etc/fstab`.

**The keys cannot be enrolled because files are immutable.** Some firmware keeps part of its old Secure Boot keys even after you erase them, and Linux then protects the files that hold them. If sbctl's message names immutable files, lift that protection and run phase 4 again:

```bash
sudo chattr -i /sys/firmware/efi/efivars/KEK-* /sys/firmware/efi/efivars/db-*
```

```bash
~/Jupiter-installer/bootstrap.sh 4
```

**Windows does not appear in the boot menu.** That is expected when Windows is on a disk of its own: Jupiter's boot menu (systemd-boot) only lists systems on its own disk. Start Windows from the firmware's boot menu instead, which most computers open with F8, F11 or F12 right after power-on. It still starts with Secure Boot on, because Microsoft's keys were enrolled next to Jupiter's.

**The computer starts something other than Jupiter.** The installer puts "Linux Boot Manager" first in the firmware's boot order. Some firmware changes that order after a firmware update or a reset to defaults. Open the firmware's setup and move "Linux Boot Manager" back to the top.

**The Wi-Fi is not connected after the reboot.** Connect with `nmtui` ("Activate a connection"). Phase 1 only carries over password-protected Wi-Fi with a plain name ([step 49](Phase-1-Base-system#setting-up-the-new-system)).

**The login screen does not appear.** Press Ctrl+Alt+F2 for a text login. [Login screen](Login-screen#switching-back) says how to go back to another login manager.

**sudo or the login no longer works as expected after phase 4.** Every settings file the installer replaced was kept next to the new one with a `~` at the end of its name. To go back, copy the old one over the new one, for example:

```bash
sudo install -m 0644 /etc/pam.d/sudo~ /etc/pam.d/sudo
```

| File the installer changed | The previous version |
|---|---|
| `/etc/pam.d/sudo` | `/etc/pam.d/sudo~` |
| `/etc/pam.d/polkit-1` | `/etc/pam.d/polkit-1~`, or none: then delete the file to go back |
| `/etc/pam.d/greetd`, `/etc/pam.d/greetd-greeter` | The same names with `~` |
| `/etc/crypttab` | `/etc/crypttab~` |
| `/etc/pacman.conf` | `/etc/pacman.conf~` |
| Your own files in `~/.config/` | `~/.dotfiles-backup/<date>-<time>/` |
| Your login keyring | `~/.local/share/keyrings/login.keyring.<date>-<time>` |

---

Previous: [Phase 4: the dotfiles](Phase-4-Dotfiles) · Related: [Disk encryption](Disk-encryption)
