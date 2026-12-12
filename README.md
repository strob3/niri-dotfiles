# niri-dotfiles

Personal dotfiles for my niri + noctalia setup.

## Setup
```bash
git clone https://github.com/strob3/niri-dotfiles.git ~/.dotfiles
cd ~/.dotfiles

# run setup script
./setup.sh

# or pass flags directly
./setup.sh --dots   # dotfiles symlinks only 
./setup.sh --pkgs   # packages (dnf + flatpak) + dotfiles symlinks
```

### What `setup.sh` will do:

1. - Installs RPM packages listed in `packages.txt` via `sudo dnf install`. 
   - Adds the Flathub remote if missing, then installs Flatpaks listed in `flatpaks.txt` via `flatpak install`.

2. Checks destination paths for existing non-symlink files or directories and moves them to `~/.dotfiles.bak/<timestamp>/` before linking.

3. - Auto-discovers and symlinks all subdirectories in `.config/` to `~/.config/`.
   - Symlinks executable scripts from `.local/bin/` to `~/.local/bin/`.
   - Symlinks custom paths outside `.config` (e.g. `.local/share/noctalia`).
   - Symlinks `~/.zshenv` to point `ZDOTDIR` to `~/.config/zsh`, cleaning up any legacy `~/.zshrc` or `~/.p10k.zsh` symlinks in `$HOME`.

## Usage + Maintaining

### Editing configs
Configs in `~/.config/` are symlinks to `~/.dotfiles/.config/`.
```bash
nvim ~/.config/niri/config.kdl
# changes are tracked in ~/.dotfiles
```

### Tracking new configs

#### Under `~/.config/` or `~/.local/bin` (auto-detected)
```bash
# move config directory into dotfiles repo
mv ~/.config/foo ~/.dotfiles/.config/

# apply symlinks (auto-detects all folders in .config/)
./install-dotfiles.sh
```

#### Outside auto-detected directories (custom paths like `~/.gitconfig`)
```bash
# move file or directory into repo
mv ~/.gitconfig ~/.dotfiles/.gitconfig

# add entry to CUSTOM_LINKS in install-dotfiles.sh:
#   CUSTOM_LINKS=(
#       ".local/share/noctalia:$HOME/.local/share/noctalia"
#       ".gitconfig:$HOME/.gitconfig"
#   )

# apply symlinks
./install-dotfiles.sh
```

### Adding packages or flatpaks
- Append package name to `packages.txt` or flathub id to `flatpaks.txt`.
- Re-run `./install-packages.sh`.

<!--
## Components
| name | description |
| ----- | ----- |
| niri | window manager |
| noctalia | desktop shell |
| ghostty | terminal |
| zsh | shell |
| rofi | launcher |
| nvim | editor |
| yazi | tui file manager |
| nautilus | gui file manager |
| p10k | prompt |
-->

## Keybinds

<kbd>Mod</kbd> + <kbd>/</kbd> to display hotkey overlay script. (needs rofi)


