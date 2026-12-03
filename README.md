# ydotool moved to Void Linux CN packages

The maintained recipe is now in [voidlinuxcn/void-packages](https://github.com/voidlinuxcn/void-packages/tree/main/srcpkgs/ydotool).

The [Void Linux CN binary repository](https://github.com/voidlinuxcn/void-packages#binary-repository) provides signed glibc builds for x86_64 and aarch64. With that repository configured, use `sudo xbps-install -S ydotool`.

For musl, you can copy `srcpkgs/ydotool` from the maintained repository into an official `void-packages` checkout and run `./xbps-src pkg ydotool`.
