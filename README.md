<p align="center">
  <img src="docs/icon.png" width="96" alt="Linux Store icon">
</p>

<h1 align="center">Linux Store</h1>

One place to find, install, update and remove apps from your distro's official repositories (pacman, APT, DNF) and from Flathub.

## Install

Download `linux-store-x86_64` from the [latest release](https://github.com/Amariless/Linux-Store-releases/releases/latest), make it executable and open it:

```bash
chmod +x linux-store-x86_64 && ./linux-store-x86_64
```

It needs `webkit2gtk-4.1`, `polkit`, and glibc 2.39 or newer. Add `flatpak` to use Flathub. So far it has only been tested on Arch-based systems.

The app tells you when there is a new version and updates itself. Every update is signed, and one with an invalid signature is never installed.

See [CREDITS.md](CREDITS.md) for the icon's license.
