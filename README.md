# VPN UC3M TUI

Comandos de terminal para conectar y desconectar de la VPN de la UC3M mediante el portal GlobalProtect `myvpn.uc3m.es`.

El cliente utilizado es `gpclient` (paquete Arch Linux `globalprotect-openconnect`). La autenticación SAML se completa en el navegador predeterminado; las credenciales no se guardan en este repositorio ni se pasan como argumentos.

## Requisitos

- Arch Linux
- `globalprotect-openconnect`
- `sudo`
- Navegador predeterminado configurado

Instala el cliente en Arch Linux:

```sh
sudo pacman -S globalprotect-openconnect
```

## Instalar los comandos

Desde este directorio:

```sh
install -Dm755 bin/vpn-uni-on "$HOME/.local/bin/vpn-uni-on"
install -Dm755 bin/vpn-uni-off "$HOME/.local/bin/vpn-uni-off"
```

Comprueba que `$HOME/.local/bin` está en `PATH`.

## Uso

```sh
vpn-uni-on
vpn-uni-off
```

`vpn-uni-on` solicita privilegios para crear el túnel y abre el flujo de autenticación en el navegador. El registro temporal se guarda con permisos privados en el directorio de sesión (`$XDG_RUNTIME_DIR`) y `vpn-uni-off` lo elimina al desconectar.
