# Development

Every repo is checked the same way, by [Jupiter-testing](https://codeberg.org/skullduggery/Jupiter-testing): the formatters, the linters, then the test suites. None of the three repos has checks of its own any more.

## Checking

Every repo has a `check.sh` at its root, with the same arguments:

```bash
./check.sh                       # the repo you are in, or all three outside them
./check.sh check all             # dotfiles, installer and testing
./check.sh --fix                 # format, and apply the safe fixes, first
./check.sh lint dotfiles         # formatting and linters only, one repo
./check.sh test --security       # the suites only (-k PATTERN: tests by name)
./check.sh --help
```

It uses the clones as they are. The dotfiles' and the installer's hand their arguments to Jupiter-testing's, which they clone next to them if it is missing; the installer's `bootstrap.sh check|lint|test` runs the same, without updating the installer first. A single test, in Jupiter-testing:

```bash
python3 -m unittest dotfiles.test_shelf                 # one module
python3 -m harness.qml dotfiles/qml/ColorsTest.qml      # one QML test file
```

The repos are found next to each other, or at `JUPITER_DOTFILES`, `JUPITER_INSTALLER` and `JUPITER_TESTING`. The tools are in the installer's `packages/pacman.txt`, which phase 3 installs; a missing one is named with its package.

## Hooks

```bash
../Jupiter-testing/scripts/install-hooks.sh
```

Once per clone of Jupiter-testing: it points all three clones' git hooks at its `.githooks/`. Before a commit they format the staged files, stage them again and check that repo; before a push they check the whole repo, without fixing anything.

## What is checked

| Repo | Linting | Tests |
|---|---|---|
| dotfiles | qmlformat, qmllint (no warnings, against Quickshell's corrected types), ruff and mypy, shfmt and shellcheck, stylua, luac and lua-language-server (Hyprland's API), Hyprland's own config check; qmldir entries, popup names, icon glyphs, JSON and TOML | Every helper script against stand-in commands; the QML logic inside Quickshell; the lock and login screens, the Nextcloud account and text from outside (security) |
| installer | ruff and mypy (strict), shfmt and shellcheck | Every phase against stand-in commands and a temporary `/mnt` or home; the drivers, the package lists; who is made a user with which rights (security) |
| testing | qmlformat, qmllint, ruff and mypy (strict), shfmt and shellcheck | The QML runner, the parallel runner, `lint.sh` and `check.sh`, each made to fail |

Each repo is linted with its own settings (`pyproject.toml`, `.editorconfig`, `.luarc.json`), which editors read too. The tests also hold each tested repo to a floor of Python lines run (90% for the dotfiles, 95% for the installer), and fail on a helper script no test runs.

## Speed

Each test runs in a process of its own, as many at once as there are CPUs, the slowest first (the times are kept in `~/.cache/jupiter-testing/`). Linting and testing all three repos takes under 20 seconds on 16 cores.

## The installer in a virtual machine

`check.sh` runs the installer's phases against stand-ins. Jupiter-testing can also install Jupiter for real in a virtual machine with Secure Boot firmware and a TPM, and check what a person would see: the encrypted boot, the TPM unlock and what defeats it, data disks, a foreign disk left alone, and the [conversion of an existing install](Disk-encryption#an-existing-install). It is not part of `check.sh`, since an install takes minutes:

```bash
scripts/vm.sh               # every scenario in vm/test_install.py
scripts/vm.sh -k Before     # the scenarios matching a pattern
```

It needs `qemu-system-x86`, `swtpm` and `edk2-ovmf` (in the installer's `packages/pacman.txt`), `/dev/kvm`, and the Arch ISO at `~/.cache/jupiter-testing/archlinux-x86_64.iso` or `JUPITER_ISO`; without them the scenarios are skipped, naming what is missing. Each install is kept in `~/.cache/jupiter-testing/vm` until the installer changes.

## Writing a test

Everything runs against stand-ins in temporary folders: a command by a script on a PATH of the test's own, the network by a loopback server, PAM by a sandbox, greetd by a socket. Nothing on the machine changes, and nothing reaches the network but loopback.

| Adding | Test |
|---|---|
| A helper script (`*.py`, `*.sh`) in the dotfiles | `dotfiles/test_<name>.py` |
| QML logic: a formula, a parser, a state change | `dotfiles/qml/<Name>Test.qml`, a `TestCase` whose `test_*` functions use the singleton |
| Anything that logs in, locks, holds a secret or shows text from outside | `dotfiles/security/` |
| A change to an installer phase | `installer/` (users and rights: `installer/security/`) |

A security test proves itself: break the code it guards in a copy (`JUPITER_DOTFILES=<copy>`) and watch it fail. How the harness works, the security model and its pitfalls are in Jupiter-testing's `.github/PROJECT_STRUCTURE.md`.
