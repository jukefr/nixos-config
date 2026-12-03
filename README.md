# [nixos-config](https://code.juke.fr/kay/nixos-config)
my nixos and home-manager config files

![NixOS](https://img.shields.io/badge/NixOS-5277C3?style=flat-square&logo=nixos&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/nixos-config/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## install

**desktop**

```shell
$ git clone https://code.eutychia.org/kay/nixos-config.git

$ cd nixos-config

$ sudo ln -sf $PWD/nixos/configuration.nix /etc/nixos/configuration.nix

$ sudo nixos-rebuild switch

# Install home-manager at this point

$ ln -sf $PWD/home-manager/home.nix $HOME/.config/nixpgs/home.nix

$ home-manager switch
```

**desktop vfio**

```shell
$ git clone https://code.eutychia.org/kay/nixos-config.git

$ cd nixos-config

$ sudo ln -sf $PWD/nixos/configuration-vfio.nix /etc/nixos/configuration.nix

$ sudo nixos-rebuild switch # and probably reboot at this point

# Install home-manager at this point

$ ln -sf $PWD/home-manager/home.nix $HOME/nixpgs/home.nix

$ home-manager switch
```

**surface**

You will also need `nixos-surface`

Builds are distributed to the `builder` host.

```shell
$ git clone https://code.eutychia.org/kay/nixos-config.git

$ cd nixos-config

$ sudo ln -sf $PWD/nixos/configuration-surface.nix /etc/nixos/configuration.nix

$ sudo nixos-rebuild switch

# Install home-manager at this point

$ ln -sf $PWD/home-manager/home.nix $HOME/.config/nixpgs/home.nix

$ env CURRENT_HOST=surface home-manager switch
```

## features

- desktop
- ms surface
- vfio vm
- Use the Desktop machine as a Parsec host to stream games to the Surface machine via a KVM Windows VM with VFIO GPU passthrough.
- Sample virt-manager XML included in `virt-manager/vfio-windows.xml`. Works perfect with latest nvidia drivers and Parsec host.

## screenshots

**desktop**

<a href="#">![desktop screen](https://i.ibb.co/1mN6KWy/2020-12-24-23-28-401.png)</a>

**surface**

<a href="#">![desktop screen screen](https://i.imgur.com/6Sjgufq.png)</a>

**vfio**

<a href="#">![screen](https://i.imgur.com/apytNk7.png)</a>
<a href="#">![screen](https://i.imgur.com/rZmSGa2.png)</a>

## todos

- [ ] update nixos-surface
  - [ ] kernel
  - [ ] libwacom
  - [ ] ipts firmware
- [ ] DRY up
  - [ ] X/noX module
  - [ ] better way than env var deal with different hosts
- [ ] create a module for 2x scaled wallpapers and only include x1 assets in repo and compile 2x assets at build on HiDPI screens
- [ ] create a module to bootstrap win10 vfio qemu vm with virsh
  - [ ] win 10 iso dl
  - [ ] proxmox latest virtio drivers iso download
  - [ ] auto dump/patch gpu rom



## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).

## Development

To clone the repository locally:

```bash
$ git clone https://code.juke.fr/kay/nixos-config.git
```

## Contributing

More to come later.

### Issues
Open new issues by mailing [eutychia.gitlab+nixos-config-issue@gmail.com](mailto:eutychia.gitlab+nixos-config-issue@gmail.com)

---
beep boop

