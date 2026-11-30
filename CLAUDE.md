# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository shape

This is a **two-repo dotfiles system** for plain Arch Linux with Hyprland and Dux Shell (DMS):

- **`~/Personal/dotfiles`** (this repo, **public**) — the bootstrap only: `setup.sh` (installs git, sets up GitHub SSH, clones this repo + the private submodule, runs the installer), `install-arch.sh` (the base install from the Arch ISO), and the `env/` submodule pointer. Keep anything work-related, network names and work addresses out of it, commit messages included.
- **`env/`** (private submodule, `git@github.com:dimitrius-ion/env.git`) — the actual dotfiles: package lists, configs, installer modules and system files. **This is where nearly all work happens.**

Because `env/` is a submodule, changes there are committed in `env/` first, then the pointer is bumped in `~/Personal/dotfiles` (the commit log here is almost entirely `chore(env): Bump submodule ...`).

`env/` itself nests further submodules (see `env/.gitmodules`): `external/pi` and a ZMK keyboard firmware repo.

The machine moved off Omarchy in November 2026; `env/docs/omarchy-exit-plan.md` tracks what's left (deleting Omarchy's subvolumes, limine + Secure Boot, swap and hibernation, `bin/dot`). Until Omarchy's subvolumes are gone, **hibernation stays off** — both systems share one btrfs filesystem.

## Common commands

```bash
# Full install (from ~/Personal/dotfiles)
./env/install.sh

# Installer flags (run from env/)
./install.sh -l                 # list discovered modules with priority/order/deps
./install.sh -m <name>          # run a single module (e.g. -m packages, -m desktop)
./install.sh -a                 # run all modules including default-disabled ones
./install.sh -y                 # auto-confirm prompts (never pushes the ZMK keymap)
./install.sh -p                 # sweep broken dotfiles symlinks only, then exit

./uninstall.sh                  # remove managed symlinks, units, system files

# Update everything
git pull && git submodule update --remote
```

There is no build/test/lint tooling — this is shell + config files. The closest thing to a test is `./install.sh -l` to verify module discovery and ordering, `bash -n` on a changed module, and `hyprctl configerrors` after a Hyprland change.

## Repo location is not fixed

The checkout can live anywhere (currently `~/Personal/dotfiles`). Everything derives from `install.sh`'s own location, and the installer publishes that location as the symlink `~/.local/share/dotfiles` → repo root.

**Never hardcode the repo path.** Use `$DOTFILES_DIR` in shell; where an absolute path must be written into a file the installer does not template — systemd `ExecStart`, Hyprland binds, data paths in fish functions — go through the canonical link (`%h/.local/share/dotfiles/env/...` in units, `~/.local/share/dotfiles/env/...` elsewhere). Grep for `Personal/dotfiles` before committing; there should be no hits outside docs.

Moving the checkout is therefore `mv` + `./env/install.sh`. The installer repoints the link, relinks managed files, re-runs opt-in modules recorded in `~/.local/state/dotfiles/installed-modules`, and sweeps symlinks whose target has vanished from the repo. Links that merely name an old location are reported and relinked, never deleted.

## Packages: the system is a list

`env/packages/base.txt` (official repos), `aur.txt` (paru, bootstrapped from `paru-bin`) and `work.txt` (work toolchain, behind a prompt) list **every** package on the machine. The `packages` module installs whatever is missing; it never removes anything.

- **Add a package to a list, not to a module.** Modules check that what they need is installed and warn otherwise. The only exceptions install before the lists can run or from their own repo: `snapper` (so snap-pac wraps the package transactions), `packages` itself (paru), and `sublime` (Sublime HQ's pacman repo).
- `pacman -Qqe` minus the lists is drift: either list it or remove it.

## Installer architecture (`env/install.sh`)

The installer is a **module runner**, not a monolithic script:

1. **Discovery** — scans `env/modules/*/`, each providing `module.sh` (logic) and `module.conf` (metadata: `name`, `priority`, `enabled_by_default`, `depends`, `remember`).
2. **Ordering** — modules run in `priority` order (ascending), but `depends=` forces a topological sort via `visit_module`. Cyclic or unknown dependencies abort the install.
3. **Execution** — each `module.sh` is **sourced** (not executed) into the installer's shell, so it inherits helpers and shared arrays. Default-disabled modules (`pi`, `graphiti`) run only with `-a` or an explicit `-m`.
4. **Memory** — a default-disabled module that has actually run is recorded in `~/.local/state/dotfiles/installed-modules`, so later full installs restore it. `remember=false` in `module.conf` opts out. Edit that state file to make the installer forget a module.

Order today: `fish`(10) → `snapper`(15) → `packages`(16) → `kernel`(17) → `claude`(20) → `proton`(30) → `symlinks`(40) → `system`(50) → `desktop`(55) → `network`/`plymouth`(60) → ... → `vpn`(100) → `keyboard`(110) → `zen`(120) → `sublime`(130). Run `./install.sh -l` for the live list rather than trusting this one.

### Shared helpers (`env/lib/common.sh`)

All modules rely on these — use them instead of raw `ln`/`cp`:

- `backup_and_link <src> <dest>` — the core symlink primitive. Backs up any existing real file to `~/.dotfiles_backup/<timestamp>/` (preserving relative path), replaces stale symlinks, records into the `LINKED`/`SKIPPED`/`FAILED` summary arrays.
- `sudo_install` / `sudo_install_exec <src> <dest> <desc>` — install a system file with sudo; prompts on first install, silently updates thereafter.
- `remove_stale_file <path> <reason>` — sudo-remove a file a retired feature left behind; call it from `if`/`||` so a declined prompt doesn't trip `set -e`.
- `confirm <prompt>` — respects `-y`/`AUTO_YES`; `info`/`success`/`warn`/`error` — colored logging.

Every `module.sh` starts with a `# Sourced by install.sh — do not execute directly` comment. Do not add `#!/bin/bash` or run them standalone.

## Desktop: Hyprland + Dux Shell (DMS)

`modules/desktop` owns the session: tty1 autologin (`getty@tty1` drop-in) → fish's `conf.d/hyprland-autostart.fish` runs `uwsm start` → Hyprland, with `dms.service` (Dux Shell, formerly DankMaterialShell) started by the graphical session.

- **`~/.config/hypr/hyprland.lua`** is a symlink to `env/config/hypr/hyprland.lua`. It sets monitors, the lid/clamshell handling and look, then `require`s Dux Shell's modules from `~/.config/hypr/dms/`.
- **`~/.config/hypr/dms/` belongs to Dux Shell** (`colors`, `outputs`, `layout`, `cursor`, `binds`, `windowrules`, `input` — DMS rewrites them from its Settings), **except `binds-user.lua`**, which is ours (symlink). It loads after the stock `binds.lua`, so a `rebind(...)` there replaces a stock key and `hl.unbind` frees one. Saving in DMS's keybind editor rewrites `binds-user.lua` keeping only `hl.bind`/`hl.unbind` lines — prefer editing the repo file.
- To find what a key does, read `dms/binds.lua` (stock) then `config/hypr/dms/binds-user.lua`, or `hyprctl binds -j`. `env/docs/keybindings.md` is the human list.
- **Theming** is matugen through DMS: every wallpaper or theme change regenerates colors for the shell, Hyprland, GTK (`dank-colors.css`), Qt (`qt5ct`/`qt6ct`), ghostty (`themes/dankcolors`), nvim and, via `config/matugen` user templates, Sublime Text. `config/dms/settings.seed.json` seeds DMS settings only for keys that aren't set yet, so changes made in DMS Settings are never overwritten.
- Scripts called from binds live in `config/hypr/scripts/` and `bin/`, referenced through the canonical link.

Middle-click (`mouse:274`) closes the window under the cursor, bound **without a modifier**, so it grabs middle click globally — middle-click paste in terminals and middle-click-open-link in browsers do not reach the application. That cost is accepted deliberately.

### Terminals

- `SUPER+RETURN` — plain ghostty.
- `SUPER+CTRL+RETURN` — `terminal.sh`: ghostty attached to **herdr** (persistent workspaces, agent sidebar); falls back to the tmux terminal if herdr is missing.
- `SUPER+ALT+RETURN` — `terminal-tmux.sh`: ghostty running its own tmux session (`tmux new -A -s w<hex>`), so closing the window keeps the session. `term <name>` opens or refocuses a named one; `term --list` shows them.

tmux config is ours: `config/tmux/tmux.conf` (prefix `Ctrl+Space`, `Ctrl+B` secondary, theme from the ANSI palette) plus `overrides.conf` (vim-style keys alongside the arrows; resize is not on `prefix H/J/K/L`, and the session picker moved from `prefix s` to `prefix C-s`). `terminal-tmux-reap.sh` (daily `tmux-reap.timer`) clears detached `w<8 hex>` sessions idle over 24h; hand-named sessions are never touched.

## Power and idle

- **DMS** owns idle, lock, displays-off and battery warnings (15% / 5%).
- **The repo** (`modules/system`, `system/`) owns: `99-power-profile.rules` (performance on AC, power-saver on battery, Wi-Fi power save via `iw`), `99-low-battery.rules` (**suspend** at 5% — switch back to hibernate once there is swap), `usb-wakeup.sh`, `sleep-release-mounts` (unmounts NFS before suspend so tasks can freeze), and `ectool-chargecontrol.service` (75–80% charge limit, needs `fw-ectool-git`).
- Lid: `hyprland.lua` switches the internal panel off when the lid closes and back on when it opens; logind's default `HandleLidSwitchDocked=ignore` keeps a docked laptop awake. The plan's own logind/sleep drop-ins are not written yet.

## `env/` layout

- `packages/` — `base.txt`, `aur.txt`, `work.txt`.
- `config/<app>/` — app configs symlinked into `~/.config` or `~/` (hypr, dms, matugen, ghostty, tmux, herdr, fish, git, nvim, zed, sublime-text, qt5ct/qt6ct, claude, claude-personal, claude-work, cliamp).
- `modules/<name>/` — installer modules (`module.sh` + `module.conf`).
- `system/{etc,usr-lib,usr-local,user}/` — managed system files, grouped so the subpath mirrors the final destination.
- `systemd/` — user units. `bin/` — scripts for binds. `lib/common.sh` — shared helpers. `zen/`, `keyboard/`, `vpn/`, `plymouth/` — per-module data. `docs/` — `layout.md`, `modules.md`, `recovery.md`, `keybindings.md`, `install-arch.md`, `omarchy-exit-plan.md`.

## Claude Code config (account routing)

This repo manages Claude Code's own config. Accounts are routed by working directory via `env/config/fish/functions/claude.fish`:

- `~/Work` and below → default `~/.claude` (work account; `CLAUDE_CONFIG_DIR` is cleared).
- everywhere else → `CLAUDE_CONFIG_DIR=~/.claude-personal` (personal account, dimitrius.io).

A second personal account is opt-in, not directory-routed.

`CLAUDE.md`, themes and most agents/skills are **shared** (one source in `config/claude/`, symlinked into every account dir); `settings.json` and a few agents/skills differ per account (`config/claude-personal/`, `config/claude-work/`). Secrets and session state in `~/.claude*` are intentionally left unmanaged. See `env/modules/claude/module.sh`.

## The Obsidian vault (git sync)

`~/Documents/cyber` (the Obsidian vault; `OBSIDIAN_VAULT` points at it) is a git repo synced with a private GitHub repo. `env/modules/notes/` adopts or clones it and runs one **user** unit, `notes-sync.timer`, which every 5 min runs `system/user/notes-sync.sh`: commit everything, `fetch`, `rebase` onto `origin/main`, push. The phone syncs through Obsidian Sync, separately.

- **A rebase conflict aborts and notifies; it never picks a winner.** Local commits stay put and every later run reports the conflict until it is resolved by hand in the vault.
- **Exclusions are written to `.git/info/exclude` by the script**, not a `.gitignore` in the vault. `.obsidian/workspace*.json` is excluded on purpose: per-device and rewritten constantly.
- **Commit identity** comes from the vault's `includeIf "gitdir:..."` in `config/git/gitconfig`; without it the vault would commit under the global (work) address.
- **Claude Code's auto-memory lives in the vault**, every account: `Claude Memory/{Work,Personal}/<project>/`. Each `~/.claude*/projects/<slug>/memory` is a symlink to its folder; `notes-sync.sh` (`link_claude_memory`) adopts new non-empty memory folders on every run. The obsidian agents treat `Claude Memory/` as read-only. `uninstall.sh` turns the links back into real copies.
- **Proton Drive is retired** (Proton rejects rclone's client since Oct 2026). Don't reintroduce it, and don't work around the block by spoofing `--protondrive-app-version`.

## Secrets

Managed with Proton Pass CLI, not stored in the repo:

```fish
pass-cli login
load_secrets   # also writes ~/.config/pi/local-model.env (mode 600)
```
