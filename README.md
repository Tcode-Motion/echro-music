<div align="center">

<img src="assets/echro-logo.png" width="116" height="116" alt="Echro Music Logo" />

# Echro Music

### Native Pure-Rust Music Player for Windows & Android

**Blazing-fast • Liquid Glass UI • Synchronized Lyrics • Music Videos • Zero Bloat**

<p>
  <a href="https://apps.microsoft.com/detail/9N553GNVLMSB">
    <img src="https://img.shields.io/badge/Microsoft%20Store-Download%20for%20Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download on Microsoft Store" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/raw/main/releases/android/echro-music-v1.0.0-arm64-v8a.apk">
    <img src="https://img.shields.io/badge/Android%20APK-v1.0.0%20(14.5%20MB)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/releases">
    <img src="https://img.shields.io/badge/Releases-All%20Versions-181717?style=for-the-badge&logo=github&logoColor=white" alt="All Releases" />
  </a>
</p>

<p>
  <a href="https://paypal.me/TanmoyMajumder27">
    <img src="https://img.shields.io/badge/Sponsor-PayPal.me-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Sponsor on PayPal" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/issues/new?labels=bug">
    <img src="https://img.shields.io/badge/Issues-Report%20a%20Bug-E53935?style=for-the-badge&logo=github&logoColor=white" alt="Report a Bug" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/issues/new?labels=enhancement">
    <img src="https://img.shields.io/badge/Ideas-Request%20a%20Feature-7C3AED?style=for-the-badge&logo=sparkles&logoColor=white" alt="Request a Feature" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/stargazers">
    <img src="https://img.shields.io/github/stars/Tcode-Motion/echro-music?style=for-the-badge&color=F59E0B&label=Star%20Repo" alt="Star Repository" />
  </a>
</p>

<sub>
  <strong>Official Releases & Downloads Repository</strong> — compiled app packages (<code>.apk</code>, <code>.exe</code>, <code>.msi</code>), documentation &amp; screenshots only.<br />
  No application source code is stored in this repository.
</sub>

</div>

---

## ⚡ Why Choose Echro Music?

Most modern music apps wrap an entire Chrome browser (Electron / WebView) just to play audio — eating hundreds of megabytes of RAM and draining battery. **Echro Music is engineered in pure Rust with a native GPU-accelerated UI.**

- 🚀 **Pure Rust Engine — Zero Electron Bloat:** Native machine code delivers instant startup, rock-solid decoding, and silky-smooth scrolling even on modest phones and laptops.
- 🪶 **Tiny Footprint:** The signed **Android Release APK is just `14.55 MB`** (R8 minified & resource-shrunk) — a fraction of typical streaming apps.
- 🧊 **True Liquid Glass & Living Aurora:** Translucent dual-Kawase frosted glass surfaces refract a live shifting album-art aurora in both **Light** and **Dark** themes.
- 🔒 **Hardware-Backed Privacy:** Tokens and sessions stay strictly on your device — encrypted with **Windows Credential Manager** and **Android Keystore (AES-256-GCM)**. Zero plaintext storage, zero tracking, zero ads injected by Echro.
- 🔗 **Encrypted PC ↔ Phone Linking:** Move your signed-in YouTube Music & Spotify sessions from your Windows PC to your Android phone over local Wi-Fi with a single-use **6-digit PIN** (**HKDF-SHA256 + ChaCha20-Poly1305 AEAD**) — no cloud relay, no copy-pasting.
- 🎵 **One Engine Across Platforms:** The exact same Rust audio engine, queue, EQ, lyrics engine, and design language powers both **Windows** and **Android**.

---

## 🧾 Technical Specifications

| Specification | Details |
|---|---|
| **Core Engine** | Pure **Rust** (`edition = "2024"`) |
| **UI Framework** | Native GPU-accelerated **egui / eframe** (`glow` OpenGL ES / OpenGL) |
| **Visual Effects** | Real-time Dual-Kawase **Liquid Glass** & live **Kawarp** aurora shader |
| **Audio Pipeline** | Native decoding via **rodio + Symphonia** (AAC, FLAC, MP3, Opus, ALAC, WAV), custom EQ & smooth seeking |
| **Video Playback** | Hardware-accelerated **MediaCodec** (Android) & native H.264 decoding (Windows) |
| **Local Security** | **Android Keystore (AES-256-GCM)** & **Windows Credential Manager** — zero plaintext fallback |
| **PC ↔ Phone Sync** | Local Wi-Fi mDNS discovery (`_echro-link._tcp.local.`) + **HKDF-SHA256 + ChaCha20-Poly1305** |
| **Android Build** | `arm64-v8a` • Min SDK 26 (Android 8.0+) • Target SDK 35 • Signed **R8 Release APK (`14.55 MB`)** |
| **Windows Distribution** | **Microsoft Store** (`9N553GNVLMSB`) & release `.exe` / `.msi` / `.msix` installers |
| **Music Ecosystem** | YouTube Music playback/library, Spotify playlist importer, optional OAuth 2.0 PKCE |

---

## 📥 Downloads (`v1.0.0`)

<div align="center">

| Platform | Package | Size / ID | Action |
| :--- | :--- | :--- | :---: |
| **Windows 10 / 11** | Microsoft Store App | ID: `9N553GNVLMSB` | [![Get on Microsoft Store](https://img.shields.io/badge/Get%20It-Microsoft%20Store-0078D4?style=flat-square&logo=windows)](https://apps.microsoft.com/detail/9N553GNVLMSB) |
| **Windows 10 / 11** | Direct Installer (`.exe` / `.msi`) | Coming to Releases | [![Windows Releases](https://img.shields.io/badge/Browse-releases%2Fwindows-444444?style=flat-square&logo=windows)](releases/windows/) |
| **Android (8.0+, `arm64-v8a`)** | Signed Release APK | **`14.55 MB`** | [![Download APK](https://img.shields.io/badge/Download-v1.0.0%20APK-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/Tcode-Motion/echro-music/raw/main/releases/android/echro-music-v1.0.0-arm64-v8a.apk) |

</div>

### Quick Install

- **Windows:** Click **Microsoft Store** above and install directly — automatic updates included.
- **Android:** Download `echro-music-v1.0.0-arm64-v8a.apk`, open it on your phone, allow *Install unknown apps* if prompted, and enjoy!

---

## 📸 Screenshots

### Windows Desktop

| 🏠 Home | 🧭 Explore |
| :---: | :---: |
| <img src="screenshots/pc/01-home.png" alt="Echro Desktop Home" width="100%" /> | <img src="screenshots/pc/02-explore.png" alt="Echro Desktop Explore" width="100%" /> |

| 🕒 History | 📚 Library |
| :---: | :---: |
| <img src="screenshots/pc/03-history.png" alt="Echro Desktop History" width="100%" /> | <img src="screenshots/pc/04-library.png" alt="Echro Desktop Library" width="100%" /> |

| 💚 Spotify Import | ⚙️ Settings |
| :---: | :---: |
| <img src="screenshots/pc/05-spotify.png" alt="Echro Desktop Spotify" width="100%" /> | <img src="screenshots/pc/06-settings.png" alt="Echro Desktop Settings" width="100%" /> |

| 🎤 Synchronized Lyrics |
| :---: |
| <img src="screenshots/pc/07-lyrics.png" alt="Echro Desktop Synchronized Lyrics" width="85%" /> |

---

### Android Mobile

<p align="center">
  <img src="screenshots/android/echro-mobile-1.jpg" width="31%" alt="Echro Android Screenshot 1" />
  &nbsp;
  <img src="screenshots/android/echro-mobile-2.jpg" width="31%" alt="Echro Android Screenshot 2" />
  &nbsp;
  <img src="screenshots/android/echro-mobile-3.jpg" width="31%" alt="Echro Android Screenshot 3" />
</p>
<p align="center">
  <img src="screenshots/android/echro-mobile-4.jpg" width="31%" alt="Echro Android Screenshot 4" />
  &nbsp;
  <img src="screenshots/android/echro-mobile-5.jpg" width="31%" alt="Echro Android Screenshot 5" />
  &nbsp;
  <img src="screenshots/android/echro-mobile-6.jpg" width="31%" alt="Echro Android Screenshot 6" />
</p>

---

## 💖 Support & Open-Source Goal

<div align="center">

**Love Echro Music?** Support independent Rust development and help bring even more platforms (Linux, macOS, iOS) to life!

<p>
  <a href="https://paypal.me/TanmoyMajumder27">
    <img src="https://img.shields.io/badge/Donate%20with%20PayPal-paypal.me%2FTanmoyMajumder27-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/stargazers">
    <img src="https://img.shields.io/badge/Star%20on%20GitHub-Show%20Support-F59E0B?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" />
  </a>
  <a href="CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/Contribute-Read%20Guide-10B981?style=for-the-badge&logo=gitbook&logoColor=white" alt="Contributing Guide" />
  </a>
</p>

</div>

> ### 🌍 Open-Source Commitment
> If **Echro Music** grows widely, goes viral, and receives strong sponsorship or crowdfunding support from the community, **the full source code will be released openly to everyone.**

---

<div align="center">
  <sub>Built with ❤️ in Rust • <a href="CONTRIBUTING.md">Contributing</a> • <a href="https://github.com/Tcode-Motion/echro-music/issues">Issues</a> • <a href="https://paypal.me/TanmoyMajumder27">Sponsor</a></sub>
</div>
