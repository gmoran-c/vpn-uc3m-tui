# UC3M VPN TUI

Terminal commands for connecting to and disconnecting from the UC3M VPN through the GlobalProtect portal `myvpn.uc3m.es`.

The client is `gpclient` (provided by the Arch Linux package `globalprotect-openconnect`). SAML authentication is completed in the default browser; credentials are not stored in this repository or passed as command-line arguments.

## Requirements

- Arch Linux
- `globalprotect-openconnect`
- `sudo`
- A configured default browser

Install the client on Arch Linux:

```sh
sudo pacman -S globalprotect-openconnect
```

## Install the commands

From this directory:

```sh
install -Dm755 bin/vpn-uni-on "$HOME/.local/bin/vpn-uni-on"
install -Dm755 bin/vpn-uni-off "$HOME/.local/bin/vpn-uni-off"
```

Make sure `$HOME/.local/bin` is in your `PATH`.

## Usage

```sh
vpn-uni-on
vpn-uni-off
```

`vpn-uni-on` requests administrator privileges to create the tunnel and opens the authentication flow in the browser. The temporary log is stored with private permissions in the session runtime directory (`$XDG_RUNTIME_DIR`); `vpn-uni-off` removes it when disconnecting.
