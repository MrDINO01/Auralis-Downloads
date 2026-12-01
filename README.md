<div align="center">

<img src="https://raw.githubusercontent.com/MrDINO01/Auralis-Downloads/main/banner.png" alt="Auralis" width="100%">

# Auralis

**Native YouTube Music for the desktop.** Rust, `egui`, `rodio`. No Electron, no embedded browser player.

<a href="https://github.com/MrDINO01/Auralis-Downloads/releases/latest"><img src="https://img.shields.io/github/v/release/MrDINO01/Auralis-Downloads?style=flat-square&color=a855f7&labelColor=0d1117" alt="Latest release"></a>
<a href="https://github.com/MrDINO01/Auralis-Downloads/releases"><img src="https://img.shields.io/github/downloads/MrDINO01/Auralis-Downloads/total?style=flat-square&color=a855f7&labelColor=0d1117" alt="Downloads"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-333?style=flat-square&labelColor=0d1117" alt="Platforms">

<a href="https://github.com/MrDINO01/Auralis-Downloads/releases/latest"><b>Download</b></a>

</div>

---

## What it is

Auralis is a desktop music client for YouTube Music, written as a native Rust application. The interface is drawn by `egui` and rendered by the GPU; audio is decoded and played by `symphonia` and `rodio`. There is no Chromium, no Node runtime and no web player underneath — the app starts in under a second, idles at a few dozen megabytes and plays lossless files as happily as it streams.

Sign in with a Google account to reach your library, likes, playlists and personalised home feed. Sign-ins happen in an isolated WebView and the session goes into the OS keychain.

## Features

| | |
| :-- | :-- |
| **Playback** | Gapless queue, crossfade, volume normalisation, 10-band EQ, playback speed, sleep timer. |
| **Audio** | Opus and AAC up to 256 kbps from YouTube Music, FLAC from lossless sources, and Dolby Atmos from hi-res addon servers. |
| **Lyrics** | Word-by-word karaoke timing, romanisation and translation on their own rows, per-song offset, plain-text fallback. |
| **Now playing** | Full-screen overlay, art-driven animated backdrop, comments, up-next, artist panels. |
| **Library** | Liked songs, history, uploads, playlists, downloads and a local transfer page for moving a library in. |
| **Listen Together** | Host or join a room; the relay keeps the queue and the playhead and every device follows. |
| **Discovery** | Mood and genre tiles, artist radios, recommendations built from what you actually play. |
| **Desktop** | Tray icon with transport controls, media keys, Discord Rich Presence, Last.fm scrobbling, launch at login. |
| **Themes** | 26 built-in looks, each a full re-skin of lyrics, backdrop, cover, player bar and fonts, plus a light mode. |
| **Platforms** | Windows 10/11 (x64 and ARM64), macOS 11+ (Apple silicon and Intel), Linux x86_64. |

## Download

**[Latest release →](https://github.com/MrDINO01/Auralis-Downloads/releases/latest)**

| Platform | Download | Notes |
| :-- | :-- | :-- |
| **Windows** x64 | `auralis-setup-<version>.exe` | Installer |
| **Windows** x64 | `auralis-portable-<version>.zip` | Portable, extract and run |
| **Windows** ARM64 | `auralis-setup-<version>-arm64.exe` · `auralis-portable-<version>-arm64.zip` | Installer and portable |
| **macOS** Apple silicon | `auralis-setup-<version>-macos-aarch64.dmg` | Disk image |
| **macOS** Intel | `auralis-setup-<version>-macos-x86_64.dmg` | Disk image |
| **Linux** x86_64 | `auralis-<version>-linux-x86_64.tar.gz` | `install.sh` installer |
| **Linux** x86_64 | `auralis-portable-<version>-linux-x86_64.tar.gz` | Portable |
| **Debian / Ubuntu** | `auralis_<version>_amd64.deb` | Package |
| **Arch** | `auralis-<version>-1-x86_64.pkg.tar.zst` | Package |

### Windows

Run the installer, or extract the portable zip and start **`auralis.exe`**. Builds are unsigned, so SmartScreen may warn: choose **More info → Run anyway**.

### macOS

Open the disk image and drag **Auralis** to Applications. The app is not notarised yet, so the first launch needs a right-click → **Open**, or:

```sh
xattr -dr com.apple.quarantine /Applications/auralis.app
```

### Linux

The tarball carries an installer that needs no root:

```sh
tar -xzf auralis-<version>-linux-x86_64.tar.gz
cd auralis-<version>-linux-x86_64
./install.sh
```

It installs into `~/.local/lib/auralis`, adds an `auralis` command and an app-menu entry, and pulls in WebKitGTK or GTK if they are missing. For Debian and Ubuntu there is the `.deb`; for Arch, install the package with `sudo pacman -U`.

## Requirements

- Windows 10/11, macOS 11 or later, or a Linux desktop with GTK 3 and WebKitGTK 4.1
- WebView2 on Windows (already present on most installs) for sign-ins
- App data lives in `%APPDATA%\auralis`, `~/Library/Application Support/auralis` or `~/.local/share/auralis`

Auralis installs side by side with everything else and never touches another app's data, credentials or link registrations.

## Licence

Auralis is free software. The binaries on the [releases page](https://github.com/MrDINO01/Auralis-Downloads/releases) are the official builds, and the licence terms travel with each one.
