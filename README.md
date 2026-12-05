# 🌊 ZE: My Wave

**A music player with a living soul.**
Meet **Wavey** — a tiny character who listens to your music with you, reads the lyrics and sings along with emotions, line by line.

[![Download APK](https://img.shields.io/badge/Download-APK%20v13-3e6fd4?style=for-the-badge&logo=android&logoColor=white)](../../releases/latest)
[![Try in browser](https://img.shields.io/badge/Try-in%20browser-f0a23c?style=for-the-badge&logo=googlechrome&logoColor=white)](https://YOUR-USERNAME.github.io/ZE-My-Wave/)
![License](https://img.shields.io/badge/license-MIT-8a8a8a?style=for-the-badge)

<img src="docs/screenshots/home-glass.webp" width="22%" alt="Home screen, Liquid Glass style">
<img src="docs/screenshots/wave-reaction.webp" width="22%" alt="Wave Reaction panel">
<img src="docs/screenshots/ze-flow.webp" width="22%" alt="ZE FLOW screen">
<img src="docs/screenshots/home-material3.webp" width="22%" alt="Home screen, Material 3 style">

</div>

---

## ✨ Features

### 🫧 Wavey — Wave Reaction
- **49 emotions** — joy, nostalgia, starry eyes, happy tears, cozy, freedom and many more, each with its own hand-drawn details.
- **Sings along to your songs.** When lyrics are available, Wavey switches emotions line by line, picking from the whole emotion set based on the meaning of each line.
- **Reacts to the music itself** — energy, tempo and mood of the track.
- **16 outfits** — Headphones, DJ, Neko, Bunny, Wizard, Space, Winter, Cowboy and more.
- Drag Wavey around with your finger, tap to play, let it act on its own.
- **Video mode** — play videos and Wavey reacts to their lyrics.

### 🎚 ZE FLOW — smart transitions
- **Track analysis**: BPM, beats, energy curve, key detection, intro/outro detection.
- **Smart crossfade modes**: Smooth, Beat Match (tempo sync + bass swap), Energy Match and Cinematic.
- **Flow modes**: Smooth Flow, Energy Flow, Dream Flow, DJ Flow.
- **Flow Journey** — builds an energy path through your queue.
- Visuals stay in sync with the transition.

### 🎨 Two design styles
| Liquid Glass | Material 3 Expressive |
|---|---|
| Real-time GPU glass with refraction, lens, chromatic dispersion and specular highlights | Tonal palettes generated from the current music colors (Material You-style dynamic color) |
| 6 presets + 8 sliders (frost, refraction, highlights, rim, tint…) | 7 color schemes, 3 contrast levels, theme, corner shapes |
| iOS-style glass switches and sliders that turn into a lens when touched | Play button shapes incl. the M3 "cookie", ripple, spring animations |
| Spring physics: buttons stretch and follow your finger | Compact density, surface transparency |

### 🎵 Player
- Plays local audio files from your phone. Your library is **saved between launches**.
- Delete individual tracks, shuffle, repeat, queue.
- **Synced lyrics**: `.lrc` files next to your tracks are picked up automatically; otherwise lyrics are searched online.
- Animated ZE Wave visualization that follows the music mood.
- Battery-friendly: auto optimization mode for low-memory phones.

## 📲 Install

**Android:** download the latest `.apk` from [**Releases**](../../releases/latest) and open it.
Android may ask you to allow installing apps from this source.

**Browser:** open the [web version](https://YOUR-USERNAME.github.io/ZE-My-Wave/) — it's a single HTML file, nothing to install. Best in Chrome.

## 🔒 Privacy
Your music never leaves your device. The only network requests are lyrics lookups by track title
(to [LRCLIB](https://lrclib.net) and [lyrics.ovh](https://lyrics.ovh)). No accounts, no analytics, no ads.

## 🛠 Tech
- One self-contained `index.html` — vanilla JavaScript, no frameworks, no build step.
- **Web Audio API** — analysis, dual-deck crossfade engine, filters.
- **WebGL** — liquid glass shader and visualization; **Canvas 2D** — Wavey.
- **IndexedDB** — persistent library.
- Wrapped into an Android APK with an HTML-to-APK WebView wrapper.

## 🌍 Language
The interface is currently in **Russian** 🇷🇺. English UI is planned.

## 📝 Changelog
See [CHANGELOG.md](CHANGELOG.md).

## 📄 License
[MIT](LICENSE) © 2026 Zevvvy

<div align="center"><sub>Made with 💙 by <b>Zevvvy</b></sub></div> 
