# ydotool for Void Linux

Build [ydotool](https://github.com/ReimuNotMoe/ydotool) from its upstream release archive using the Void Linux `xbps-src` build system. The package includes the client, daemon, man pages, and an opt-in runit service. The upstream software is licensed under [AGPL-3.0-or-later](https://github.com/ReimuNotMoe/ydotool/blob/v1.0.4/LICENSE), and its license is installed with the package.

With [vcn](https://voidlinuxcn.github.io/source-packages/):

```sh
vcn sync
vcn install ydotool
```

To build directly, run the following from a directory containing a bootstrapped Void `void-packages` checkout.

```sh
git clone https://github.com/voidlinuxcn/pkg-ydotool.git
cp -a pkg-ydotool/srcpkgs/ydotool void-packages/srcpkgs/
cd void-packages
./xbps-src pkg ydotool
sudo xbps-install -R "$PWD/hostdir/binpkgs" ydotool
```

To use the optional runit service, configure `YDOTOOL_SOCKET_OWNER` in `/etc/sv/ydotoold/conf` with the numeric UID and GID of the account that should be able to inject input. The socket stays private to root by default. The daemon needs the kernel's `uinput` device.

```sh
sudo modprobe uinput
sudo ln -s /etc/sv/ydotoold /var/service/
export YDOTOOL_SOCKET=/run/ydotoold/socket
ydotool --help
```
