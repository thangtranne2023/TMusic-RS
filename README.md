<div align="center">

<img src="https://raw.githubusercontent.com/thangtranne2023/sourcetmusic/main/assets/icon/icon.png" alt="TMusic" width="110">

# TMusic

**YouTube Music, rebuilt as a fast native app.**<br>
Windows · macOS · Android. No browser inside, no bloat.

<p>
  <a href="https://github.com/thangtranne2023/TMusic-RS/releases/latest"><img src="https://img.shields.io/github/v/release/thangtranne2023/TMusic-RS?style=for-the-badge&color=ff4e45&label=latest" alt="Latest release"></a>
  <a href="https://github.com/thangtranne2023/TMusic-RS/releases"><img src="https://img.shields.io/github/downloads/thangtranne2023/TMusic-RS/total?style=for-the-badge&color=ff4e45" alt="Downloads"></a>
  <a href="https://github.com/thangtranne2023/TMusic-RS/stargazers"><img src="https://img.shields.io/github/stars/thangtranne2023/TMusic-RS?style=for-the-badge&color=333" alt="Stars"></a>
</p>

<p>
  <a href="https://github.com/thangtranne2023/TMusic-RS/releases/latest/download/TMusic.exe"><img src="https://img.shields.io/badge/Download%20for-Windows-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Download for Windows"></a>
  <a href="https://github.com/thangtranne2023/TMusic-RS/releases/latest/download/TMusic.dmg"><img src="https://img.shields.io/badge/Download%20for-macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS"></a>
  <a href="https://github.com/thangtranne2023/TMusic-RS/releases/latest/download/TMusic.apk"><img src="https://img.shields.io/badge/Download%20for-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download for Android"></a>
</p>

<sub>One <code>.dmg</code> for both Intel and Apple silicon Macs</sub>

</div>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/thangtranne2023/sourcetmusic/main/docs/readme/v2/hero.jpg" alt="TMusic playing a song with synced lyrics" width="100%">
</p>

---

## Why TMusic

Most YouTube Music desktop apps are the website running in a hidden browser. TMusic draws everything itself, so it opens fast, stays light and leaves your memory for everything else.

| | **TMusic** | YouTube Music in Chrome | Pear Desktop |
| --- | :---: | :---: | :---: |
| Memory while playing | **~130 MB** | 496 MB | 638 MB |
| Windows download | **11 MB** | n/a | 107 MB |
| Installed size | **36 MB** | n/a | 397 MB |
| Runs a web browser inside | **No** | Yes | Yes |

<sub>Measured on the Windows desktop version with a song playing, same PC.</sub>

## Features

<table>
<tr>
<td width="50%" valign="top">

### 🎧 Listening
- Your feed, mixes, charts and search
- Library, liked songs, playlists, history
- Queue, shuffle, repeat, autoplay
- Gapless playback and crossfade
- Sleep timer and A-B repeat

</td>
<td width="50%" valign="top">

### 🎚️ Sound
- 10-band equalizer with presets
- Volume normalization
- Playback speed and transpose
- Opus up to ~256 kbps with Premium
- Skips talking and sponsor breaks in music videos

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎤 Lyrics and looks
- Word-by-word karaoke lyrics
- Translations and romanization
- Animated album-art background
- Light and dark themes, custom accent color

</td>
<td width="50%" valign="top">

### 🔗 Everything connected
- Download songs as tagged files
- Listen together with friends
- Spotify playlist transfer
- Last.fm, ListenBrainz, Discord
- System media controls and background playback

</td>
</tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/thangtranne2023/sourcetmusic/main/docs/readme/v2/themes-grid.jpg" alt="TMusic themes" width="100%">
</p>

## Install

| | Platform | File | Requires |
| :---: | --- | --- | --- |
| 🪟 | **Windows** | [`TMusic.exe`](https://github.com/thangtranne2023/TMusic-RS/releases/latest/download/TMusic.exe) | Windows 10 or later |
| 🍎 | **macOS** | [`TMusic.dmg`](https://github.com/thangtranne2023/TMusic-RS/releases/latest/download/TMusic.dmg) | macOS 11 or later, Intel or Apple silicon |
| 🤖 | **Android** | [`TMusic.apk`](https://github.com/thangtranne2023/TMusic-RS/releases/latest/download/TMusic.apk) | Android 8.0 or later |

<details>
<summary><b>🪟 Windows</b></summary>

1. Download **TMusic.exe** and run it.
2. If SmartScreen shows a warning, click **More info**, then **Run anyway**.

</details>

<details>
<summary><b>🍎 macOS</b></summary>

1. Download **TMusic.dmg**, open it and drag **TMusic** into **Applications**.
2. The app isn't notarized. The first time, right-click it and choose **Open**, or run:

```sh
xattr -dr com.apple.quarantine /Applications/TMusic.app
```

</details>

<details>
<summary><b>🤖 Android</b></summary>

1. Download **TMusic.apk** on your phone.
2. Open it and, if asked, allow your browser or file manager to **install unknown apps**.
3. Tap **Install**, then allow notifications so playback controls appear on the lock screen.

</details>

## Quick start

1. Open TMusic. Browsing and search work right away.
2. Go to **Settings › Account › Sign in with Google** to unlock your feed, library and likes.
3. Search a song, press play, and open **Now playing** for lyrics.

## FAQ

<details>
<summary><b>Does TMusic update itself?</b></summary>

It checks this repository for new releases and tells you when one is ready. You can also download the latest file from the Install table and install it over the old version.

</details>

<details>
<summary><b>Do I need YouTube Premium?</b></summary>

No. Premium gives the highest audio quality, but everything else works without it.

</details>

<details>
<summary><b>Does TMusic collect my data?</b></summary>

No. TMusic talks only to the services it needs to play music, fetch lyrics and sign you in.

</details>

<details>
<summary><b>The Android app won't install</b></summary>

Allow **Install unknown apps** for the app you opened the APK with, and make sure you're on Android 8.0 or later.

</details>

## Support

Found a bug or have an idea? [Open an issue](https://github.com/thangtranne2023/TMusic-RS/issues/new) and include your platform, TMusic version (**Settings › About**) and the steps to reproduce.

## Disclaimer

TMusic is an unofficial client and isn't affiliated with YouTube or Google. Changes to YouTube Music or other third-party services can affect playback, sign-in or lyrics.

<br>

<div align="center">

⭐ If you enjoy TMusic, give the repo a star.

</div>
