<div align="center">

# Echro Music

**A fast, native, cross-platform music player crafted in Rust & egui — with Liquid Glass visuals, adaptive album-art aurora backgrounds, synchronized lyrics, music videos, and zero-copy-paste encrypted PC ↔ phone linking.**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-9N553GNVLMSB-0078D4?style=for-the-badge&logo=windows)](https://apps.microsoft.com/detail/9N553GNVLMSB)
[![Android Release](https://img.shields.io/badge/Android-v1.0.0%20(arm64)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](releases/android/)
[![Sponsor via PayPal](https://img.shields.io/badge/Sponsor-PayPal.me-00457C?style=for-the-badge&logo=paypal)](https://paypal.me/TanmoyMajumder27)
[![Built with Rust](https://img.shields.io/badge/Engine-Rust%20%2B%20egui-DEA584?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)

> *Official **downloads, screenshots & documentation repository** — compiled app packages (`.apk`, `.exe`, `.msi`) only. No source code is stored here.*

</div>

---

## ✨ Features

| Feature | Description |
|---|---|
| **Native Rust Audio Engine** | Low-latency playback with equalizer, smooth seeking, offline caching, and synced lyrics |
| **Apple-Inspired Liquid Glass** | Translucent frosted surfaces with live shifting album-art aurora in **Light** and **Dark** themes |
| **Windows & Android Adaptive UI** | Full desktop sidebar & mini-player on **Windows**; bottom navigation capsule, vinyl spin Now Playing, & smooth carousels on **Android** |
| **Encrypted PC ↔ Phone Link** | Transfer YouTube Music & Spotify sessions over local Wi-Fi with a single-use **6-digit PIN** (**HKDF-SHA256 + ChaCha20-Poly1305**) |
| **Hardware-Backed Privacy** | Credentials encrypted in **Windows Credential Manager** & **Android Keystore (AES-256-GCM)** — zero plaintext storage |
| **Spotify Playlist Import** | Browse and import playlists & liked songs into YouTube Music, with optional official **OAuth 2.0 PKCE** |

---

## 📥 Downloads (`v1.0.0`)

| Platform | Download | Details |
|---|---|---|
| **Windows (Microsoft Store)** | [**Get it on Microsoft Store →**](https://apps.microsoft.com/detail/9N553GNVLMSB) | Store ID: `9N553GNVLMSB` (recommended) |
| **Windows (Direct Installer)** | [`releases/windows/`](releases/windows/) | `.exe` / `.msi` / `.msix` release assets |
| **Android (`arm64-v8a`)** | [`echro-music-v1.0.0-arm64-v8a.apk`](releases/android/echro-music-v1.0.0-arm64-v8a.apk) | Signed release APK — R8 minified & resource-shrunk |

---

## 📸 Screenshots

### Windows Desktop

| Home | Explore |
| :---: | :---: |
| ![Echro PC Home](screenshots/pc/01-home.png) | ![Echro PC Explore](screenshots/pc/02-explore.png) |

| History | Library |
| :---: | :---: |
| ![Echro PC History](screenshots/pc/03-history.png) | ![Echro PC Library](screenshots/pc/04-library.png) |

| Spotify | Settings |
| :---: | :---: |
| ![Echro PC Spotify](screenshots/pc/05-spotify.png) | ![Echro PC Settings](screenshots/pc/06-settings.png) |

| Synchronized Lyrics |
| :---: |
| ![Echro PC Lyrics](screenshots/pc/07-lyrics.png) |

### Android Mobile

<p align="center">
  <img src="screenshots/android/echro-mobile-1.jpg" width="30%" alt="Echro Mobile 1" />
  <img src="screenshots/android/echro-mobile-2.jpg" width="30%" alt="Echro Mobile 2" />
  <img src="screenshots/android/echro-mobile-3.jpg" width="30%" alt="Echro Mobile 3" />
</p>
<p align="center">
  <img src="screenshots/android/echro-mobile-4.jpg" width="30%" alt="Echro Mobile 4" />
  <img src="screenshots/android/echro-mobile-5.jpg" width="30%" alt="Echro Mobile 5" />
  <img src="screenshots/android/echro-mobile-6.jpg" width="30%" alt="Echro Mobile 6" />
</p>

---

## 💖 Support & Sponsorship

If you enjoy **Echro Music**, consider supporting its development:

- **PayPal:** [**paypal.me/TanmoyMajumder27**](https://paypal.me/TanmoyMajumder27)

> ### 🌍 Open-Source Commitment
> If **Echro Music** grows widely, goes viral, and receives strong sponsorship or crowdfunding support from the community, **the full source code will be released openly to everyone.**

---

## 🤝 Contributing

Found a bug, want to suggest a feature, or test upcoming releases? See [CONTRIBUTING.md](CONTRIBUTING.md).
