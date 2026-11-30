# Bootstrap

Public bootstrap for an Arch Linux + Hyprland + Dux Shell setup: sets up Git SSH
authentication, clones the private dotfiles and runs their installer.

## Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/dimitrius-ion/dotfiles/main/setup.sh | bash
```

On a bare Arch install (base, git, openssh, a user with sudo). Prompts read from
the terminal, so piping into `bash` works.

`install-arch.sh` is the step before, run from the Arch ISO: it installs a
minimal Arch into new `@arch*` btrfs subvolumes **beside** an existing system on
the same LUKS2 disk (it never partitions, formats or deletes). It is not a
general fresh-disk installer.

## What It Does

1. **Installs Git** (if missing) via Xcode CLI / apt / dnf / pacman
2. **Configures Git** identity (name, email)
3. **Tests SSH** — skips to step 6 if already authenticated
4. **Generates SSH key** (ed25519) and copies to clipboard
5. **Waits** for you to add key to [GitHub SSH settings](https://github.com/settings/keys)
6. **Clones this repo** with private `env/` submodule
7. **Runs installer** (`env/install.sh`)

## Structure

```
~/Personal/dotfiles/
├── setup.sh          # Bootstrap script (public)
├── install-arch.sh   # Base install from the Arch ISO, beside an existing system
├── README.md
└── env/              # Private dotfiles (submodule)
```

## Location

`~/Personal/dotfiles` is only the default. Clone anywhere, or set
`DOTFILES_DIR=/path` before running `setup.sh`; an existing checkout is found via
`~/.local/share/dotfiles`, so re-running never clones a second copy. To relocate
an install, `mv` it and re-run `./env/install.sh`.

## Manual Setup

```bash
# Clone bootstrap (public) — path is up to you
git clone https://github.com/dimitrius-ion/dotfiles.git ~/Personal/dotfiles
cd ~/Personal/dotfiles

# Initialize private submodule (requires SSH key added to GitHub)
git submodule update --init --recursive

# Run installer
./env/install.sh
```

## Updating

```bash
cd ~/Personal/dotfiles

# Update everything
git pull
git submodule update --remote

# Re-run installer if needed
./env/install.sh
```
