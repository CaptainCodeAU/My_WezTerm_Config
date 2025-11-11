# 🚀 WezTerm Configuration

A beautifully crafted, feature-rich WezTerm configuration with PowerLine-style tabs, SSH detection, and modern UI enhancements.

![WezTerm](https://img.shields.io/badge/WezTerm-Latest-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## ✨ Features

### 🎨 Visual Enhancements
- **Rounded Tab Bar** - Modern rounded corner tabs with subtle dot separators
- **SSH Detection** - Automatically color-codes SSH/remote sessions with 🔌 icon
  - Active SSH tabs: Vibrant gold color (`#f9c823`)
  - Active local tabs: Deep blue color (`#0965c0`)
  - Background gradient changes between cool blue and warm earthy tones
- **Dual Gradient Backgrounds** - Dynamic gradients that change based on session type
  - Local sessions: Cool blue gradient (`#011423` → `#01304a`)
  - SSH sessions: Warm earthy gradient (`#140A03` → `#351F10`)
- **Inactive Pane Dimming** - 60% dimming to highlight active pane
- **Smooth Cursor** - 60fps blinking block cursor with ease-in/out animations
- **Compact Font Styling** - 13pt with 0.9 line height for efficient screen usage
- **Font Ligatures** - Beautiful programming ligatures enabled
- **Custom Coolnight Color Scheme** - Easy on the eyes dark blue theme

### ⌨️ Productivity Features
- **Leader Key** - `CTRL+Space` with 👾 visual indicator (2-second timeout)
- **40+ Keybindings** - Comprehensive shortcuts for all operations
- **FZF Integration** - Quick file searching with `CTRL+F`
- **Hover-to-Focus** - Auto-focus panes on mouse hover
- **Smart Tab Closing** - Jumps to most recently used tab
- **Tab Renaming** - Interactive tab renaming with `Leader+R`
- **Pane Splitting** - Horizontal and vertical splits
- **Quick Navigation** - Word jumping with `CTRL+Arrow`

### 🔧 Quality of Life
- No audible bell (disabled)
- No close confirmation prompts
- Mouse cursor hides when typing
- Window remembers position on startup
- 100,000 line scrollback buffer
- WebGPU rendering for performance
- Command palette with compact styling

---

## 📦 Installation

### Prerequisites
- [WezTerm](https://wezfurlong.org/wezterm/) (latest version recommended)
- [MesloLGS Nerd Font](https://github.com/romkatv/powerlevel10k#manual-font-installation) (for PowerLine arrows and icons)
- [fzf](https://github.com/junegunn/fzf) (optional, for fuzzy file search)
- [fd](https://github.com/sharkdp/fd) (optional, for enhanced file search)

### macOS Installation

```bash
# Install WezTerm
brew install --cask wezterm

# Install dependencies
brew install fzf fd

# Install fonts
brew tap homebrew/cask-fonts
brew install --cask font-meslo-lg-nerd-font

# Copy configuration
cp .wezterm.lua ~/.wezterm.lua

# Restart WezTerm
```

---

## ⌨️ Keybindings Cheat Sheet

### Leader Key
- **`CTRL+Space`** - Activate leader mode (shows 👾 icon)

### Window Management
| Shortcut | Action |
|----------|--------|
| `CTRL+F` | FZF search (entire system) |
| `CTRL+SHIFT+F` | FZF search (current directory) |
| `CTRL+SHIFT+P` | Command palette |
| `Leader+N` | New window |
| `Leader+SHIFT+Q` | Quit application |
| `SHIFT+PageUp/Down` | Scroll by page |

### Tab Management
| Shortcut | Action |
|----------|--------|
| `Leader+T` | New tab |
| `Leader+R` | Rename tab |
| `Leader+0-9` | Jump to tab by number |
| `ALT+←/→` | Navigate previous/next tab |
| `CTRL+W` | Close current tab |

### Pane Management
| Shortcut | Action |
|----------|--------|
| `Leader+\|` | Split horizontally |
| `Leader+\` | Split vertically |
| `Leader+SHIFT+X` | Close pane |
| `CTRL+SHIFT+Arrows` | Resize pane |
| `CTRL+ALT+SHIFT+\|` | Interactive pane select |
| `ALT+Enter` | Toggle fullscreen |

### Font & Display
| Shortcut | Action |
|----------|--------|
| `CTRL+=` | Increase font size |
| `CTRL+-` | Decrease font size |
| `Leader+CTRL+0` | Reset font size |

### Text Editing
| Shortcut | Action |
|----------|--------|
| `CTRL+SHIFT+C` | Copy to clipboard |
| `CTRL+SHIFT+V` | Paste from clipboard |
| `CTRL+SHIFT+ALT+C` | Activate copy mode |
| `CTRL+←/→` | Jump by word |

---

## 🎨 Color Scheme

### Coolnight Theme (Local Sessions)
- **Background Gradient**: Deep blue to ocean blue (`#011423` → `#01304a`)
- **Active Tab**: Deep blue (`#0965c0`)
- **Foreground**: Light blue (`#CBE0F0`)
- **Cursor**: Bright green (`#47FF9C`)
- **Selection**: Dark blue highlight (`#033259`)

### SSH Theme (Remote Sessions)
- **Background Gradient**: Deep earthy brown to warm amber (`#140A03` → `#351F10`)
- **Active Tab**: Vibrant gold (`#f9c823`)
- **Foreground**: Dark blue (`#011423`)
- **Cursor**: Amber yellow (`#FFE073`)

---

## 🔧 Customization

### Changing Window Position
Edit line ~226 in `.wezterm.lua`:
```lua
window:gui_window():set_position(1500, 450)  -- x, y coordinates
```

### Changing Default Directory
Edit line ~80:
```lua
config.default_cwd = wezterm.home_dir .. "/YOUR/PATH"
```

### Changing SSH Icon
Edit lines ~113-117 to uncomment your preferred icon:
```lua
local SSH_ICON = wezterm.nerdfonts.md_lan -- LAN cable (default)
-- local SSH_ICON = wezterm.nerdfonts.md_server_network -- Server
-- local SSH_ICON = wezterm.nerdfonts.md_web -- Web
-- local SSH_ICON = wezterm.nerdfonts.fa_exchange -- Exchange
-- local SSH_ICON = wezterm.nerdfonts.cod_remote -- Remote
```

### Adjusting Local Gradient
Edit lines ~49-52 to customize local session gradient:
```lua
config.window_background_gradient = {
	colors = { "#011423", "#01304a" },  -- Deep blue to ocean blue
	orientation = "Vertical",
}
```

### Adjusting SSH Gradient
Edit lines ~337-340 to customize SSH session gradient:
```lua
overrides.window_background_gradient = {
	colors = { "#140A03", "#351F10" },  -- Deep brown to warm amber
	orientation = "Vertical",
}
```

### Font Settings
Edit lines ~68-70:
```lua
config.font_size = 13  -- Compact 13pt
config.line_height = 0.9  -- Tight line spacing (1.0 = normal)
```

### Tab Colors
Edit lines ~258-263 to customize active tab colors:
```lua
-- Active SSH tab
background = "#f9c823"  -- Vibrant gold
-- Active local tab
background = "#0965c0"  -- Deep blue
```

---

## 📁 File Structure

```
.
├── .wezterm.lua          # Main configuration file
└── WEZTERM_README.md     # This file
```

---

## 🎯 Configuration Highlights

### Organized Sections
The configuration is cleanly organized into logical sections:
- Color Scheme
- Window Styles
- Font Styles
- Cursor Style
- Default Terminal
- Quality-of-Life Settings
- Tab Bar Styles
- Performance Optimizations
- Keybindings
- Event Handlers

### SSH Detection
Automatically detects SSH sessions by checking the foreground process name. When detected:
- Tab bar shows 🔌 icon and amber color
- Window title prefixed with "SSH:"
- Background color switches to warm brown
- Inactive pane dimming still applies

### Leader Key with Visual Feedback
The leader key (`CTRL+Space`) shows a 👾 space invader icon in the tab bar when active, giving you clear visual feedback that you're in leader mode.

---

## 🐛 Troubleshooting

### PowerLine arrows not showing
Install a Nerd Font:
```bash
brew install --cask font-meslo-lg-nerd-font
```

### FZF shortcuts not working
Install fzf and fd:
```bash
brew install fzf fd
```

### Window snapping not working
The config includes macOS integration settings. If issues persist, check System Preferences → Accessibility → Display.

### Config not loading
Check WezTerm debug overlay (`CTRL+SHIFT+L`) for error messages.

---

## 📝 Notes

- **Font**: MesloLGS Nerd Font Mono at 13pt with 0.9 line height (compact)
- **Tab Style**: Rounded corners with dot separators for modern look
- **Tab Width**: Max 50 characters (wider than default)
- **Window Position**: Opens at x=1500, y=450 (customizable)
- **Opacity**: 80% with macOS blur effect
- **GPU**: WebGPU rendering enabled for performance
- **Scrollback**: 100,000 lines
- **Default Shell**: zsh in `~/CODE/Ideas`

---

## 🙏 Credits

- Inspired by the WezTerm community
- PowerLine arrows from Nerd Fonts
- Coolnight color scheme: Custom
- SSH detection pattern: Custom implementation

---

## 📄 License

MIT License - Feel free to use and modify!

---

## 🌟 Star this config if you find it useful!

Made with ❤️ for terminal enthusiasts
