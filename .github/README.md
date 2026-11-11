dotfiles
--------

# Requirements:

- yadm
- fish
- bat
- lazygit
- yazi
- fzf
- zoxide
- fd
- ripgrep

# Extras:

- helix
- rust
- zellij
- scooter
- yazi
- wezterm

## Arch

```bash
pacman -S base-devel git curl yadm fish bat lazygit fzf zoxide fd ripgrep # Minimal
pacman -S rustup zellij yazi # Extra
pacman -S ttf-jetbrains-mono # Desktop
paru -S helix-editor-git scooter # Extra, requires aur helper
paru -S wezterm-git # Extra desktop, requires aur helper
```

# macOS-related dependencies and configs

- brew

# Linux-related dependencies and configs

- ttf-firacode-nerd
- ttf-jetbrains-mono

# Installation

```bash
yadm clone <url-here>
yadm bootstrap
```

Bootstrap will:

- Set login shell to fish
- Set fish theme
- Install fisher and plugins

On macOS:

- Install everything from `.Brewfile`
