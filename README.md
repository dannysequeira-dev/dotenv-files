<div align="center">

# Environment Dotfiles

**A personal collection of desktop, terminal and development environment configurations.**

![Status: Legacy](https://img.shields.io/badge/status-legacy-8B949E?style=flat-square)
[![Arch Linux](https://img.shields.io/badge/Linux-Arch-1793D1?style=flat-square&logo=archlinux&logoColor=white)](https://archlinux.org/)
![macOS](https://img.shields.io/badge/platform-macOS-333333?style=flat-square&logo=apple)
![Zsh](https://img.shields.io/badge/shell-Zsh-F15A24?style=flat-square&logo=zsh&logoColor=white)
![tmux](https://img.shields.io/badge/terminal-tmux-1BB91F?style=flat-square&logo=tmux&logoColor=white)
[![Successor: Elkashyel](https://img.shields.io/badge/successor-Elkashyel-D4A94D?style=flat-square)](https://github.com/dannysequeira-dev/Elkashyel)

*Exploring the intersection of desktop design, terminal productivity and software engineering.*

[Overview](#overview) · [Components](#components) · [Repository layout](#repository-layout) · [Historical usage](#historical-usage) · [Successor](#the-next-chapter-elkashyel)

</div>

> [!IMPORTANT]
> **Maintenance status: legacy.** This collection is being retired and preserved as a record of earlier workstation configurations. Its role has been superseded by [Elkashyel](https://github.com/dannysequeira-dev/Elkashyel), a modular engineering environment built on Omarchy.

## Overview

This repository documents the evolution of my personal computing environment across Linux desktop experiments and macOS terminal workflows. It gathers configurations for tiling window managers, status bars, application launchers, terminal emulators, shell prompts, multiplexing and code editing.

It is a historical collection of individually maintained configurations, not a Linux distribution, a single compatible desktop stack, or an automated provisioning system. Different parts reflect different machines, operating systems and stages of experimentation.

The repository name refers to environment configuration dotfiles; it is not a library for parsing application `.env` files.

## Components

### Desktop and window management

| Component | Purpose | Configuration |
| --- | --- | --- |
| AwesomeWM | Lua-based X11 window management, bars, widgets, dashboards and notifications | [.config/awesome](.config/awesome/) |
| bspwm | Tiling window management and resize scripts | [.config/bspwm](.config/bspwm/) |
| Qtile | Python-based window manager with modular settings and multiple themes | [.config/qtile](.config/qtile/) |
| Polybar | Status and workspace bars | [.config/polybar](.config/polybar/) |
| Rofi | Application launcher and menu styling | [.config/rofi](.config/rofi/) |
| sxhkd | Keyboard shortcut configuration | [.config/sxhkd](.config/sxhkd/) |
| Picom | Compositing configuration bundled with the AwesomeWM theme | [picom.conf](.config/awesome/theme/picom.conf) |

These window-manager configurations are alternatives from different experiments; they are not intended to run together.

### Terminal and shell

| Component | Purpose | Configuration |
| --- | --- | --- |
| Zsh | Interactive shell configuration | [.zshrc](.zshrc) |
| Powerlevel10k | Prompt appearance | [.p10k.zsh](.p10k.zsh) |
| tmux | Terminal multiplexing and plugin configuration | [.tmux.conf](.tmux.conf) |
| Alacritty | Terminal emulator settings, fonts and color schemes | [.config/alacritty](.config/alacritty/) |
| bat | Syntax-highlighted terminal output theme | [.config/bat](.config/bat/) |
| iTerm2 / Dracula | Historical macOS terminal theme resources | [.config/extras/dracula-iterm](.config/extras/dracula-iterm/) |
| FZF utilities | Git selection and shell helper scripts | [.config/extras/fzf-git.sh](.config/extras/fzf-git.sh/) |

### Editor

The repository includes an earlier Lua-based Neovim configuration under [`.config/nvim`](.config/nvim/), with Packer, Catppuccin, Telescope, Tree-sitter, Git integration and language tooling.

The later standalone editor configuration is preserved in [nvim-dotfiles](https://github.com/dannysequeira-dev/nvim-dotfiles). Neither historical setup should be confused with the current Neovim/LazyVim overlays in Elkashyel.

## Visual design

The collection explores dark and light color schemes, keyboard-driven desktops, modular status information and terminal typography. Theme resources include Dracula, Nord, Monokai, Material, Tokyo Night, Rose Pine and custom Qtile themes.

The AwesomeWM configuration also contains custom desktop UI modules for a dashboard, status bar, lock-screen presentation, media controls and notifications. These modules are historical code, not a validated modern security or desktop-session implementation.

## Repository layout

```text
dotenv-files/
├── .config/
│   ├── alacritty/
│   ├── awesome/
│   ├── bat/
│   ├── bspwm/
│   ├── extras/
│   ├── iterm2/
│   ├── nvim/
│   ├── polybar/
│   ├── qtile/
│   ├── rofi/
│   └── sxhkd/
├── .p10k.zsh
├── .tmux.conf
├── .tmux/
├── .zshrc
└── README.md
```

The desktop configurations live in their own directories. Shell and multiplexer dotfiles are located at the repository root, while extra theme and integration resources live under `.config/extras/`.

## Historical usage

> [!WARNING]
> This repository is not a supported installer. It includes machine-specific paths, older configuration formats, scripts, third-party assets and historical application state. Do not copy or symlink the entire repository into your home directory. Current compatibility has not been verified.

Clone into a separate directory for inspection only:

```bash
git clone https://github.com/dannysequeira-dev/dotenv-files.git
cd dotenv-files
```

If studying an individual configuration, review its source and dependencies, use a disposable environment where possible, and back up any existing settings before making changes. Choose only the components relevant to your operating system and desktop session. Do not run historical autostart scripts or load bundled binaries without reviewing them.

The [original Qtile notes](.config/qtile/README.md) provide context for an older Arch Linux setup. Their package recommendations, file names and hardware-specific instructions may no longer match the current repository or upstream software.

Generated application state and logs are not portable configuration and are not intended for restoration.

## The next chapter: Elkashyel

This collection started with individual configuration files and desktop experiments. The next step was to move from manually assembled configurations toward a managed, reproducible workstation.

| Historical collection | Elkashyel |
| --- | --- |
| Individual dotfiles | Manifest-driven configuration management |
| Several desktop experiments | An Omarchy-based desktop environment |
| Manually assembled editor and terminal tooling | Modular desktop, terminal and developer profiles |
| No unified provisioning and recovery contract | Explicit staging, activation, ownership checks, backups and rollback |
| Historical configurations | Active development, subject to the new project's documented maturity |

[**Explore Elkashyel**](https://github.com/dannysequeira-dev/Elkashyel) for the current direction. Refer to its own README before installing or activating anything; this transition does not imply feature-for-feature compatibility with every old desktop or platform.

## Maintenance and third-party software

This repository is retained for historical reference. No future feature updates, compatibility fixes or support are planned for these standalone configurations.

It includes or references third-party themes, modules, fonts and plugins. Their respective authors retain their rights, and applicable upstream licenses and notices govern their use. No repository-wide license is declared here. Review the source and licensing of each component before redistribution; bundled files should not be assumed to be freely redistributable.

---

<div align="center">

**Created by [Danny Sequeira](https://github.com/dannysequeira-dev)**

*From individual dotfiles to a reproducible engineering workstation.*

[Neovim Dotfiles](https://github.com/dannysequeira-dev/nvim-dotfiles) · [Elkashyel](https://github.com/dannysequeira-dev/Elkashyel)

</div>
