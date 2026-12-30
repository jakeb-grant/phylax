# phylax

> **No longer maintained.** This is the final release and the repository is archived.
> Forks are welcome.
>
> Use [Soteria](https://github.com/imvaskel/soteria), which phylax was forked from, or the prompt in a [Strand](https://strand.jacobgrant.dev) shell.

A Polkit authentication agent written in GTK4 for Arch Linux.

[![AUR](https://img.shields.io/aur/version/phylax-git?label=AUR&logo=archlinux)](https://aur.archlinux.org/packages/phylax-git)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

Every Wayland compositor needs a polkit agent, and most of the options are either unmaintained GNOME leftovers or headless password prompts. Phylax is a minimal GTK4 dialog that just works — CSS-themeable, zeroizes passwords from memory, and handles the new socket-activated polkit on Arch out of the box.

> Forked from [Soteria](https://github.com/imvaskel/soteria) by Vaskel.

![Example authentication popup](.github/example_popup.png)

## Features

- **GTK4 Native** - Modern, lightweight authentication dialogs
- **User Selection** - Switch between available identities when authenticating
- **Retry Support** - Clear feedback on failed attempts with retry capability
- **Custom Styling** - Optional CSS theming support
- **Secure** - Passwords are zeroized from memory after use

## Installation

### AUR (recommended)

```bash
yay -S phylax-git
```

### Prebuilt binary

Download from [GitHub Releases](https://github.com/jakeb-grant/phylax/releases):

```bash
tar -xzf phylax-v*.tar.gz
sudo mv phylax /usr/local/bin/
```

### From source

```bash
git clone https://github.com/jakeb-grant/phylax.git
cd phylax
cargo build --release
sudo cp target/release/phylax /usr/local/bin/
```

### Dependencies

- GTK4
- Polkit

## Usage

Add Phylax to your compositor startup. For Hyprland:

```conf
exec-once = phylax
windowrulev2 = pin, class:io.github.jakebgrant.phylax
```

For Sway:

```conf
exec phylax
```

### Debugging

```bash
RUST_LOG=debug phylax
```

## Configuration

Configuration files are stored in `~/.config/phylax/`.

### config.toml

```toml
# Custom polkit helper path (only needed for non-standard locations)
helper_path = "/usr/lib/polkit-1/polkit-agent-helper-1"

# Socket path for polkit 127-3+ (Arch Linux)
socket_path = "/run/polkit/agent-helper.socket"
```

> **Note:** Arch Linux polkit 127-3 removed setuid from the authentication helper and switched to systemd socket activation. Phylax automatically uses the socket when available and falls back to the legacy helper spawn for older polkit versions.

### style.css

Custom GTK4 styling for the authentication dialog. CSS is hot-reloaded each time the dialog appears.

#### Available CSS Classes

| Class | Element |
|-------|---------|
| `.auth-window` | Main window |
| `.auth-container` | Outer container |
| `.auth-header` | "Authentication Required" title |
| `.auth-message` | Polkit message |
| `.auth-retry` | Error/retry text |
| `.auth-identity-box` | Dropdown wrapper |
| `.auth-identity` | User dropdown |
| `.auth-password` | Password entry |
| `.auth-buttons` | Button container |
| `.auth-cancel` | Cancel button |
| `.auth-confirm` | Confirm button |

#### Example

See [examples/catppuccin-mocha.css](examples/catppuccin-mocha.css) for a complete theme.

#### Demo Mode

To preview styling without triggering a real authentication:

```bash
PHYLAX_DEMO=1 phylax
```

## License

Apache-2.0
