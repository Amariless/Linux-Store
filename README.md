<p align="center">
  <img src="docs/banner.png" alt="Linux Store" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store-x86_64.AppImage"><img src="https://img.shields.io/badge/Linux-AppImage-17161c?style=for-the-badge&labelColor=7fbbb3&logo=linux&logoColor=white" alt="Download the AppImage"></a>
  <a href="https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store_amd64.deb"><img src="https://img.shields.io/badge/Ubuntu_·_Debian-.deb-17161c?style=for-the-badge&labelColor=7fbbb3" alt="Download the .deb package"></a>
  <a href="https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store.x86_64.rpm"><img src="https://img.shields.io/badge/Fedora_·_openSUSE-.rpm-17161c?style=for-the-badge&labelColor=7fbbb3" alt="Download the .rpm package"></a>
  <a href="https://github.com/Amariless/Linux-Store-source"><img src="https://img.shields.io/badge/Source_code-7fbbb3?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Linux-Store/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Linux-Store?label=version&color=7fbbb3" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Linux-Store/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Linux-Store.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/platform-Linux-3d444d" alt="Linux">
</p>

<p align="center">
  <img src="docs/01-explore-dark.png" alt="Linux Store's Explore page in the dark theme: app of the day, picks of the week and popular apps" width="100%">
</p>

## What it is

Linux Store is an app store for Linux. It finds, installs, updates and removes apps from your **distribution's official repositories**, from **Flathub** and **elementary AppCenter** and, if you choose, from **GitHub projects**. It also brings games from **itch.io**. All in one window.

When an app is in more than one place you see a single card, and on its page you pick where to install it from. Before anything is installed, Linux Store checks that the source requires signed packages and shows you who signs it.

## Highlights

<table>
<tr>
<td width="50%"><img src="docs/02-app-page.png" alt="The GIMP page, available from pacman and Flathub, with screenshots, rating and details"></td>
<td width="50%"><img src="docs/03-games-dark.png" alt="The Games category with ratings and the source of each app"></td>
</tr>
<tr>
<td valign="top"><b>One page per app.</b> Screenshots, description, version, size, license and ratings. The badges under the name show every source that has the app; a click switches which one gets installed and which reviews you see.</td>
<td valign="top"><b>Explore.</b> App of the day, picks of the week, trending, new, popular and top rated, plus categories sorted by popularity, rating or name. Search works offline from a local index.</td>
</tr>
<tr>
<td><img src="docs/04-updates.png" alt="The Updates tab with 15 APT packages and a notice that a restart is needed"></td>
<td><img src="docs/05-github.png" alt="The GitHub tab with a warning about unsigned files, and lists of popular projects"></td>
</tr>
<tr>
<td valign="top"><b>Everything up to date at once.</b> The Updates tab brings all sources together, with live progress and a log for each task. It tells you when a restart is needed.</td>
<td valign="top"><b>GitHub, with care.</b> Browse about 2,000 projects that publish something for Linux, or paste any project's address. Almost nothing on GitHub is signed, so you always see a warning and confirm before installing. The community's AppImageHub list is here too.</td>
</tr>
<tr>
<td><img src="docs/06-itch.png" alt="The itch.io tab with games that have a Linux version and the list of 835 genres open, with its own search box"></td>
<td><img src="docs/07-itch-page.png" alt="An itch.io game page with its screenshots, author and a warning that it is not signed"></td>
</tr>
<tr>
<td valign="top"><b>Games from itch.io.</b> Browse games and game-making tools with a Linux version, and filter by platform, price, rating and more than 800 genres. Looking around needs no account; itch.io asks for a free one to install and to search by name. Games for adults stay blurred until you say otherwise.</td>
<td valign="top"><b>Install, play, update, remove.</b> Paid games you don't own say Buy and open their page in your browser. Games open in a sandbox that can't see your files. What you installed keeps opening even if itch.io or its installer stop working.</td>
</tr>
</table>

### A wishlist for every store

<p align="center">
  <img src="docs/08-wishlist.png" alt="The wishlist, with apps and games grouped by store" width="100%">
</p>

Press the heart on any app or game to keep it for later. The list is grouped by store or in folders of your own, works offline and is saved only on your computer.

<details>
<summary><b>If a store changes or fails</b></summary>
<br>

- A broken, empty, cut-off or very slow answer never replaces the last good list, loses what you have installed or closes the app. Each tab is on its own: if one fails, the others keep working.
- If itch.io changes, the tab tries another way to read it and can pick up a small signed fix without updating the whole app. As a last resort it offers the itch.io site in a window of its own.
- Don't want a store? Hide it in Settings. It stops using the internet and what you installed from it stays.

</details>

<details>
<summary><b>CurseForge (provisional, turned off)</b></summary>
<br>

Mods and add-ons for games, only through CurseForge's official API and only with an API key of your own, added in Settings. No key comes with the app. Downloads are checked against CurseForge's SHA-1, go to the folder you choose and never replace or delete a file Linux Store didn't put there. If an author doesn't allow downloads from other apps, it opens their page instead.

It has been tested with a simulated server, **not yet with the real CurseForge**, so expect rough edges.

</details>

<details>
<summary><b>Installing safely</b></summary>
<br>

- Before installing, a window shows the source, version, signature (method and key fingerprint), size, dependencies, Flatpak permissions and the exact command it will run.
- Installs are blocked if a source accepts unsigned packages: pacman, APT, DNF and zypper settings are checked, and the Flathub remote must have signature checks on.
- Administrator access goes through polkit (`pkexec`); Linux Store never sees or stores your password.
- Commands run without a shell, with a fixed list of arguments, and package names are checked against strict rules.
- The app page says who signed the app, or warns that nobody did.
- For GitHub files: the type is decided by the content, the SHA-256 is compared with the one GitHub publishes, and the file is looked up in public malware lists (CIRCL hashlookup). Matching proves the file arrived whole, not that it is safe.

</details>

<details>
<summary><b>Works with your system</b></summary>
<br>

- pacman (Arch, CachyOS, EndeavourOS, Manjaro), APT (Debian, Ubuntu, Mint, Pop!_OS), DNF (Fedora, RHEL, Alma, Rocky) and zypper (openSUSE Leap and Tumbleweed). Snap apps too, if your system has snap.
- Flathub on any distribution, installed for the whole system or just for you.
- On read-only systems such as Silverblue or SteamOS it only shows what can be installed there.
- Recognizes apps you installed some other way, so you can open or remove them from the store.
- Drag an AppImage or a package onto the window: it is checked and installed.
- If another program is installing something, Linux Store waits instead of failing.

</details>

<details>
<summary><b>Ratings, privacy and look</b></summary>
<br>

- Ratings and reviews from ODRS, the same service GNOME Software and KDE Discover use. No account; reading reviews sends no identifier. You can turn them off.
- No telemetry, cookies or accounts of its own. Images are fetched by the app itself, so the window never contacts third parties.
- Light, dark and **System**, which follows your desktop colors. A lightweight mode turns off animations for modest computers.
- The title bar buttons follow the order of your desktop (KDE or GNOME).

</details>

## Speed

<div align="center">

| With a catalog of 4,003 apps | Linux Store 1.3.1 |
|:---|---:|
| Open, until the first apps show | 0.53 s |
| First search, right after opening | 84 ms |
| Each further letter typed | 65 ms |
| Memory after opening | 295 MB |
| Memory after searching and scrolling | 450 MB |

</div>

Median of 10 runs on a Ryzen 7 8700F with 62 GB of RAM and CachyOS. A slower computer will give higher figures. The very first launch, which builds the catalog, took 1.9 s. You can [repeat the test](https://github.com/Amariless/Linux-Store-source#speed) on yours.

<details>
<summary><b>What's new in 1.7</b></summary>
<br>

- Settings drop down from the title bar in a panel of their own, sorted into tabs.
- A refresh button in Explore, GitHub, itch.io, CurseForge and Installed. The list stays in place while it works.
- Optional itch.io checker, off by default. It adds a button to the tab that tells you what works, what fails and what to do, even if the rest of the tab is broken. It doesn't use your account or touch your games.
- Opening your itch.io profile no longer flickers when your account has no games.

</details>

<details>
<summary><b>What's new in 1.6</b></summary>
<br>

**1.6.5**

- Your Steam and Epic Games games have their own section in Installed: open them, open their folder or uninstall them from there.
- Programs in your home folder can be removed too, not only AppImages, when the app can tell which files are theirs.
- Apps that Flathub no longer offers show their icon again.

**1.6.4**

- Every installed app has a button that opens its folder, in the Installed list and on its page. Your file manager shows the program already selected when it can.

**1.6.3**

- In a small window, the names of your apps and games are no longer cut down to a few letters.

**1.6.2**

- The window no longer uses the processor while nothing is happening.
- Long lists of installed packages open and filter at once, scroll smoothly and use less memory.
- The first start shows apps sooner.

**1.6.1**

- *Update all* turns off once everything is already queued, and removing something from the queue takes effect at once.

**1.6.0**

- itch.io: search by name with your account, ratings on every card and a filter by rating.
- itch.io: games for adults appear blurred, and the app asks before opening one. You choose what to do with them in Settings.
- Wishlist folders, with things from any store.
- Click an author's name to see everything else they have in that store.
- Closing the window during an installation no longer cuts it off: the app asks, and can close by itself when it's done.
- Sturdier installs: something cut off by a power failure no longer leaves files behind, and replacing an AppImage keeps the old one until the new one is in place.
- Opens faster, and the GitHub tab no longer freezes the window for a moment.
- An error log, kept only on your computer, with a button to open it.

**1.5.0**

- Wishlist for every store.
- itch.io: Buy button for paid games, installable demos, and your profile with your picture and purchases.
- itch.io: filters for platform, price with a maximum and more than 800 genres, sorted by use or by name. They are remembered.
- Enlarge the icon or cover of anything.
- Windows fit small, scaled and multiple screens.
- itch.io: searching by name found almost nothing. It now shows the matching genre and your own games, and opens itch.io's own search for the rest.

**1.4.0**

- New itch.io tab, with sandboxed games.
- New sources: elementary AppCenter, whose apps are signed, and the AppImageHub list inside the GitHub tab.
- Choose which stores to see in Settings.
- The app page shows clearly who signed the app.
- CurseForge, provisional and turned off.
- Sturdier when a store changes or fails.

</details>

## Download

Click the file for your system. The links always point to the latest version.

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Ubuntu, Debian, Linux Mint** | [`linux-store_amd64.deb`](https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store_amd64.deb) | `sudo apt install ./linux-store_amd64.deb` |
| **Fedora, openSUSE** | [`linux-store.x86_64.rpm`](https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store.x86_64.rpm) | `sudo dnf install ./linux-store.x86_64.rpm` or `sudo zypper install --allow-unsigned-rpm ./linux-store.x86_64.rpm` |
| **Any Linux** | [`linux-store-x86_64.AppImage`](https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store-x86_64.AppImage) | Make it executable (`chmod +x`) and open it. |
| **Any Linux, single file** | [`linux-store-x86_64`](https://github.com/Amariless/Linux-Store/releases/latest/download/linux-store-x86_64) | The program alone, for `~/.local/bin`. Make it executable and run it. It needs WebKitGTK 4.1 installed. |

</div>

You need a 64-bit PC and a system at least as recent as Ubuntu 22.04 or Debian 12 (glibc 2.35). For Flathub apps, `flatpak` must be installed. Installing from the system repositories needs a polkit agent, which every desktop has.

Older versions are on the [Releases](https://github.com/Amariless/Linux-Store/releases) page. Linux Store is for Linux only.

**Updates** are signed, and Linux Store only accepts files published here. It checks when it opens and every 6 hours. The AppImage and the single file replace themselves and restart; if you installed the `.deb` or `.rpm`, it shows you the command to finish.

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
<td align="center"><img src="docs/languages/it.png" width="40" alt="Italian"><br><sub>Italiano</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/languages/pl.png" width="40" alt="Polish"><br><sub>Polski</sub></td>
<td align="center"><img src="docs/languages/ru.png" width="40" alt="Russian"><br><sub>Русский</sub></td>
<td align="center"><img src="docs/languages/tr.png" width="40" alt="Turkish"><br><sub>Türkçe</sub></td>
<td align="center"><img src="docs/languages/ja.png" width="40" alt="Japanese"><br><sub>日本語</sub></td>
<td align="center"><img src="docs/languages/ko.png" width="40" alt="Korean"><br><sub>한국어</sub></td>
<td align="center"><img src="docs/languages/zh.png" width="40" alt="Simplified Chinese"><br><sub>中文</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Linux-Store/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-7fbbb3?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Linux-Store/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-7fbbb3?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Linux-Store/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-7fbbb3?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Linux-Store-source](https://github.com/Amariless/Linux-Store-source)**, under the MIT license: you can use it, change it and share it, as long as you keep the credit. The app icon is the "package" emoji from [Twemoji](https://github.com/jdecked/twemoji), © Twitter, Inc. and other contributors, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), widened slightly. App names, icons and screenshots shown in the store belong to their authors.

Linux Store is not affiliated with Flathub, elementary, GitHub, AppImageHub, itch.io, CurseForge or any distribution.

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
