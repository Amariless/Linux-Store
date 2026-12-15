<p align="center">
  <img src="docs/icon.png" width="96" alt="Linux Store icon">
</p>

<h1 align="center">Linux Store</h1>

<p align="center">
One place to find, install, update and remove apps from your distro's official repositories (pacman, APT, DNF) and from Flathub.
</p>

<p align="center">
  <a href="https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store-x86_64"><img src="docs/download.svg" width="312" alt="Download Linux Store"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Linux-Store/releases/latest">Release notes</a>
</p>

## Install

1. Click **Download Linux Store** above. You get a single file, `linux-store-x86_64`: that file is the whole app.
2. Allow it to run. In your file manager, right-click the file, open **Properties → Permissions** and turn on **Allow executing file as program**. Or, in a terminal:

   ```bash
   chmod +x ~/Downloads/linux-store-x86_64
   ```

3. Double-click it to open it.

The app tells you when there is a new version and updates itself. Every update is signed, and an update with an invalid signature is never installed.

The **Source code** files on the release page are not the app; you don't need them.

## Requirements

- A 64-bit (x86_64) Linux with glibc 2.39 or newer, e.g. Arch, CachyOS, Fedora 40+, Ubuntu 24.04+, Linux Mint 22+, Debian 13.
- `webkit2gtk-4.1` and `polkit`. On Ubuntu and Linux Mint, if the app doesn't open, install them with `sudo apt install libwebkit2gtk-4.1-0 polkitd`.
- `flatpak`, if you want apps from Flathub.

So far it has only been tested on Arch-based systems. On Debian, Ubuntu and Linux Mint, apps from your distro's repositories show up without icons or screenshots for now; Flathub apps look complete.

See [CREDITS.md](CREDITS.md) for the icon's license.
