# nixos-config

Earlier pre-flake NixOS and Home Manager desktop configuration, including a Microsoft Surface config, a KVM Windows VFIO GPU passthrough setup (`virt-manager/vfio-windows.xml`), and wallpapers. Superseded by [jukefr/config](https://github.com/jukefr/config).

![NixOS](https://img.shields.io/badge/NixOS-5277C3?style=flat-square&logo=nixos&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/nixos-config/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## What is included

- Desktop NixOS configuration (`nixos/configuration.nix`)
- VFIO GPU passthrough configuration (`nixos/configuration-vfio.nix`) and `virt-manager/vfio-windows.xml` for streaming a KVM Windows VM over Parsec
- Microsoft Surface configuration (`nixos/configuration-surface.nix`, requires `nixos-surface`)
- Home Manager setup (`home-manager/home.nix`)

## Installation

### Desktop

```bash
git clone https://github.com/jukefr/nixos-config.git
cd nixos-config
sudo ln -sf "$PWD/nixos/configuration.nix" /etc/nixos/configuration.nix
sudo nixos-rebuild switch

ln -sf "$PWD/home-manager/home.nix" "$HOME/.config/nixpkgs/home.nix"
home-manager switch
```

### Desktop with VFIO

```bash
sudo ln -sf "$PWD/nixos/configuration-vfio.nix" /etc/nixos/configuration.nix
sudo nixos-rebuild switch
# Reboot, then run home-manager switch
```

### Surface

```bash
sudo ln -sf "$PWD/nixos/configuration-surface.nix" /etc/nixos/configuration.nix
sudo nixos-rebuild switch
CURRENT_HOST=surface home-manager switch
```

## Screenshots

![Desktop screenshot](https://i.ibb.co/1mN6KWy/2020-12-24-23-28-401.png)

![Surface screenshot](https://i.imgur.com/6Sjgufq.png)

![VFIO screenshot](https://i.imgur.com/apytNk7.png)

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).
