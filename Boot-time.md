# Boot time

What the installer and the dotfiles do to get to the login screen sooner, what each change is worth, and how to do or undo it by hand on a system that was set up before they did.

The numbers are from a Framework 13 (AMD Ryzen 7040, NVMe, no disk encryption), measured with `systemd-analyze` and the journal in November 2026. The boot there went from 16.5 s to 12.3 s, and the login screen appears 3.3 s sooner.

| Phase | Before | After |
|---|---|---|
| Firmware | 5.8 s | 6.3 s (varies between boots) |
| Boot loader | 4.1 s | 0.6 s |
| Kernel and initramfs | 4.7 s | 1.2 s |
| Userspace, to `graphical.target` | 2.0 s | 4.1 s |
| Total | 16.5 s | 12.3 s |

Nearly all of the gain is the boot menu. The initramfs change moves the graphics driver's load out of the kernel phase and into userspace, so the last two rows trade places: together they are about 0.4 s shorter.

## What is set up

| Change | Where | Set up by | Worth |
|---|---|---|---|
| No boot menu wait | `timeout 0` in `/boot/loader/loader.conf` | installer, phase 1 | 3.4 s where the menu waited 3 s |
| A smaller initramfs | `HOOKS` in `/etc/mkinitcpio.conf.d/jupiter.conf`, without `kms`, `keymap`, `consolefont` and `fsck` | installer, phase 1 | the image halves; see above |
| A quiet kernel | `quiet loglevel=3` on the kernel command line | installer, phase 1 | no messages drawn to the screen |
| No TPM measurements | ten `systemd-tpm2-*` and `systemd-pcr*` units masked | installer, phase 2, unless a disk holds a LUKS volume | about 0.5 s of unit time |
| A bare login screen session | a `ConditionUser=!greeter` drop-in on eleven user units | dotfiles, `scripts/install-system.sh` | 3 s of CPU and 770 MB before login, little wall time |

**The boot menu.** Hold Space at power-on to get it back for one boot.

**The initramfs.** It only has to find the root file system. With `kms` the graphics driver loads there, and the root is not mounted until it has finished. Btrfs has nothing to check at boot, and with no encryption nothing is typed before the system is up, so the console's keymap and font wait for `systemd-vconsole-setup`. `keyboard` stays, for the emergency shell.

**The TPM units.** They record the boot in the TPM for something that unlocks against it later: an encrypted disk or a sealed credential. Phase 1 makes neither. Phase 2 leaves them alone when `lsblk` shows a LUKS volume.

**The login screen's session.** The greeter's Hyprland starts `hyprland-session.target` like any session, and the desktop portal is then started over D-Bus. That used to bring up the portals, PipeWire, WirePlumber, the accessibility bus and the polkit agent for a password box. The drop-in (`etc/systemd/user/not-greeter.conf` in the dotfiles) makes the greeter's user manager skip them; your own session is untouched.

## Doing it by hand

On a system installed before these changes, as root. Keep a copy of the boot image first: with one image on the ESP, a broken one needs a USB stick to repair.

```bash
sudo cp -p /boot/EFI/Linux/arch-linux.efi /boot/EFI/Linux/arch-linux-known-good.efi   # a UKI; skip with a plain initramfs
sudo sed -i 's/^timeout .*/timeout 0/' /boot/loader/loader.conf
echo 'HOOKS=(base udev autodetect microcode modconf keyboard block filesystems)' | sudo tee /etc/mkinitcpio.conf.d/jupiter.conf
```

Add `quiet loglevel=3` to the kernel command line: the `options` line of `/boot/loader/entries/arch.conf`, or `/etc/kernel/cmdline` where the kernel is a UKI. Then:

```bash
sudo mkinitcpio -P
sudo scripts/install-system.sh   # from the dotfiles: the login screen's drop-ins
```

The TPM units, only where nothing is encrypted:

```bash
sudo systemctl mask systemd-tpm2-setup-early.service systemd-tpm2-setup.service systemd-pcrphase-initrd.service systemd-pcrphase-sysinit.service systemd-pcrphase.service systemd-pcrmachine.service systemd-pcrproduct.service systemd-pcrlogin@.service systemd-pcrnvdone.service systemd-pcrosseparator.service
```

Reboot, and delete the known-good image after two clean boots.

## Undoing it

Each part on its own:

```bash
sudo sed -i 's/^timeout 0$/timeout 3/' /boot/loader/loader.conf
sudo rm /etc/mkinitcpio.conf.d/jupiter.conf && sudo mkinitcpio -P
sudo systemctl unmask systemd-tpm2-setup-early.service systemd-tpm2-setup.service systemd-pcrphase-initrd.service systemd-pcrphase-sysinit.service systemd-pcrphase.service systemd-pcrmachine.service systemd-pcrproduct.service systemd-pcrlogin@.service systemd-pcrnvdone.service systemd-pcrosseparator.service
sudo sh -c 'rm /etc/systemd/user/*.d/10-not-greeter.conf && rmdir /etc/systemd/user/*.d'
```

Take `quiet loglevel=3` off the command line again and rebuild with `mkinitcpio -P`. If the login screen takes longer to appear than before, it is the drop-ins: remove them first.

## What is left

- **Firmware** is half of what remains, and only the firmware's own settings change it: the boot order, network boot, a logo delay, an update.
- **The graphics driver.** Loading `amdgpu` takes the kernel 2.2 s before the driver runs at all, and other modules wait for it. It is the same wherever it happens, so nothing short of a kernel with the driver built in removes it. Preloading `vfat`, or making greetd wait for the GPU, improves what `systemd-analyze` reports and not when the login screen appears.
- **After logging in**, about 3 s pass before the desktop is up: uwsm preparing the session (1.2 s), Hyprland starting (1.3 s), then the shell.

## Tried and not kept

- `fbcon=vc:2-6`, to keep the text console off the login screen's VT. With `quiet`, the console takes over the display at the moment greetd starts the greeter, which costs about 0.8 s. The parameter avoided that, but the login screen came up only 0.3 s sooner, and the screen stayed black for longer after logging in.
- `spec_rstack_overflow=off` would load the graphics driver a little faster, and turns off a CPU vulnerability's mitigation.

## Measuring

```bash
systemd-analyze                  # the four phases
systemd-analyze blame | head -20
systemd-analyze critical-chain
journalctl -b -o short-monotonic | grep -E 'Started Greeter daemon|Reached target Hyprland session'
```

The last one times the login screen: from greetd starting to its session being up. Kernel lines from before journald started carry the time journald read them; the kernel's own time is the `_SOURCE_MONOTONIC_TIMESTAMP` field of `journalctl -k -o json`.
