# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository shape

A two-repo dotfiles system for Arch Linux:

- **This repo (public)** is the bootstrap only: `setup.sh` (installs git, sets up GitHub SSH, clones this repo and the private submodule, runs the installer), `install-arch.sh` (the base install from the Arch ISO), and the `env/` submodule pointer.
- **`env/`** (private submodule) holds the actual dotfiles. Its own `env/CLAUDE.md` has the full guidance; read it before working there.

Changes in `env/` are committed there first, then the pointer is bumped here with `chore(env): Bump submodule for <generic topic>`.

## This repo is public

Everything here, commit messages included, is world-readable. Keep out of files and messages:

- anything about work: employer, work email, work tooling or paths;
- network details: VPNs, IPs, hostnames, Wi-Fi names;
- the private repo's internals (what it configures and how).

Bump messages stay generic ("network", "desktop", "tooling"). `.githooks/pre-push` blocks a push whose new commits match the private deny-list in `env/.public-denylist`; enable it with `git config core.hooksPath .githooks` (the installer does this).

Never hardcode the checkout path (`~/Personal/dotfiles`): scripts derive it from their own location, and installed files go through the link `~/.local/share/dotfiles`.
