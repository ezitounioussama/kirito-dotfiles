# Kirito Dotfiles

My customized [Omarchy](https://omarchy.org/) Linux configuration.

## What's Included

| Directory | Description |
|-----------|-------------|
| `hypr/` | Hyprland WM config, keybindings, monitors, lock screen |
| `waybar/` | Status bar layout and styling |
| `walker/` | App launcher config |
| `alacritty/` | Alacritty terminal config |
| `foot/` | Foot terminal config |
| `kitty/` | Kitty terminal config |
| `ghostty/` | Ghostty terminal config |
| `fastfetch/` | System info display with custom KIRITO branding |
| `omarchy/branding/` | Custom KIRITO ASCII art for screensaver and about |
| `omarchy/themes/` | Custom themes (snow_black, bad-hand, catppu_mocha) |
| `btop/` | System monitor config |
| `git/` | Git config |
| `starship.toml` | Shell prompt config |

## Setup

1. Clone this repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/kirito-dotfiles.git ~/.config/kirito-dotfiles
   ```

2. Symlink configs to `~/.config/`:
   ```bash
   cd ~/.config/kirito-dotfiles
   
   # Hyprland
   ln -sf ~/kirito-dotfiles/hypr/* ~/.config/hypr/
   
   # Waybar
   ln -sf ~/kirito-dotfiles/waybar/* ~/.config/waybar/
   
   # Terminals (pick your preferred one)
   ln -sf ~/kirito-dotfiles/alacritty/* ~/.config/alacritty/
   # or
   ln -sf ~/kirito-dotfiles/foot/* ~/.config/foot/
   # etc.
   
   # Fastfetch
   ln -sf ~/kirito-dotfiles/fastfetch/* ~/.config/fastfetch/
   
   # Branding
   ln -sf ~/kirito-dotfiles/omarchy/branding/* ~/.config/omarchy/branding/
   
   # Themes
   cp -r ~/kirito-dotfiles/omarchy/themes/* ~/.config/omarchy/themes/
   
   # Others
   ln -sf ~/kirito-dotfiles/btop/* ~/.config/btop/
   ln -sf ~/kirito-dotfiles/starship.toml ~/.config/
   ln -sf ~/kirito-dotfiles/git/config ~/.config/git/
   ln -sf ~/kirito-dotfiles/walker/* ~/.config/walker/
   ```

3. Restart services:
   ```bash
   omarchy restart waybar
   omarchy restart terminal
   hyprctl reload
   ```

## Active Theme

**snow_black** - Set with `omarchy theme set snow_black`

## Custom Branding

Fastfetch and screensaver show **KIRITO** ASCII art instead of default OMRCHY branding.

## Screenshots

<!-- Add screenshots here -->
