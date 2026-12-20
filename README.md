# sys-clipboard.yazi

Synchronize files between the Yazi file manager and your system clipboard. Supports both copy and paste on Linux, macOS, and Windows desktops.

### A fork of clipboard.yazi by XYenon

Compared to the original, the following changes have been made:

- Files no longer have to be yanked to be copied to clipboard. For some reason this breaks both copying to clipboard and regular yazi yanking together with one key, so use the original if you want that behavior.

- The file has been renamed to sys-clipboard to not step on the toes of the new builtin Yazi clipboard plugin.

Disclaimer: AI was used in the creation of this fork. However, it's like 5 lines of code, and I've tested it, so everything should work fine.

## Features

- **Copy**: Yank files from Yazi and make them available to other applications via the system clipboard.
- **Paste**: Copy files from the system clipboard into the current Yazi directory, with conflict resolution (overwrite / rename / skip).

## Requirements

| Platform | Copy | Paste |
| -------- | ---- | ----- |
| Linux (X11) | `xclip` | `xclip` |
| Linux (Wayland) | `wl-copy` (`wl-clipboard`) | `wl-paste` (`wl-clipboard`) |
| macOS | Built-in `osascript` | Built-in `osascript` |
| Windows | Built-in `powershell.exe` | Built-in `powershell.exe` |

## Installation

Install the plugin via the package manager:

```bash
ya pkg add cringeybabey/sys-clipboard
```

This clones the repository, adds it to `~/.config/yazi/package.toml`, and pins the current revision.

## Usage

Add shortcuts in `~/.config/yazi/keymap.toml`:

```toml
# Copy yanked files to the system clipboard
[[mgr.prepend_keymap]]
on  = "<C-y>"
run = 'plugin clipboard -- --action=copy'
desc = "Yank to system clipboard (copy)"

# Keep behaviour consistent with cut
[[mgr.prepend_keymap]]
on  = "<C-x>"
run = [ "remove", 'plugin clipboard -- --action=copy' ]
desc = "Delete and copy to system clipboard (cut)"

# Paste files from the system clipboard into the current directory
[[mgr.prepend_keymap]]
on  = "<C-p>"
run = 'plugin clipboard -- --action=paste'
desc = "Paste from system clipboard"
```

## Optional arguments

The plugin accepts the following boolean arguments:

- `notify-unknown-display-server`
  - Default `false`: silently exit when the Linux display server is unknown (useful for TTY or remote sessions).
  - `true`: show a notification to warn that the operation is unavailable in the current session.
- `disable-paste-notifications`
  - Default `false`: show a notification to confirm a successful paste.
  - `true`: no notification shown after a successful paste.

Example invocations:

```toml
# Warn when the Linux display server is unknown (applies to copy and paste)
[[mgr.prepend_keymap]]
on  = "<C-y>"
run = 'plugin clipboard -- --action=copy --notify-unknown-display-server'
desc = "Yank selected files (copy)"

# Skip the success notification after pasting
[[mgr.prepend_keymap]]
on  = "<C-p>"
run = 'plugin clipboard -- --action=paste --disable-paste-notifications'
desc = "Paste yanked system clipboard files"
```

## Troubleshooting

- **`Copy failed: xclip/wl-copy not found`**: install `xclip` for X11 or `wl-clipboard` (`wl-copy`) for Wayland.
- **`Paste failed: xclip/wl-paste not found`**: install `xclip` for X11 or `wl-clipboard` (`wl-paste`) for Wayland.
- **`Unknown display server`**: ensure Yazi runs in a Wayland or X11 session. Enable `notify-unknown-display-server` to surface a visible warning.
- **`powershell.exe not found`**: ensure `%SystemRoot%\System32\WindowsPowerShell\v1.0` is on your `PATH`.

## Development

This repository uses [treefmt](https://github.com/numtide/treefmt) for formatting:

```bash
nix fmt
```

Feel free to open a PR to support more desktop environments.
