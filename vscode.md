# VS Code Cheat Sheet

[← Back to index](README.md)

Shortcuts below use Windows/Linux keys. On Mac, use `Cmd` instead of `Ctrl` for most.

## Essential shortcuts
| Action | Shortcut |
|---|---|
| Command Palette | `Ctrl+Shift+P` |
| Open file quickly | `Ctrl+P` |
| Save | `Ctrl+S` |
| Find in file | `Ctrl+F` |
| Find in all files | `Ctrl+Shift+F` |
| Replace | `Ctrl+H` |
| Toggle terminal | `` Ctrl+` `` |
| Toggle sidebar | `Ctrl+B` |
| Comment line | `Ctrl+/` |
| Duplicate line | `Shift+Alt+Down` |
| Move line up/down | `Alt+Up` / `Alt+Down` |
| Select next same word | `Ctrl+D` |
| Go to definition | `F12` |
| Rename symbol | `F2` |
| Format document | `Shift+Alt+F` |
| Split editor | `Ctrl+\` |
| Zen mode | `Ctrl+K` then `Z` |

## Terminal
- Open: `` Ctrl+` `` or Terminal → New Terminal.
- New terminal tab: `Ctrl+Shift+`` ` ``.
- Kill terminal: trash icon in terminal panel.

## Useful extensions
- **C/C++** (Microsoft) — C and C++ support.
- **Python** (Microsoft) — Python support and debugging.
- **Prettier** (esbenp) — formats HTML/CSS/JS/JSON. Note: Prettier does not format Python or C.
- **GitLens** — Git blame and history inside the editor.
- **Live Share** — code together with a friend.

## Settings worth knowing
Open with `Ctrl+,`:
- `editor.formatOnSave` — format when you save.
- `editor.tabSize` — usually 4 (2 for HTML/CSS/JS).
- `files.autoSave` — set to `afterDelay` if you forget to save.
- `editor.wordWrap` — `on` for long lines.

## Debugging basics
1. Click left of a line number to add a breakpoint (red dot).
2. Press `F5` to start debugging.
3. `F10` step over, `F11` step into, `Shift+F5` stop.
4. Hover a variable to see its value.

## Source Control (Git in VS Code)
- Source Control icon (`Ctrl+Shift+G`) shows changed files.
- `+` stages a file, tick ✓ commits, `...` menu has push/pull.
