# Phase 4: the dotfiles

Phase 4 turns the installed packages into the Jupiter desktop. It fetches [Jupiter-dotfiles](https://github.com/skullduggerry/Jupiter-dotfiles), links its configuration into your home folder, installs the login screen, offers to enrol a fingerprint, and, on an encrypted system, sets the disk up to unlock by itself at boot. You run it as your own user on the installed system. It is safe to run again at any time: it only does what is still missing. Several steps use `sudo`, so you are asked for your own password a few times along the way. The code is in `jupiter/phase4.py`, `jupiter/keyring.py` and `jupiter/tpm.py`.

> [!NOTE]
> On an encrypted system, phase 4 may have to be run more than once, with a reboot in between: it cannot set up the TPM unlock until Secure Boot is switched on with the system's own keys. Each run tells you exactly what to do next. The usual sequence is under "Unlocking the disk with the TPM" below.

## Fetching and linking the dotfiles

Like phase 3, phase 4 only starts once there is a network connection.

1. **The dotfiles are fetched** into `~/Jupiter-dotfiles`. If they are already there, they are updated instead; if the update fails, for example because you are offline, the installer warns and carries on with what is there.
   - Runs: `git clone` the first time, `git pull --ff-only` afterwards.
2. **Your copy of the dotfiles is set up to push over SSH**, while it keeps fetching over HTTPS. Fetching then needs no key, and pushing your own changes uses your SSH key. This is skipped if you set the push address to nothing ([Customising](Customising)).
   - Runs: `git remote set-url --push origin <address>`.
3. **Everything in the dotfiles' `.config/` folder is linked into `~/.config/`**, and `.zshrc` into your home folder. Because these are links, editing a file in `~/Jupiter-dotfiles` changes the running desktop directly. If a file or folder of the same name is already there, it is moved to `~/.dotfiles-backup/<date>-<time>/` first, so nothing of yours is deleted. A link that is already correct is left alone.
4. **Left-over links are removed**: links in `~/.config/` that point to something the dotfiles no longer contain.

## Setting up the desktop

5. **Other notification programs are blocked** (`dunst`, `mako`, `swaync`), because the Jupiter shell shows notifications itself and one of these would otherwise take them over.
   - Runs: `systemctl --user mask dunst.service mako.service swaync.service`.
6. **The colour theme is generated**, so that the terminal, the editor and other apps match the desktop from the first login. The first theme is Oxocarbon-Dark. If `wallust` is not installed (it comes from the AUR list in phase 3), the installer warns, and the theme is generated at the first login after you install it.
   - Runs: `.config/wallust/apply.sh` from the dotfiles.
7. **The dotfiles' system files are installed**, the few files that have to live outside your home folder. [Scripts](Scripts#system-files) lists them.
   - Runs: `sudo scripts/install-system.sh` from the dotfiles.
8. **The login screen is installed** into `/etc/greetd`, with your current wallpaper and theme. [Scripts](Scripts#login-screen-files) lists the files.
   - Runs: `sudo scripts/install-greeter.sh` from the dotfiles.
9. **The login screen is switched on** for the next boot. If another login manager, such as SDDM, is already switched on, it is left in charge and the installer says so; [Login screen](Login-screen) explains how to switch.
   - Runs: `sudo systemctl enable greetd`.

## The login keyring

The login keyring is where apps store passwords and sign-ins. Normally it is encrypted with your login password and opened when you type that password at the login screen. A fingerprint gives it no password to open with. So on an encrypted disk the keyring is stored without a password of its own: the disk already protects it, and it opens however you log in. On an unencrypted disk the keyring is left as it is.

10. **The installer checks whether the system disk is encrypted.** If it is not, it says that the keyring stays as it is, and steps 11 to 13 are skipped. After a fingerprint login on such a system, the keyring stays locked until you enter your password.
11. **If you have no login keyring yet, an empty one without a password is created**, in `~/.local/share/keyrings/`.
12. **If your keyring is password-protected and you are not in the desktop**, the installer only warns: changing it needs a dialog window, so run phase 4 again later from a terminal inside the desktop. On a fresh install there is no keyring yet, so this does not come up.
13. **If your keyring is password-protected and you are in the desktop**, the installer asks whether to store it without a password, keeping what is in it. If you say yes, a dialog from the keyring program opens: type your current login password, leave the new password empty, and confirm. The installer never sees a password. A copy of the old keyring is kept next to it as `login.keyring.<date>-<time>`.

## Fingerprint and shell

14. **The installer looks for a fingerprint reader.** If there is none, steps 15 to 17 are skipped.
    - Runs: `fprintd-list <user>`.
15. **If no fingerprint is enrolled yet, it asks** `Enroll a fingerprint, to log in, unlock, and for sudo and polkit? [Y/n]`. If you press Enter or say yes, you touch the reader several times until it has recorded your fingerprint. If enrolling fails, it warns and goes on; you can do it later with `fprintd-enroll`.
16. **`sudo` is set to accept a fingerprint.** When sudo asks, touch the reader. After three failed tries, or 10 seconds without a touch, it asks for your password as before. If an older version of the installer had already added a fingerprint line without these limits, the line is replaced. The previous settings file is kept as `/etc/pam.d/sudo~`.
    - Changes: the line `auth sufficient pam_fprintd.so max-tries=3 timeout=10` is added at the top of `/etc/pam.d/sudo`.
17. **The desktop's administrator prompts are set to accept a fingerprint** in the same way. These are the password windows that appear when an app needs administrator rights.
    - Changes: the same line is added at the top of `/etc/pam.d/polkit-1`.
18. **zsh becomes your login shell**, if it is installed and not already yours.
    - Runs: `sudo chsh --shell /usr/bin/zsh <user>`.

Steps 16 and 17 are done whenever there is a reader, even if you said no in step 15, so that a fingerprint you enrol later works at once.

## Unlocking the disk with the TPM

This part only happens on an encrypted system, and it comes last. The goal is a disk that unlocks by itself at boot, on this computer, as long as nobody has tampered with how it boots. Until it succeeds, the disk simply asks for its passphrase at every boot. [Disk encryption](Disk-encryption) explains the idea.

When it gets that far, you are asked three things, in this order: the disk's passphrase (step 22), the disk's passphrase a second time (step 24), and where to write a header backup (step 25).

19. **The installer finds the encrypted system partition.** If the system is not encrypted, phase 4 ends here.
20. **It checks for a TPM 2.0 chip.** If there is none, it says so and ends: the passphrase keeps unlocking the disk.
21. **It checks that Secure Boot is ready.** It goes through the list below and stops at the first thing that is missing, telling you what to do. After doing it, run phase 4 again.

    | If this is the case | The installer |
    |---|---|
    | The firmware has no Secure Boot | Says so. The disk cannot be unlocked by the TPM on this computer |
    | The system has no Secure Boot keys of its own | Tells you to create them with `sudo sbctl create-keys` |
    | The firmware is in Setup Mode | Enrols the system's keys now, then tells you to reboot and switch Secure Boot on in the firmware's setup |
    | Secure Boot is switched off | Tells you to switch it on in the firmware's setup. If the firmware still has its factory keys, erase them there first, so that the installer can enrol its own |
    | The computer was not started from the signed boot image | Tells you to boot `/boot/EFI/Linux/arch-linux.efi` |

22. **The disk is bound to the TPM.** The installer asks for the disk's passphrase and adds a second way to unlock the disk: a key that only this computer's TPM can release. The TPM only releases it when Secure Boot is in exactly the state it is in now, and only at the very start of the boot. If a firmware update has changed that state since the last time, this step binds the disk again. [Disk encryption](Disk-encryption#how-it-fits-together) says exactly what the key is bound to.
    - Runs: `sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto --tpm2-pcrs=...` on the system partition.
23. **The boot image is told to use the TPM, and to accept only this disk.** The disk's line in `/etc/crypttab` is extended, and the boot image is built again. With this, the early boot refuses any disk that merely pretends to be yours, before a passphrase could be typed into it. The previous file is kept as `/etc/crypttab~`. If building the boot image fails, the previous `/etc/crypttab` is put back, so that running phase 4 again tries the whole step again. Sometimes the installer needs one more reboot to finish this; it then says `Reboot and run bootstrap.sh 4 again`.
    - Runs: `sudo mkinitcpio --allpresets`.
24. **A recovery key is created, the first time only.** It is a long generated key that unlocks the disk if the TPM refuses and you have forgotten the passphrase. It asks for the passphrase once more.
    - Runs: `sudo systemd-cryptenroll --recovery-key` on the system partition.
25. **A backup of the disk's header is offered**, if anything changed in steps 22 to 24. The header is the small part of the disk that holds all its keys; if it is damaged, nothing can unlock the disk. The installer asks `Write a header backup to (a new file; empty: skip):`. Give a path on a USB stick, or press Enter to skip. If nothing changed, it prints `The TPM unlocks the disk; nothing to change` instead.

> [!NOTE]
> On a system installed before the kernel's options named the root as `root=/dev/mapper/root`, phase 4 first rewrites `/etc/kernel/cmdline` to say so (the old file is kept as `cmdline~`) and builds the boot image again. It says `The kernel image now names the root as /dev/mapper/root`. This happens whether or not the TPM can be bound yet, and the TPM's key does not need enrolling again. [Disk encryption](Disk-encryption#how-it-fits-together), point 5, says why.

> [!WARNING]
> The recovery key in step 24 is shown once and stored nowhere. Write it down or photograph it, and keep it away from this computer.

**The usual sequence on a fresh encrypted install.** If the firmware was in Setup Mode during phase 1, the keys are already enrolled and there is nothing to do in the firmware's setup: start the system and run phase 4. It binds the TPM in one go, or asks for one more reboot (step 23). Only if step 21 reports that Secure Boot is switched off do you need to go into the firmware's setup and switch it on. If the firmware was not in Setup Mode during phase 1, the first run of phase 4 stops at step 21 and tells you what to change there.

```bash
~/Jupiter-installer/bootstrap.sh 4
```

## After phase 4

Reboot. The login screen appears, and, once the TPM is bound, without any passphrase prompt before it.

---

Previous: [Phase 3: your packages](Phase-3-Packages) · Next: [Installer troubleshooting](Installer-troubleshooting)
