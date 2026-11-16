# Login screen

The login screen is a second Quickshell config, in `etc/greetd/`, run by greetd. It is in the desktop's theme, shows the desktop's wallpaper, and offers the people with a login shell and the installed sessions.

It is copied rather than linked, because greetd runs it as the `greeter` user, who cannot read your home. The installer's phase 4 sets it up. By hand:

```bash
sudo pacman -S greetd
sudo scripts/install-system.sh   # root's copy of the installer, which Settings' Apply runs
sudo scripts/install-greeter.sh  # the login screen itself
sudo systemctl disable sddm      # or whichever display manager is enabled
sudo systemctl enable greetd
```

It takes over at the next boot.

Its session runs Hyprland, the greeter and D-Bus, and nothing else: `install-system.sh` gives the portals, PipeWire and the polkit agent a drop-in that skips them for the `greeter` user ([Boot time](Boot-time)).

## Logging in with your fingerprint

Where the computer has a fingerprint reader, the password field says "Password or fingerprint". The reader waits for a touch as the screen opens; after that, press Enter on the empty field, then touch the reader. Typing your password works as always. Phase 4 offers to enrol a fingerprint.

Each scan gives you three tries. Fingerprints that do not match are counted: after five within a quarter of an hour the reader is switched off for ten minutes, even across a reboot, and the screen says "Fingerprint not recognised: type the password". Your password is not affected, and logging in with it switches the reader back on. A scan that simply times out is not counted.

On an [encrypted disk](Disk-encryption), the login keyring is stored without a password of its own, so it opens after a fingerprint login too. On an unencrypted disk, a fingerprint logs you in but leaves the keyring locked until you type your password.

## Updating it

Settings → Lock Screen → Apply reinstalls it with your current wallpaper, theme and choices. Apply runs *root's* copy of the installer (in `/usr/local/lib/jupiter/greeter`) through pkexec, which reads your clone as you. Only what runs as root comes from that copy: greetd's config, the PAM stacks and their fingerprint helper. So after changing those in the repo, run `sudo scripts/install-system.sh` again (or `sudo scripts/install-greeter.sh` to install straight from the repo). Everything else is read from your clone at each Apply.

## Switching back

If it does not come up, Ctrl+Alt+F2 gives you a text login:

```bash
sudo systemctl disable greetd && sudo systemctl enable sddm
```
