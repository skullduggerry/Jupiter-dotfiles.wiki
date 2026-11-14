# Disk encryption

Unless you decline it, the installer puts the system on an encrypted disk that opens by itself at boot on this computer and nowhere else. This page says how the pieces fit together, and how to roll it out on real hardware, step by step, with the way back from each step. Each piece links to the installer step that sets it up.

## How it fits together

| Piece | What it does | Where the installer sets it up |
|---|---|---|
| LUKS2 on the root partition | Everything but the EFI system partition is encrypted. A passphrase always opens it | [Phase 1](Phase-1-Base-system#preparing-the-disk), step 18 |
| A systemd initramfs | Opens the root at boot, and asks for the passphrase in your console keymap, on any keyboard. It has no shell, and its emergency shell is locked: a volume that will not open stops the boot | [Phase 1](Phase-1-Base-system#settings-written-before-the-packages), steps 24 and 41 |
| One signed kernel image | Kernel, initramfs and kernel command line in one file, `/boot/EFI/Linux/arch-linux.efi`, signed each time mkinitcpio builds it. The bare kernel is never signed | [Phase 1](Phase-1-Base-system#making-it-bootable), steps 30, 31 and 55 |
| Secure Boot keys of the system's own | The firmware starts only what these keys signed: systemd-boot and that image. Microsoft's keys are enrolled beside them, for Windows and for graphics cards' firmware | [Phase 1](Phase-1-Base-system#making-it-bootable), steps 49 to 51, or [phase 4](Phase-4-Dotfiles#unlocking-the-disk-with-the-tpm), step 21 |
| A TPM slot | The TPM gives the disk's key only while Secure Boot's state and keys are unchanged (PCR 7) and before any volume has been opened in this boot (PCR 15 still zero). So the disk opens with nothing typed, for this signed image alone | [Phase 4](Phase-4-Dotfiles#unlocking-the-disk-with-the-tpm), step 22 |
| A fixed volume key | The initramfs refuses a volume that is not this one, so a disk put in its place never gets a passphrase typed into it | [Phase 4](Phase-4-Dotfiles#unlocking-the-disk-with-the-tpm), step 23 |
| A recovery key and a header backup | The recovery key opens the disk where the TPM will not and the passphrase is forgotten. The header backup is the only way back from a damaged LUKS header | [Phase 4](Phase-4-Dotfiles#unlocking-the-disk-with-the-tpm), steps 24 and 25 |
| Data disks | Other empty disks, only if you choose them: encrypted with the same passphrase, and opened at boot by a key file kept on the encrypted system | [Phase 1](Phase-1-Base-system#data-disks), steps 32 to 36 |
| An unencrypted login keyring | The disk under it is encrypted, so the keyring opens however you logged in, a finger included | [Phase 4](Phase-4-Dotfiles#the-login-keyring), steps 10 to 13 |
| A fingerprint | Logs in (Enter on an empty password field), unlocks, and answers sudo and polkit | [Phase 4](Phase-4-Dotfiles#fingerprint-and-shell), steps 14 to 17 |

Kernel lockdown (`lockdown=integrity`) is left off: it refuses Arch's `nvidia-open` modules, which are unsigned.

## What opens the disk

| When | What happens |
|---|---|
| Before phase 4 has bound the TPM | The passphrase is asked at boot |
| Bound, nothing changed | Nothing is asked: straight to the login screen |
| No TPM 2.0, no Secure Boot, or Secure Boot off | The passphrase is asked at every boot |
| After a firmware update, or an update of the revocation list (dbx, through fwupd) | The passphrase may be asked once. Type it, then run `~/Jupiter-installer/bootstrap.sh 4`, which binds the TPM again |
| After a kernel update | Nothing: the new image is signed, and the binding does not depend on it |
| A kernel image that was changed, or is not signed | Secure Boot does not start it |
| The disk in another computer, or another system booted on this one | The TPM gives nothing; the passphrase or the recovery key opens it |
| A data disk is missing | The boot waits 10 seconds for it in the background and goes on; the login screen does not wait. Remove its lines from `/etc/crypttab` and `/etc/fstab` if it is gone for good |

## An existing install

A system that phase 1 installed before it encrypted can be encrypted where it is, from the live ISO, without reinstalling. The procedure is in the installer's repo, where the tests run every command of it: [Encrypting an existing install](https://codeberg.org/skullduggery/Jupiter-installer/src/branch/main/docs/encrypt-an-existing-install.md).

## Rolling it out on real hardware

Everything here was first run in a virtual machine (Jupiter-testing's `scripts/vm.sh`). This list is what only real firmware, a real fingerprint reader and you can do. It was written for a Framework 13 (AMD) and for a desktop with an NVIDIA card that starts Windows from another disk. Do the steps in order, one machine at a time, a machine that also runs Windows last. Each step has a way back.

### 0. Before anything

- [ ] **A backup you have read back**, on another disk: the home (with `~/.local/share/keyrings/`), `/etc`, and anything else you keep.
  - Way back: this backup.
- [ ] **With Windows: BitLocker.** In Windows, `manage-bde -status`. If `C:` is protected, save its recovery key (Microsoft account, or print it), then suspend it for the next reboots, in an administrator's PowerShell: `Suspend-BitLocker -MountPoint C: -RebootCount 3`. Changing the Secure Boot keys changes PCR 7, and BitLocker would otherwise ask for its recovery key.
  - Way back: `Resume-BitLocker -MountPoint C:` (it also resumes by itself after the count).
- [ ] **A firmware administrator password** (Framework: BIOS Setup → Security → Administrator Password; a desktop: its board's equivalent), so that nobody turns Secure Boot off or erases the keys without it. Keep it with the recovery key.
  - Way back: clear it in the same menu.

### 1. Secure Boot in Setup Mode

- [ ] In the firmware's setup → Secure Boot, erase (clear) all Secure Boot keys (Framework: "Erase all Secure Boot Settings"). Leave Secure Boot enabled. The firmware is now in Setup Mode, and starts unsigned code until keys are enrolled.
  - Way back: "Restore Factory Keys" or "Install default keys" in the same menu.

### 2. Install, or encrypt in place

One of the two.

- [ ] **A fresh install.** Boot the Arch ISO and run `bootstrap.sh` ([Installing](Installing)). Phase 1 must *not* print the Setup Mode notice. Answer yes to `Encrypt`, and choose a passphrase in the keymap you will type it in at boot. With Windows on another disk, that disk must be listed as `left alone` and never asked about.
  - Way back: nothing on the disk you chose is kept; the others are untouched (the virtual machine checks a foreign disk byte for byte).
- [ ] **An existing install, encrypted in place.** Follow [Encrypting an existing install](https://codeberg.org/skullduggery/Jupiter-installer/src/branch/main/docs/encrypt-an-existing-install.md) from the ISO, step by step, checking each output it tells you to check.
  - Way back: its step 3 can be resumed (`cryptsetup reencrypt --resume-only`); otherwise the backup from step 0.

### 3. First boot, then phase 4

- [ ] The disk asks for its passphrase once. That is expected: there is no TPM slot yet.
- [ ] Run phase 4, with `~/Jupiter-installer/bootstrap.sh 4`. It binds the TPM, shows a recovery key once, and offers a header backup. **Write the recovery key down or photograph it, and keep it off the machine.** Give the header backup a path on a USB stick, then move it somewhere safe and delete it from the stick you carry.
  - Way back: `sudo systemd-cryptenroll --wipe-slot=tpm2 /dev/<root partition>` removes the TPM slot; the passphrase always remains.
- [ ] Reboot: no passphrase is asked, straight to the login screen.
- [ ] Check what is in place:
  - `sudo systemd-cryptenroll /dev/<root partition>` lists `password`, `tpm2` and `recovery`;
  - `sbctl status` says Secure Boot enabled, Setup Mode disabled, and an owner GUID;
  - `sudo sbctl verify` says `arch-linux.efi` and `systemd-bootx64.efi` are signed, `vmlinuz-linux` is not;
  - `bootctl status` shows the kernel image booted, with Secure Boot.
- [ ] With Windows: the firmware's boot menu still starts it (it is signed by Microsoft, whose keys were enrolled beside yours), and the NVIDIA card shows the firmware's screen (its firmware is signed by Microsoft too).
  - Way back: step 1's "Restore Factory Keys".

### 4. Fingerprint

- [ ] Phase 4 asked to enrol a finger if none was. At the login screen the field says "Password, or Enter for a finger": press Enter on the empty field, touch the reader, and you are in. A wrong finger three times says so, and the password still works. Without a reader, Enter on an empty field says "No password entered!". Typing the password never waits on the reader.
- [ ] After logging in with a finger, `secret-tool lookup app nextcloud` (or whatever you keep) returns the secret, and the apps that keep a sign-in in the keyring are still signed in.
- [ ] A text login (Ctrl+Alt+F2) asks for the password as ever.
- [ ] `sudo true` and `pkexec true`: a finger is enough, or the password after three misses or the timeout. Watch how the polkit agent shows "Place your finger": that could not be tested in the virtual machine.
  - Way back: `/etc/pam.d/greetd~` and `/etc/pam.d/sudo~` are the previous stacks (`sudo install -m 0644 /etc/pam.d/greetd~ /etc/pam.d/greetd`). For polkit, `sudo rm /etc/pam.d/polkit-1` returns to the package's own (`/usr/lib/pam.d/polkit-1`), or restore `polkit-1~` if one was there.

### 5. The keyring

- [ ] Run phase 4 from the desktop: it needs gnome-keyring's dialog. It asks to store the existing encrypted login keyring unencrypted. Say yes, and in gnome-keyring's dialog type your login password, then leave the new password empty and confirm storing it unencrypted. The dialog could not be shown in the virtual machine, so check it here. Afterwards:
  - `head -c 9 ~/.local/share/keyrings/login.keyring` prints `[keyring]`;
  - `login.keyring.<date>-<time>` beside it is the encrypted original;
  - the apps that keep a sign-in in the keyring are still signed in.
  - Way back: log out to a text login, copy `login.keyring.<date>-<time>` over `login.keyring`, and log in again with the password.

### 6. Boot time

- [ ] `systemd-analyze` and `systemd-analyze critical-chain`: unlike in the virtual machine, they show the firmware's and the boot loader's time too. What the virtual machine measured, and what a missing data disk costs, is in [Boot time](Boot-time#with-an-encrypted-disk).

### 7. Later

- [ ] After a firmware update or a dbx update (fwupd), the disk may ask for its passphrase once: type it, then run `bootstrap.sh 4` again, which binds the TPM to the new state. Kernel updates need nothing.
- [ ] With Windows: if BitLocker was suspended in step 0, check that `manage-bde -status` shows it protected again.
