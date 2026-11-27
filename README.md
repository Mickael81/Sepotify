<div align="center">
  <img src="assets/logo.svg" width="160" height="160" alt="Sepotify Logo" />
  <h1 align="center">Sepotify</h1>
  <b>High-Fidelity, Zero-Delay Music Experience for Android</b>
  <br/>
  <i>Crafted and enhanced by <a href="https://github.com/RMNO21">RMNO21</a></i>
</div>

<p align="center">
  <a href="https://github.com/RMNO21/Sepotify/releases/latest"><img src="https://img.shields.io/github/v/release/RMNO21/Sepotify?style=for-the-badge&color=1DB954&logo=android&logoColor=white" alt="Latest Release" /></a>
  <a href="https://github.com/RMNO21/Sepotify/stargazers"><img src="https://img.shields.io/github/stars/RMNO21/Sepotify?style=for-the-badge&color=24292e" alt="Stars" /></a>
  <img src="https://img.shields.io/badge/Platform-Android%208.0%2B-brightgreen?style=for-the-badge&logo=android" alt="Platform" />
  <img src="https://img.shields.io/badge/Audio-FLAC%20%7C%20Lossless-purple?style=for-the-badge" alt="HiFi Audio" />
  <img src="https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://github.com/RMNO21/Sepotify/releases/latest">
    <img src="https://img.shields.io/badge/⬇️_DOWNLOAD_LATEST_APK-v2.1.3-1DB954?style=for-the-badge&labelColor=000000" height="42" alt="Download Latest APK" />
  </a>
</p>

---

## 🖼️ Screenshots

| Home | Player | Library | Settings |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshot-home.png" alt="Sepotify Home Screen" width="180" /> | <img src="assets/screenshot-player.png" alt="Sepotify Player Interface" width="180" /> | <img src="assets/screenshot-library.png" alt="Sepotify Library View" width="180" /> | <img src="assets/screenshot-settings.png" alt="Sepotify Settings Screen" width="180" /> |

> Note: Update the screenshot file names above to match the images stored in the `assets/` folder before opening a pull request.

---

## ✨ Features & Enhancements

- ⚡ **Zero-Delay Offline Playback**: Downloaded audio files load and play directly from local storage with instant startup and offline access to cached library, playlist, and home feed data.
- 📥 **One-Tap Downloads & Storage Manager**: Download entire playlists from your Library or Playlist view, spot offline status badges, check storage details under **Settings > Downloads & Storage**, and export tracks to `Music/sepotify`.
- 💎 **Audiophile Quality & Smart Matching**: Enjoy Deezer HiFi (FLAC), lossless streaming, and high-bitrate YouTube Music streams, backed by matching logic that filters remaster/radio-edit noise and falls back cleanly.
- 🎵 **Playlists, Lyrics & Playback Controls**: Browse and manage synced playlists, view full-screen real-time lyrics, use radio/autoplay, adjust crossfade and equalizer settings, and import local audio files.
- 🎨 **Neon Emerald Identity & Localization**: Features custom circular soundwave branding with an animated splash screen and externalized UI strings in `strings.xml` (including French `fr` support).

---

## 🌍 Contributing & Localization

Contributions, issue reports, and translations are welcome. Please review [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

- **Translations**: UI strings are stored in `app/src/main/res/values/strings.xml`, and localized translations live under `app/src/main/res/values-<lang>/strings.xml` (such as `values-fr/strings.xml`).

---

## 🛠️ Building the APK

### Prerequisites
- **Java 17 JDK** (e.g. Eclipse Temurin 17 / OpenJDK 17)
- **Android SDK** (API level 34, Build-Tools 34.0.0)

### Build Commands

Assemble the debug APK:
```bash
./gradlew assembleDebug
```
Output path:
```text
app/build/outputs/apk/debug/app-debug.apk
```

Assemble the release APK:
```bash
./gradlew assembleRelease
```
Output path:
```text
app/build/outputs/apk/release/app-release.apk
```

---

## ⭐ Support the Project

If you find **Sepotify** useful, please consider giving it a **Star** ⭐!  
Your support helps more people discover this project and motivates continuous development.

---

## 👨‍💻 Credits & Attribution

- **Sepotify Core Enhancement & Maintenance**: [@RMNO21](https://github.com/RMNO21)
- Built on top of [Meld](https://github.com/), [Neptune](https://github.com/navneet851/spotify-clone-jetpack-compose), [Spotui](https://github.com/Spotui/Spotui), [SpotiFLAC](https://github.com/spotbye/SpotiFLAC), and [SimpMusic](https://github.com/maxrave-dev/SimpMusic).

---

## ⚖️ Disclaimer

This project is for educational and personal use only. Spotify is a registered trademark of Spotify AB.
