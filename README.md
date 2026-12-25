<div align="center">

<img src="assets/echro-logo.png" width="128" height="128" alt="Echro Music logo" />

# Echro Music

### A native pure-Rust music player for Windows and Android

<br />

<a href="https://apps.microsoft.com/detail/9N553GNVLMSB"><img src="https://img.shields.io/badge/Microsoft_Store-Get_for_Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Get Echro Music from the Microsoft Store" /></a>
<a href="https://github.com/Tcode-Motion/echro-music/raw/main/releases/android/echro-music-v1.0.0-arm64-v8a.apk"><img src="https://img.shields.io/badge/Android_APK-Download_v1.0.0-C4182A?style=for-the-badge&logo=android&logoColor=white" alt="Download the Android APK" /></a>

<a href="https://github.com/Tcode-Motion/echro-music/releases"><img src="https://img.shields.io/badge/Releases-all_versions-30232A?style=flat-square&logo=github&logoColor=white" alt="All releases" /></a>
<a href="https://github.com/Tcode-Motion/echro-music/stargazers"><img src="https://img.shields.io/github/stars/Tcode-Motion/echro-music?style=flat-square&color=C4182A&label=Stars" alt="GitHub stars" /></a>
<a href="https://paypal.me/TanmoyMajumder27"><img src="https://img.shields.io/badge/Sponsor-PayPal-30232A?style=flat-square&logo=paypal&logoColor=white" alt="Sponsor on PayPal" /></a>

**Liquid Glass UI · Synchronized lyrics · Music videos · No Electron**

[Why Echro](#why-echro) · [Screenshots](#screenshots) · [Download](#download) · [Specifications](#specifications) · [FAQ](#faq) · [Contributing](#contributing) · [Support](#support)

</div>

<br />

<p align="center"><img src="screenshots/pc/07-lyrics.png" width="100%" alt="Echro desktop with synchronized lyrics" /></p>

## Why Echro

Many music apps wrap a whole browser (Electron or WebView) just to play audio, which costs memory and battery. **Echro is written in pure Rust with a native, GPU-accelerated interface.**

<table>
<tr>
<td width="50%" valign="top"><h3>Pure Rust engine</h3>Native machine code for instant startup, solid decoding and smooth scrolling, even on modest hardware.</td>
<td width="50%" valign="top"><h3>Tiny footprint</h3>The signed Android APK is just <b>14.55 MB</b> (R8 minified and resource-shrunk).</td>
</tr>
<tr>
<td valign="top"><h3>Liquid Glass and aurora</h3>Frosted dual-Kawase glass refracts a live album-art aurora, in light and dark themes.</td>
<td valign="top"><h3>Private by design</h3>Tokens stay on your device in Windows Credential Manager or Android Keystore. No plaintext storage, no tracking, no ads injected by Echro.</td>
</tr>
<tr>
<td valign="top"><h3>PC to phone linking</h3>Move YouTube Music and Spotify sessions over local Wi-Fi with a single-use 6-digit PIN. No cloud relay.</td>
<td valign="top"><h3>One engine everywhere</h3>Windows and Android share the same audio engine, queue, EQ, lyrics and design.</td>
</tr>
</table>

## Screenshots

### Android

<table>
<tr>
<td align="center" width="33%"><img src="screenshots/android/echro-mobile-3.jpg" width="100%" alt="Home" /><br /><sub><b>Home</b></sub></td>
<td align="center" width="33%"><img src="screenshots/android/echro-mobile-1.jpg" width="100%" alt="Explore" /><br /><sub><b>Explore</b></sub></td>
<td align="center" width="33%"><img src="screenshots/android/echro-mobile-2.jpg" width="100%" alt="Playlists" /><br /><sub><b>Playlists</b></sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="screenshots/android/echro-mobile-4.jpg" width="100%" alt="Now playing" /><br /><sub><b>Now playing</b></sub></td>
<td align="center" width="33%"><img src="screenshots/android/echro-mobile-5.jpg" width="100%" alt="Music video" /><br /><sub><b>Music video</b></sub></td>
<td align="center" width="33%"><img src="screenshots/android/echro-mobile-6.jpg" width="100%" alt="Synced lyrics" /><br /><sub><b>Synced lyrics</b></sub></td>
</tr>
</table>

### Windows

<table>
<tr>
<td align="center" width="50%"><img src="screenshots/pc/01-home.png" width="100%" alt="Home" /><br /><sub><b>Home</b></sub></td>
<td align="center" width="50%"><img src="screenshots/pc/02-explore.png" width="100%" alt="Explore" /><br /><sub><b>Explore</b></sub></td>
</tr>
</table>

<details>
<summary><b>More desktop screens: History, Library, Spotify import, Settings</b></summary>
<br />

<table>
<tr>
<td align="center" width="50%"><img src="screenshots/pc/03-history.png" width="100%" alt="History" /><br /><sub><b>History</b></sub></td>
<td align="center" width="50%"><img src="screenshots/pc/04-library.png" width="100%" alt="Library" /><br /><sub><b>Library</b></sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="screenshots/pc/05-spotify.png" width="100%" alt="Spotify import" /><br /><sub><b>Spotify import</b></sub></td>
<td align="center" width="50%"><img src="screenshots/pc/06-settings.png" width="100%" alt="Settings" /><br /><sub><b>Settings</b></sub></td>
</tr>
</table>

</details>

## Download

| Platform | Package | Get it |
| :--- | :--- | :--- |
| **Windows 10 / 11** | Microsoft Store app, automatic updates | [Open Microsoft Store](https://apps.microsoft.com/detail/9N553GNVLMSB) |
| **Windows 10 / 11** | Direct installer (`.exe` / `.msi`), coming to Releases | [Browse `releases/windows`](releases/windows/) |
| **Android 8.0+** (`arm64-v8a`) | Signed release APK, 14.55 MB | [Download v1.0.0](https://github.com/Tcode-Motion/echro-music/raw/main/releases/android/echro-music-v1.0.0-arm64-v8a.apk) |

**Android install:** download the APK, open it on your phone and allow *Install unknown apps* if asked.

### Verify your download

SHA-256 of `echro-music-v1.0.0-arm64-v8a.apk`:

```
90e77bab92dc94c7abed63358e48c32d6a2dd62e4a1b28754b3fe96c2f7db4ce
```

On Windows, run `certutil -hashfile echro-music-v1.0.0-arm64-v8a.apk SHA256` and compare the result.

## Specifications

| | |
| :--- | :--- |
| **Core** | Pure Rust (`edition = "2024"`) |
| **UI** | egui / eframe on `glow` (OpenGL / OpenGL ES) |
| **Effects** | Dual-Kawase Liquid Glass, live Kawarp aurora shader |
| **Audio** | rodio + Symphonia (AAC, FLAC, MP3, Opus, ALAC, WAV), custom EQ, smooth seeking |
| **Video** | MediaCodec (Android), native H.264 decoding (Windows) |
| **Security** | Android Keystore (AES-256-GCM), Windows Credential Manager |
| **PC ↔ phone sync** | mDNS (`_echro-link._tcp.local.`), HKDF-SHA256 + ChaCha20-Poly1305 |
| **Android build** | `arm64-v8a`, min SDK 26, target SDK 35, signed R8 release |
| **Music** | YouTube Music playback and library, Spotify playlist import, optional OAuth 2.0 PKCE |

## FAQ

<details>
<summary><b>Which Android phones are supported?</b></summary>

Android 8.0 or newer on an `arm64-v8a` processor.
</details>

<details>
<summary><b>How do I move my accounts from PC to phone?</b></summary>

Connect both devices to the same local Wi-Fi and link them with the single-use 6-digit PIN. Your YouTube Music and Spotify sessions transfer encrypted, with no cloud relay.
</details>

<details>
<summary><b>Is the source code available?</b></summary>

Not yet. This repository holds releases, documentation and screenshots only. See the open-source commitment below.
</details>

## Contributing

- **Report a bug:** include your OS version, the app version, steps to reproduce, and screenshots for interface problems.
- **Request a feature:** describe it and say which platform it applies to.
- **Test releases:** try new builds and report any regressions.
- **Improve the docs:** send a pull request. See the [contributing guide](CONTRIBUTING.md).

Never commit keystores, `keystore.properties`, API keys or personal credentials.

## Repository layout

```
assets/        Logo
screenshots/   pc/ and android/ captures
releases/      android/ and windows/ packages
```

## Support

<div align="center">

<img src="assets/echro-logo.png" width="88" alt="Echro Music logo" />

**Love Echro Music?** Support independent Rust development and help bring it to Linux, macOS and iOS.

<a href="https://paypal.me/TanmoyMajumder27"><img src="https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal" /></a>
<a href="https://github.com/Tcode-Motion/echro-music/stargazers"><img src="https://img.shields.io/badge/Star-on_GitHub-C4182A?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" /></a>

[Report a bug](https://github.com/Tcode-Motion/echro-music/issues/new?labels=bug) · [Request a feature](https://github.com/Tcode-Motion/echro-music/issues/new?labels=enhancement) · [Contributing guide](CONTRIBUTING.md)

</div>

> [!NOTE]
> **Open-source commitment:** if Echro Music grows widely and receives strong sponsorship or crowdfunding support, the full source code will be released openly to everyone.

---

<div align="center"><sub>Built in Rust. This repository holds release packages, documentation and screenshots only, not application source code.</sub></div>
