<p align="center">
  <img src="docs/images/banner-en.png" alt="Shibuya Library — TP pack library for Uni" width="100%">
</p>

<p align="center"><b>English</b> · <a href="README.md">Русский</a></p>

<p align="center">
  <a href="https://github.com/shibuyakyo/shibuya-library-app/releases/latest"><img src="https://img.shields.io/github/v/release/shibuyakyo/shibuya-library-app?label=release&color=8c40dd" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0b6bcb" alt="Windows 10 | 11">
  <a href="https://discord.gg/xD5GGjC57c"><img src="https://img.shields.io/badge/Discord-community-5865f2?logo=discord&logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <b>Shibuya Library</b> is a TP pack library for Uni. Keep packs from any author in one place,<br>
  find the route you need in seconds and put it into Uni with one click.
</p>

<p align="center">
  <a href="https://github.com/shibuyakyo/shibuya-library-app/releases/latest"><b>⬇ Download for Windows</b></a><br>
  <sub>Windows 10 and 11</sub>
</p>

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/en-pack.png" alt="Pack screen">
      <h3>All your packs in one place</h3>
      Add a ZIP or a folder from any author — with a button or just drop it on the window. Folder and route names stay exactly as the author made them, however deep the folders go.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/en-icons.png" alt="Picking a route icon">
      <h3>Route icons</h3>
      Chests, oculi, seelies, time trials, puzzles, shrines — the icon is picked from the folder name. Wrong guess? Click the icon and choose another.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/en-search.png" alt="Search across all packs">
      <h3>Search and favorites</h3>
      Searches every pack at once, even deep inside nested folders. Star a route to keep it in Favorites.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/en-region.png" alt="Region screen">
      <h3>Regions</h3>
      Routes from all your packs, sorted by game region — from Mondstadt to Nod-Krai and Snezhnaya.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/en-panel.png" alt="Route panel">
      <h3>Use — and it’s in Uni</h3>
      The route goes into Uni as <code>waypoints.json</code>. The previous file is kept — changed your mind? Press <b>Undo</b>. The bottom bar always shows what is in Uni right now.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/en-theme.png" alt="Appearance">
      <h3>Make it yours</h3>
      11 themes, light and dark, a colour and symbol for each pack, region particles and your own background picture.
    </td>
  </tr>
</table>

## Install

1. Download `ShibuyaLibrary-Setup-<version>.exe` from [Releases](https://github.com/shibuyakyo/shibuya-library-app/releases/latest).
2. Run it. If Windows says “Windows protected your PC”, click **More info** (1) → **Run anyway** (2). It appears because the installer has no paid code-signing certificate.
3. The launcher finds your Uni folder by itself (usually `C:\uni`). If it doesn’t, pick it with the folder button at the top of the window.

<p align="center">
  <img src="docs/images/smartscreen.png" alt="Windows SmartScreen: More info, then Run anyway" width="720">
</p>

## How to use

1. **Add a pack** — a ZIP or a folder.
2. **Open the pack** and pick a route.
3. **Press Use** — the route is in Uni.

## Updates

On start the launcher checks for a new version, downloads it and offers to restart. Nothing to look for or download by hand.

## FAQ

<details>
<summary><b>Does the launcher change my pack files?</b></summary>
<br>
No. Packs are copied into the launcher’s own folder; your original files stay as they are.
</details>

<details>
<summary><b>Where are packs stored?</b></summary>
<br>
In <code>%APPDATA%\Shibuya Library\packs</code>. You can move the library to another folder or drive in Settings (gear → <i>More settings</i>).
</details>

<details>
<summary><b>I used the wrong route — what now?</b></summary>
<br>
Press <b>Undo</b> right after Use, or open the Uni folder button at the top and choose <i>Undo the last installation</i>. The previous <code>waypoints.json</code> comes back.
</details>

<details>
<summary><b>Where do I report a bug or ask a question?</b></summary>
<br>
In our <a href="https://discord.gg/xD5GGjC57c">Discord</a>.
</details>

## License

All rights reserved. Shibuya Library is free for personal use. You may share it: a link to this page, or the unmodified installer with credit to the author (shibuyakyo) and a link here. You may not copy or modify the app or claim it as your own. See [LICENSE](LICENSE).

The latest version is always on the [Releases](https://github.com/shibuyakyo/shibuya-library-app/releases/latest) page.

---

<sub>Shibuya Library is a fan project, not affiliated with HoYoverse.</sub>
