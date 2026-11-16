# Disk encryption

Unless you say no during the install, Jupiter puts the whole system on an encrypted disk. Once it is fully set up, the disk unlocks by itself when this computer starts, and stays locked everywhere else: in another computer, or when someone boots something else on this one. This page explains how that works, what you will see at boot in each situation, and then walks through setting it up on a real machine, with the way back from every step.

## How it fits together

The idea is a chain. The firmware only starts software you signed, that software is the only thing the TPM gives the disk's key to, and the key opens the disk. Break any link and the key stays locked away, and you fall back to typing the passphrase.

1. **The disk is encrypted with LUKS2.** Everything except the small boot partition is encrypted. A passphrase you choose always unlocks it, whatever else is set up. (Set up in [phase 1](Phase-1-Base-system#preparing-the-disk), step 19.)

2. **The system boots from one signed file.** The kernel, the early startup system (the initramfs) and the kernel's options are packed into a single file, `/boot/EFI/Linux/arch-linux.efi`, called a unified kernel image. It is signed every time it is rebuilt, for example after a kernel update. Because the options are inside the signed file, nobody can change them to get a root shell. The early startup system has no shell at all: if the disk does not unlock, the boot stops. (Phase 1, steps 25, 31, 32 and 57.)

3. **Secure Boot uses keys that belong to this system.** Secure Boot is the firmware feature that refuses to start unsigned software. The installer creates its own signing keys, kept in `/var/lib/sbctl` on the encrypted disk, and enrols them in the firmware. Microsoft's keys are enrolled next to them, because Windows and the firmware built into graphics cards are signed by Microsoft. From then on the firmware starts only the boot loader and the image from point 2. (Phase 1, steps 51 to 53, or [phase 4](Phase-4-Dotfiles#unlocking-the-disk-with-the-tpm), step 21.)

4. **The TPM holds a second key to the disk.** The TPM is a chip that keeps secrets and releases them only when the computer started the way it expects. It keeps a running record of each boot in numbered slots called PCRs. The disk's key is tied to two of them:
   - **PCR 7** records the state of Secure Boot and which keys are enrolled. If Secure Boot is switched off, or its keys are changed, PCR 7 is different and the TPM keeps the key.
   - **PCR 15** records which encrypted disks have been unlocked so far in this boot. The key is only released while PCR 15 is still empty, that is, before any disk has been unlocked. Once the system is running, nothing can ask the TPM for the key any more, not even root.

   So the key is released only to your signed image, at the very start of the boot. (Phase 4, step 22.)

5. **The early startup system accepts only your disk.** An attacker could swap in a disk of their own that claims to be yours, hoping you type your passphrase into their system. To prevent that, the signed image carries a fingerprint of your disk's key (the `fixate-volume-key` option in `/etc/crypttab`) and refuses any disk that does not match, before it asks for anything. An unencrypted disk cannot stand in either: the kernel's options name the root as `/dev/mapper/root`, which exists only once your encrypted disk has been unlocked, never by a file system's UUID, which any disk could copy. (Phase 4, step 23; phase 1, step 31.)

6. **A recovery key and a header backup are the way out.** The recovery key is a long generated password that unlocks the disk if the TPM refuses and you have forgotten the passphrase. The header is the small part of the disk that holds all its keys; with a backup of it you can repair the disk if that part is ever damaged. (Phase 4, steps 24 and 25.)

Three more things build on the encrypted disk:

- **Data disks.** Other empty disks can be encrypted too, if you choose them during the install. Each one is unlocked at boot by a key file that lives on the encrypted system disk, so it opens without a question, and your passphrase works as a fallback. (Phase 1, [steps 33 to 37](Phase-1-Base-system#data-disks).)
- **The login keyring is stored without a password.** Apps keep their sign-ins in the login keyring. Because the disk underneath is encrypted, the keyring does not need a password of its own, and so it opens even when you log in with a fingerprint. (Phase 4, [steps 10 to 13](Phase-4-Dotfiles#the-login-keyring).)
- **A fingerprint** can log you in, unlock the screen, and answer `sudo` and administrator prompts. (Phase 4, [steps 14 to 17](Phase-4-Dotfiles#fingerprint-and-shell).)

### What this leaves to you

The TPM releases the key to your signed image without a PIN. From then on, what stands between someone holding the computer and your files is the login screen. Three things follow:

- **Set a password on the firmware's setup.** Without one, anyone can switch Secure Boot off there and start a program that asks for your passphrase the way the real prompt does. The real prompt only appears after a firmware update (see the table below); be suspicious of one that comes from nowhere.
- **Install firmware updates** (`fwupdmgr refresh && fwupdmgr update`; [phase 3](Phase-3-Packages) installs `fwupd`). They carry the list of boot loaders Microsoft has withdrawn its signature from, which this computer would otherwise still start.
- **Fingerprints are limited, not unlimited.** At the login screen, five fingerprints that do not match within a quarter of an hour switch the reader off for ten minutes, across reboots too; the screen says "Fingerprint not recognised: type the password". Your password keeps working and switches the reader back on. The lock screen falls back to the password after three.

> [!NOTE]
> Kernel lockdown (`lockdown=integrity`) is deliberately left off. It would refuse to load NVIDIA's driver, which Arch ships unsigned.

## What you see at boot

| Situation | What happens |
|---|---|
| Phase 4 has not set up the TPM yet | You are asked for the passphrase |
| Everything is set up and nothing changed | Nothing is asked. The login screen appears |
| The computer has no TPM 2.0 or no Secure Boot, or Secure Boot is switched off | You are asked for the passphrase at every boot |
| After a firmware update, or an update of the firmware's list of revoked keys (the "dbx", which `fwupd` installs) | You may be asked for the passphrase once. Type it, log in and run `~/Jupiter-installer/bootstrap.sh 4`, which sets up the TPM for the new state |
| After a kernel update | Nothing is asked. The new image is signed automatically |
| Someone changed the boot image, or it is not signed | The firmware refuses to start it |
| The disk is put into another computer, or another system is booted on this one | The TPM releases nothing. Only the passphrase or the recovery key unlocks the disk |
| A data disk is not connected | The system waits 10 seconds for it in the background and starts without it. The login screen does not wait |

## An existing install

A Jupiter system that was installed before the installer could encrypt can be encrypted where it is, without reinstalling. You do it from the Arch live ISO. The procedure lives in the installer's repository, where every command of it is tested automatically: [Encrypting an existing install](https://github.com/skullduggerry/Jupiter-installer/blob/main/docs/encrypt-an-existing-install.md).

## Setting it up on a real computer

Everything below was first tried in a virtual machine. This list covers what only real firmware, a real fingerprint reader and you can do. It was written for a Framework 13 laptop (AMD) and for a desktop with an NVIDIA card that also starts Windows from a second disk, but it applies to any machine. Do the steps in order. If you have several machines, finish one before starting the next, and do a machine that also runs Windows last.

Each step says how to undo it, under "Way back".

### Before you touch anything

1. **Make a backup, and check that you can read it.** Put it on another disk: your home folder (including `~/.local/share/keyrings/`), `/etc`, and anything else you want to keep.
   - Way back: this backup is the way back for everything else.

2. **If the computer also runs Windows: deal with BitLocker.** Changing the Secure Boot keys changes what BitLocker checks, and it would then demand its recovery key. In Windows, look at its state:

   ```
   manage-bde -status
   ```

   If `C:` is protected, first save its recovery key (in your Microsoft account, or print it). Then pause BitLocker for the next three restarts, in a PowerShell window opened as administrator:

   ```
   Suspend-BitLocker -MountPoint C: -RebootCount 3
   ```

   - Way back: `Resume-BitLocker -MountPoint C:`. It also resumes by itself after the three restarts.

3. **Set an administrator password in the firmware's setup**, so that nobody can switch Secure Boot off or erase its keys without it. On a Framework: BIOS Setup → Security → Administrator Password. Keep this password with the recovery key.
   - Way back: clear the password in the same menu.

### Put Secure Boot into Setup Mode

4. **Erase the firmware's Secure Boot keys.** In the firmware's setup, open the Secure Boot page and choose the option that erases or clears all keys (on a Framework: "Erase all Secure Boot Settings"). Leave Secure Boot itself enabled. The firmware is now in Setup Mode: it accepts new keys, and until it gets them it starts unsigned software.
   - Way back: "Restore Factory Keys" or "Install default keys" in the same menu.

### Install, or encrypt what is there

Do step 5 or step 6, not both.

5. **A fresh install.** Boot the Arch ISO and run the installer as [Installing](Installing) describes. Things to watch for:
   - The first question is your keyboard layout. Answer it correctly: the passphrase you type afterwards is typed in that layout, and so is the one you type at boot.
   - Phase 1 must *not* print the notice that the firmware is not in Setup Mode. If it does, step 4 did not take.
   - The disk list shows what each disk holds. With more than one disk there is no default: type the name of the disk to erase, and check it twice.
   - Answer yes to `Encrypt`.
   - If Windows is on another disk, that disk must be listed as `left alone`, and you must never be asked about it.
   - Way back: nothing on the disk you chose is kept. The other disks are untouched.

6. **Encrypting an existing install in place.** Follow [Encrypting an existing install](https://github.com/skullduggerry/Jupiter-installer/blob/main/docs/encrypt-an-existing-install.md) from the ISO, one step at a time, checking each output it tells you to check.
   - Way back: if its long step 3 is interrupted, it can be resumed with `cryptsetup reencrypt --resume-only`. Otherwise, the backup from step 1.

### First boot, and phase 4

7. **Start the computer. It asks for the disk's passphrase.** That is expected this once: the TPM has not been set up yet.

8. **Run phase 4.** It sets up the TPM, shows a recovery key, and offers a header backup.

   ```bash
   ~/Jupiter-installer/bootstrap.sh 4
   ```

   Write the recovery key down or photograph it, and keep it away from the computer. For the header backup, give a path on a USB stick; afterwards move that file somewhere safe and delete it from the stick if you carry the stick around.
   - Way back: this removes the TPM's key again, and the passphrase always keeps working:

     ```bash
     sudo systemd-cryptenroll --wipe-slot=tpm2 /dev/<system partition>
     ```

9. **Reboot.** This time no passphrase is asked, and the login screen appears.

10. **Check that everything is in place.** Run these four commands:

    ```bash
    sudo systemd-cryptenroll /dev/<system partition>
    ```

    It should list three ways to unlock: `password`, `tpm2` and `recovery`.

    ```bash
    sbctl status
    ```

    It should say that Secure Boot is enabled, that Setup Mode is disabled, and show an owner ID.

    ```bash
    sudo sbctl verify
    ```

    It should say that `arch-linux.efi` and `systemd-bootx64.efi` are signed, and that `vmlinuz-linux` is not. That last one is intended: the bare kernel must not be bootable on its own.

    ```bash
    bootctl status
    ```

    It should show that the unified kernel image was booted, with Secure Boot on.

11. **If the computer also runs Windows: check that it still starts.** Windows on its own disk does not appear in Jupiter's boot menu; start it from the firmware's boot menu (usually F8, F11 or F12 at power-on). Also check that an NVIDIA card still shows the firmware's screens. Both work because Microsoft's keys were enrolled next to yours. The computer should start Jupiter by default, since "Linux Boot Manager" is put first in the boot order; if a firmware update changes that order, move it back in the firmware's setup.
    - Way back: "Restore Factory Keys" from step 4.
    - If enrolling the keys failed because sbctl reported immutable files, see [Installer troubleshooting](Installer-troubleshooting#after-the-install).

### Fingerprint

12. **Log in with your fingerprint.** Phase 4 offered to enrol a fingerprint if none was enrolled. At the login screen the field reads "Password or fingerprint", and the reader waits for a touch as the screen opens; later, press Enter on the empty field and touch the reader. Also check:
    - A fingerprint that is not recognised three times in a row is reported, and the password still works.
    - After five that are not recognised, Enter on the empty field says "Fingerprint not recognised: type the password" for ten minutes. Logging in with the password ends that at once.
    - Typing the password logs you in at once, without waiting for the reader.
    - On a computer without a reader, Enter on the empty field says "No password entered!".

13. **Check that your saved sign-ins survived a fingerprint login.** After logging in with your fingerprint, apps that store their sign-in in the keyring, such as Nextcloud, should still be signed in. You can also ask for a stored secret directly, for example:

    ```bash
    secret-tool lookup app nextcloud
    ```

14. **Check that a text login still asks for the password.** Press Ctrl+Alt+F2 and log in there.

15. **Check `sudo` and the administrator prompt.**

    ```bash
    sudo true
    ```

    ```bash
    pkexec true
    ```

    For each, a fingerprint should be enough. The password should be asked after three misses, or after 10 seconds without a touch. Watch how the administrator prompt window asks for the fingerprint; this could not be tested in the virtual machine.
    - Way back for the login screen and `sudo`: the previous settings were kept as `/etc/pam.d/greetd~` and `/etc/pam.d/sudo~`. Put one back like this:

      ```bash
      sudo install -m 0644 /etc/pam.d/greetd~ /etc/pam.d/greetd
      ```

    - Way back for the administrator prompt: delete `/etc/pam.d/polkit-1` to return to the packaged version, or put back `polkit-1~` if there is one.

      ```bash
      sudo rm /etc/pam.d/polkit-1
      ```

### The login keyring

16. **Run phase 4 once from inside the desktop**, in a terminal window, if you already had a login keyring with a password. It asks whether to store the keyring without a password. Say yes. A dialog from the keyring program opens: type your login password, leave the new password empty, and confirm that you want it stored unencrypted. This dialog could not be shown in the virtual machine, so look at it carefully here. Afterwards:
    - This prints `[keyring]`:

      ```bash
      head -c 9 ~/.local/share/keyrings/login.keyring
      ```

    - Next to it there is a file `login.keyring.<date>-<time>`: the original, still password-protected.
    - Your apps are still signed in.
    - Way back: log out, log in at a text login (Ctrl+Alt+F2), copy `login.keyring.<date>-<time>` over `login.keyring`, then log in to the desktop with your password.

### Boot time

17. **Measure the boot.** On real hardware these also show the time spent in the firmware and in the boot loader, which the virtual machine could not. [Boot time](Boot-time#with-an-encrypted-disk) has the virtual machine's numbers to compare with.

    ```bash
    systemd-analyze
    ```

    ```bash
    systemd-analyze critical-chain
    ```

### Later on

18. **After a firmware update, expect one passphrase prompt.** The same goes for an update of the firmware's list of revoked keys, which `fwupd` installs. Type the passphrase, then run phase 4 again so the TPM matches the new firmware. Kernel updates need nothing.

    ```bash
    ~/Jupiter-installer/bootstrap.sh 4
    ```

19. **If you paused BitLocker in step 2, check that it is active again.** In Windows:

    ```
    manage-bde -status
    ```

20. **If a data disk is removed for good**, delete its line from `/etc/crypttab` and from `/etc/fstab`. Otherwise every boot waits 10 seconds for it in the background.
