# Nord Windows Terminal Config

![Nord Theme](https://img.shields.io/badge/Theme-Nord-88C0D0)
![Windows Terminal](https://img.shields.io/badge/Windows-Terminal-blue?logo=windows-terminal&logoColor=white)

![Preview](./images/preview.png)

A clean, minimal **Nord-themed configuration** for Windows Terminal
Designed to be distraction-free, readable, and opinionated in the right places.

This setup applies a consistent Nord aesthetic across all profiles while keeping the UI simple and predictable.

## Preview ⚡

![Command Prompt Preview](./images/cmd.png)

![Windows PowerShell Preview](./images/powershell.png)

## Features ✨

- Nord color scheme (complete and accurate palette)
- Minimal UI with generous padding
- Vintage block cursor
- Copy-on-select enabled
- Plain-text copy (no formatting)
- Shared defaults across all profiles
- Works with Command Prompt, PowerShell, and Visual Studio developer shells
- No background acrylic (clean Nord look)

## Design Philosophy 🧠

This configuration is intentionally **simple and opinionated**:

- One shared set of defaults for all profiles
- Minimal visual noise
- Explicit behavior over hidden magic
- Easy to read, easy to modify

Ideal for users who want a terminal that looks good without constant tweaking.

## Configuration Highlights ⚙️

### Cursor

- Shape: `vintage`
- Height: `32`

Classic block cursor with a balanced height for modern displays.

### Font

- Font: **Fira Code**
- Ligatures: Enabled

Make sure Fira Code is installed on your system.  
If not, Windows Terminal will fall back to the default monospace font.

### Padding

- Padding: `25px`

Intentionally spacious for a clean, uncluttered layout.

### Default Profile

- Default shell: **Command Prompt (`cmd.exe`)**

Chosen for simplicity and speed.  
PowerShell and Developer shells are still available.

### Keybindings

| Action                 | Shortcut           |
| ---------------------- | ------------------ |
| Copy                   | `Ctrl + Shift + C` |
| Paste                  | `Ctrl + Shift + V` |
| Find                   | `Ctrl + Shift + F` |
| Split pane (duplicate) | `Alt + Shift + D`  |

## Installation 🚀

1. Install **Windows Terminal** (Microsoft Store or Winget)
2. Open settings:
   - Press `Ctrl + ,` in Windows Terminal
   - Or go to **Settings → Open JSON file**
3. Back up your existing `settings.json`
4. Replace it with this config
5. Save and restart Windows Terminal

## Customization 🛠️

This config is meant to be a solid base. You may want to:

- Adjust padding for smaller screens
- Change cursor shape or height
- Switch the default profile

All shared settings live under `profiles.defaults`.

## Notes on GUIDs 🆔

Profile GUIDs are intentionally included and safe to publish.  
Advanced users may regenerate them if desired.

## Compatibility 💻

- Windows Terminal (modern versions)
- Windows 10 / 11
- Visual Studio profiles are ignored automatically if not installed

## License 📄

Free to use, modify, and share.
