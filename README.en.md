[简体中文](README.md) · English · [Русский](README.ru.md)

<div align="center">

<img src="assets/icon.png" width="120" alt="IslandLyrics" />

# IslandLyrics · Dynamic Island Lyrics

**A MacBook notch Dynamic Island lyrics display built exclusively for [AlgerMusic](https://github.com/algerkong/AlgerMusicPlayer) — playback, controls, and lyrics all come from AlgerMusic**

In its collapsed state it shows the album + song title / word-by-word highlighted lyrics + spectrum; hover to expand into a detail panel where you can drag the progress bar, control playback, and read a full page of scrolling lyrics.

[![Platform](https://img.shields.io/badge/macOS-13%2B-black?logo=apple)](https://www.apple.com/macos/)
[![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-arm64%20only-black?logo=apple)](https://support.apple.com/116943)
[![Swift](https://img.shields.io/badge/Swift-5.9-orange?logo=swift)](https://swift.org)
[![Build](https://img.shields.io/badge/build-SwiftPM-blue?logo=swift)](https://www.swift.org/package-manager/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

---

## ✨ Screenshots

**Collapsed state** (a thin strip hugging the notch: left = album + song title · artist ｜ center = camera area left blank ｜ right = current lyric line with word-by-word highlighting + spectrum)

<div align="center"><img src="assets/collapsed.png" width="760" alt="Collapsed state" /></div>

**Expanded state** (hover for 0.5 seconds or click to expand: large cover art, a draggable progress bar, previous / play-pause / next, and a full page of scrolling lyrics)

<div align="center"><img src="assets/expanded.png" width="760" alt="Expanded state" /></div>

---

## 🎯 Features

- 🎵 **A Dynamic Island that grows naturally out of the notch**: an IslandShape with a top edge that hugs the screen, shoulder cutouts, and a rounded bottom — not an ordinary rounded floating window; the camera exclusion zone stays empty in every state.
- 🔤 **Word-by-word / line-by-line highlighting**: with word-by-word (yrc) lyrics it uses progressive word-level highlighting, otherwise inline linear interpolation; long lyric lines scroll horizontally to follow the highlight.
- 🎚️ **Precise progress + draggable seek**: reads Howler's real playback position via CDP, and dragging the progress bar seeks instantly (millisecond-level, not an estimate).
- 🎨 **A spectrum that follows the cover's dominant color** + **customizable colors and font sizes**: four colors for song title / artist / lyrics / highlight, separate font sizes for collapsed and expanded states, and a lyric timing offset — all adjustable in Settings (a QQ Music-style color picker).
- 🪶 **Zero intrusion**: a pure menu-bar background app (nothing in the Dock) that only calls AlgerMusic's HTTP interfaces — it does **not fork or modify** AlgerMusic.
- 🚀 **Works out of the box**: if AlgerMusic isn't installed, it guides you to download it; if AlgerMusic was launched without the debug flags, it **automatically relaunches it with the flags** to enable precise progress.
- 🛠️ **No Xcode required**: a pure SwiftPM build + a hand-assembled `.app` + ad-hoc signing.

---

## 🎧 About AlgerMusic (this app's partner)

IslandLyrics is a **lyrics peripheral built exclusively for [AlgerMusic](https://github.com/algerkong/AlgerMusicPlayer) (AlgerMusicPlayer)** — it doesn't play music itself; all playback, controls, and lyrics come from AlgerMusic. So you'll need to install AlgerMusic first.

And **AlgerMusic itself is a desktop music player that's very much worth installing** 👍:

- 🎵 **Free online listening across platforms**: it aggregates NetEase Cloud Music + multi-platform source unlocking, so the vast majority of songs (including delisted and copyright-restricted ones) can be **played online for free**, with an extremely broad catalog that basically puts an end to "greyed-out songs".
- 🔌 **Custom sources supported**: you can add / extend sources yourself — flexible and powerful; if a song won't play, just add another source.
- 🖥️ **Cross-platform + open source + great-looking**: available on Windows / macOS / Linux, with a good-looking interface and a smooth experience.

> Haven't installed it yet? → **[Download AlgerMusic](https://github.com/algerkong/AlgerMusicPlayer)**. Once installed, enable Remote Control in its "Settings → App Settings → Remote Control", and IslandLyrics will be able to fetch data.

---

## 📦 Requirements

| Item | Requirement |
|---|---|
| Chip | **Apple Silicon only (M-series chips, arm64 architecture)**. ⚠️ **Macs with Intel chips are not supported** — the prebuilt version is arm64-only, so Intel Macs cannot run it (and Intel Macs don't have a notch anyway) |
| System | macOS 13 (Ventura) or later |
| Screen | A built-in MacBook notch screen works best (on non-notch screens it degrades into a strip attached to the menu bar). The multi-display MVP uses the built-in screen only |
| Dependency | Install and run **[AlgerMusic](https://github.com/algerkong/AlgerMusicPlayer)**, and **enable Remote Control** in its "Settings → App Settings → Remote Control" |

> IslandLyrics itself **does not play music**; it is a "lyrics display peripheral" for AlgerMusic — playback, controls, and lyrics all come from AlgerMusic.

---

## 🚀 Installation & Usage

### Option 1: Download the prebuilt version (Releases)

1. Go to [Releases](../../releases) and download `灵动岛歌词.app`, then drag it into "Applications".
2. **The first launch will be blocked by Gatekeeper** (see the ⚠️ bypass instructions below).
3. On launch it self-checks AlgerMusic:
   - **Not installed** → the island prompts "click here to install" and takes you to the download page.
   - **Installed but not launched with the debug port** → it automatically relaunches AlgerMusic with the flags to enable precise progress (one-time, unobtrusive).
4. In **AlgerMusic → Settings → App Settings → Remote Control**, **enable Remote Control** (it's off by default, and IslandLyrics needs it to fetch data).
5. Play a song, and the lyrics island appears on your notch.

### ⚠️ Bypassing Gatekeeper (important)

This app uses **ad-hoc signing** (no Apple notarization, because notarization requires a paid developer account). So after downloading it from the web, the first launch will make macOS pop up "**"灵动岛歌词" is damaged / Apple cannot check it for malicious software**". This is normal; pick one of two ways to bypass it:

**Method A (recommended, a few clicks)**: in "Applications", **right-click** (or Control+click) `灵动岛歌词.app` → **Open** → click "**Open**" once more in the dialog. It works normally afterwards; you only need to do this once.

**Method B (command line, one line)**:

```bash
xattr -dr com.apple.quarantine "/Applications/灵动岛歌词.app"
```

> If a plain double-click only shows "cannot be opened" with no "Open" button, use either method above. This is not a virus — it just didn't pay Apple for notarization.

### Option 2: Build from source

No Xcode needed — just the command-line Swift toolchain (`xcode-select --install`):

```bash
git clone https://github.com/2869949486/IslandLyrics.git
cd IslandLyrics
./build.sh                    # swift build -c release → 组 dist/灵动岛歌词.app → ad-hoc 签名
open "dist/灵动岛歌词.app"
pkill -x IslandLyrics          # 停止
```

Run the tests: `swift run IslandLyricsCoreTests` (an assertion-style runner with no XCTest dependency).

---

## ⚙️ Settings

Right-click the menu bar icon (`music.note.list`), or **right-click the notch strip**, to open the menu:

- Previous / Play-Pause / Next
- Lyric offset (0.5s earlier/later, applies globally)
- Show/hide the lyrics island
- **Restart AlgerMusic (precise progress)** — a one-click fix when precise seek isn't taking effect
- Appearance settings… (custom four colors + collapsed/expanded font sizes + launch at login + connection status)

---

## 🧠 How It Works

AlgerMusic exposes two localhost HTTP ports + one optional debug port, and IslandLyrics relies entirely on them:

| Source | Port | Purpose |
|---|---|---|
| Remote Control API | `31888` | `GET /api/status` gets the current song (including parsed word-by-word lyrics + translation + cover dominant color); `POST /api/{toggle-play,prev,next}` controls playback |
| NetEase Cloud lyrics API | `30488` | Lyric fallback when `currentSong.lyric` is empty (`/lyric/new` word-by-word, `/lyric` classic LRC) |
| CDP debug port | `9222` | Reads Howler's real `seek()` in the renderer process → precise progress + perfect seek (falls back to `createdAt` + local clock interpolation when unavailable) |

All ports are read from `~/Library/Application Support/AlgerMusicPlayer/config.json`, never hard-coded. See [docs/INTEGRATION.md](docs/INTEGRATION.md) for details.

> Tech stack: Swift / SwiftUI / AppKit, an `NSPanel(.nonactivatingPanel)` overlay window + a custom-drawn IslandShape; data/parsing/interpolation live in a pure-logic Core library with unit test coverage.

---

## ⚠️ Known Limitations

- **Word-level pixel alignment**: word-by-word highlight progress is computed by "character count" while rendering masks by "pixel width", so with mixed Chinese/English text the highlight boundary deviates slightly from the actual glyphs (does not affect line-by-line / pure Chinese / pure English).
- **Multi-display**: the MVP covers the built-in notch screen only; multi-display adaptation for scenarios like clamshell mode with an external display / Sidecar is not yet complete.
- **Depends on the AlgerMusic version**: tested against the AlgerMusic 5.1.0 interfaces; ports/fields may change with its versions, so they are probed at startup rather than hard-coded.
- **Remote Control must be enabled manually**: AlgerMusic's Remote Control is off by default and must be enabled in its settings (IslandLyrics cannot enable it for you, but it will guide you with illustrations).

---

## 🙏 Acknowledgements / Relationship Statement

- **[AlgerMusicPlayer](https://github.com/algerkong/AlgerMusicPlayer)** by [@algerkong](https://github.com/algerkong): this project's data source. IslandLyrics only calls the HTTP interfaces it exposes on localhost, **does not include or modify any of its code**; the two are independent and separately licensed.
- Lyric data comes from NetEase Cloud Music (proxied through AlgerMusic).

---

## 📄 License

[MIT](LICENSE) © 2026 taoxi_honey

> This project is not affiliated with AlgerMusicPlayer or NetEase Cloud Music; it is a personal-interest interoperability tool.
