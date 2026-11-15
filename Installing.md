# Installing

[Jupiter-installer](https://github.com/skullduggerry/Jupiter-installer) turns an empty disk into Arch Linux with the Jupiter desktop. It works in four phases: the first two run from the Arch live USB stick, the last two after the first reboot, as your own user. This page says what to prepare, how to start it and what each phase is for. Each phase then has a page of its own that lists every step in the order it happens.

## The phases at a glance

| Phase | What it does | Who runs it, and where | Every step |
|---|---|---|---|
| 1 | Erases the disk you pick and installs a bootable Arch Linux on it, encrypted unless you say no | root, on the Arch live ISO | [Phase 1: the base system](Phase-1-Base-system) |
| 2 | Installs the desktop's packages and turns on the services they need | root, on the live ISO, straight after phase 1 | [Phase 2: the desktop](Phase-2-Desktop) |
| 3 | Installs your own choice of packages, including ones from the AUR | you, on the installed system after rebooting | [Phase 3: your packages](Phase-3-Packages) |
| 4 | Fetches the dotfiles and sets up everything around them: login screen, fingerprint, and unlocking the disk with the TPM | you, on the installed system | [Phase 4: the dotfiles](Phase-4-Dotfiles) |

If something stops or warns along the way, [Installer troubleshooting](Installer-troubleshooting) explains every message the installer can print.

## Before you start

1. **Decide about encryption.** By default the system disk is encrypted and, once everything is set up, opens by itself at boot on this computer only. For that to work, the computer needs a TPM 2.0 chip and Secure Boot. [Disk encryption](Disk-encryption) explains how it works. Without them the installer still encrypts, and you type a passphrase at every boot.
2. **Put the firmware into Setup Mode** if you want the disk to open by itself. Open the firmware's setup (the "BIOS"), find the Secure Boot page and erase or clear its keys, leaving Secure Boot itself enabled. The installer then enrols its own keys. If you skip this, the install still works, and phase 4 tells you later what is left to do.
3. **Boot the [Arch ISO](https://archlinux.org/download/) in UEFI mode** and connect to the internet. For Wi-Fi, use `iwctl`. The installed system joins the same Wi-Fi again by itself after the reboot.

There is no need to set your keyboard layout beforehand: phase 1 asks for it before anything else and switches to it, so your passwords are typed in the layout you will use at boot.

> [!WARNING]
> Phase 1 erases the whole disk you choose. It asks every question first and changes nothing until you confirm, but after that there is no way back. Back up anything you want to keep.

## Running it

**On the live ISO**, as root. This runs phases 1 and 2:

```bash
curl -fsSL https://raw.githubusercontent.com/skullduggerry/Jupiter-installer/main/bootstrap.sh | bash
```

Phase 1 asks for your keyboard layout first, then which disk to install on. When phases 1 and 2 are done, it tells you to reboot. Take the USB stick out and reboot:

```bash
reboot
```

**On the installed system**, an encrypted disk first asks for its passphrase. Then log in as the user you created. At this point there is no desktop yet, only a text login. Phases 3 and 4 download a lot, so they need the network: the Wi-Fi from the live ISO is normally joined again by itself; if it is not, connect with `nmtui` (choose "Activate a connection"). The installer left a copy of itself in your home folder. This runs phases 3 and 4:

```bash
~/Jupiter-installer/bootstrap.sh
```

Reboot once more. The login screen appears, and after you log in, the desktop.

**A single phase**, or several in the order you name them:

```bash
~/Jupiter-installer/bootstrap.sh 4
```

**On an Arch system you installed yourself**, skip phase 1. Clone the installer and run the other three as your own user:

```bash
git clone https://github.com/skullduggerry/Jupiter-installer.git ~/Jupiter-installer
```

```bash
~/Jupiter-installer/bootstrap.sh 2 3 4
```

## What happens when you start it

These steps run every time, before any phase.

`bootstrap.sh` fetches the installer and starts it:

1. **It decides where the installer lives.** If you ran `bootstrap.sh` from a copy of the installer, that copy is used. If you piped it from `curl`, there is no copy yet, and it will go into your home folder (`/root/Jupiter-installer` on the live ISO).
2. **It installs git if git is missing**, which is the case on the live ISO, with `pacman -Sy --noconfirm git`.
3. **It fetches the installer, or updates it.** An existing copy is updated with `git pull --ff-only`. If that fails, for example because you are offline, it says so and uses the copy as it is. If there is no copy, it runs `git clone`.
4. **It starts the installer** with `python3 -m jupiter`, passing on the phase numbers you gave.

The installer itself then:

5. **Works out which phases to run.** The ones you named, in that order. If you named none: 1 and 2 on the live ISO, 3 and 4 anywhere else.
6. **Refuses to run phase 3 or 4 as root.** They set up your own home folder, so they must run as you.
7. **Checks the network before phase 3 or 4.** It waits up to 30 seconds for NetworkManager to report a connection. If there is none, it stops before doing anything and tells you to connect with `nmtui`.
   - Runs: `nm-online --quiet --timeout=30`.
8. **Runs each phase in turn**, printing `==> Phase 1` and so on before each.
9. **Stops at the first command that fails**, printing `Failed:` and the command. Later phases do not run, and nothing that was already done is undone. See [Installer troubleshooting](Installer-troubleshooting).
10. **Lists the packages it had to skip**, if any, at the very end.
11. **On the live ISO, tells you to reboot** and run `~/Jupiter-installer/bootstrap.sh`, and reminds you that phases 3 and 4 need the network. It does not reboot by itself.

> [!NOTE]
> `bootstrap.sh check`, `bootstrap.sh lint` and `bootstrap.sh test` do none of this. They run the project's checks instead, which [Development](Development) describes.

## Running a phase again

Phases 2, 3 and 4 can be run again at any time.

- **Phase 1** starts over and erases the disk again.
- **Phases 2 and 3** update the system and install whatever is missing from the package lists.
- **Phase 4** updates the dotfiles, adds links that are missing, and installs the login screen again with your current wallpaper and theme. On an encrypted system it also sets up the TPM unlock again if a firmware update broke it.

## Making it your own

The package lists and the dotfiles are meant to be changed. [Customising](Customising) says how to fork the installer and point it at your own dotfiles.

---

Next: [Phase 1: the base system](Phase-1-Base-system)
