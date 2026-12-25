<div align="center">

<img src="assets/echro-logo.png" width="128" height="128" alt="Echro Music logo" />

# Echro Music

**A native, pure-Rust music player for Windows and Android**

<br />

<p>
  <a href="https://apps.microsoft.com/detail/9N553GNVLMSB">
    <img src="https://img.shields.io/badge/Microsoft_Store-Get_for_Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Get Echro Music from the Microsoft Store" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/releases/latest/download/echro-music-v1.0.0-arm64-v8a.apk">
    <img src="https://img.shields.io/badge/Direct_Download-Android_APK_v1.0.0_(14.55_MB)-C4182A?style=for-the-badge&logo=android&logoColor=white" alt="Direct download latest Android APK" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/iOS-Coming_Soon-555555?style=flat-square&logo=apple&logoColor=white" alt="iOS Coming Soon" />
  <img src="https://img.shields.io/badge/macOS-Coming_Soon-555555?style=flat-square&logo=apple&logoColor=white" alt="macOS Coming Soon" />
  <img src="https://img.shields.io/badge/Linux-Coming_Soon-555555?style=flat-square&logo=linux&logoColor=white" alt="Linux Coming Soon" />
</p>

<p>
  <a href="https://github.com/Tcode-Motion/echro-music/releases">
    <img src="https://img.shields.io/badge/Releases-all_versions-30232A?style=flat-square&logo=github&logoColor=white" alt="All releases" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/stargazers">
    <img src="https://img.shields.io/github/stars/Tcode-Motion/echro-music?style=flat-square&color=C4182A&label=Stars" alt="GitHub stars" />
  </a>
  <a href="https://paypal.me/TanmoyMajumder27">
    <img src="https://img.shields.io/badge/Sponsor-PayPal.me-00457C?style=flat-square&logo=paypal&logoColor=white" alt="Sponsor on PayPal" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/issues/new?labels=open-source-poll&title=Vote%3A%20Make%20Echro%20Music%20Open%20Source">
    <img src="https://img.shields.io/badge/Poll-Vote_Open_Source-7C3AED?style=flat-square&logo=github&logoColor=white" alt="Vote in the Open-Source Poll" />
  </a>
</p>

<sub>Liquid Glass UI · Synchronized lyrics · Music videos · Zero Electron bloat</sub>

<br />

<p>
  <a href="#why-echro">Why Echro</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#download">Download</a> ·
  <a href="#specifications">Specifications</a> ·
  <a href="#open-source-poll">Open-Source Poll</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#support">Support</a>
</p>

</div>

<br />

<p align="center">
  <img src="screenshots/pc/07-lyrics.png" width="100%" alt="Echro Music desktop with synchronized lyrics" />
</p>

---

## Why Echro

Many modern music apps wrap an entire web browser (Electron or WebView) just to play audio, consuming hundreds of megabytes of RAM and draining battery. **Echro Music is written in pure Rust with a native, GPU-accelerated interface.**

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Pure Rust engine</h3>
      Native machine code delivers instant startup, rock-solid decoding, and silky-smooth scrolling — even on modest phones and laptops.
    </td>
    <td width="50%" valign="top">
      <h3>🪶 Tiny footprint</h3>
      The signed Android release APK is just <b>14.55 MB</b> (R8 minified and resource-shrunk) with no bundled browser runtime.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🧊 Liquid Glass &amp; living aurora</h3>
      Real-time dual-Kawase frosted glass refracts a live shifting album-art aurora in both <b>Light</b> and <b>Dark</b> themes.
    </td>
    <td valign="top">
      <h3>🔒 Private by design</h3>
      Tokens stay strictly on your device in <b>Windows Credential Manager</b> or <b>Android Keystore (AES-256-GCM)</b>. No plaintext storage, no tracking, no ads injected by Echro.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🔗 Encrypted PC ↔ phone linking</h3>
      Move your signed-in YouTube Music and Spotify sessions over local Wi-Fi using a single-use <b>6-digit PIN</b>. No cloud relay, no copy-pasting.
    </td>
    <td valign="top">
      <h3>🎵 One engine everywhere</h3>
      Windows and Android share the exact same Rust audio engine, queue, equalizer, lyrics engine, and design language.
    </td>
  </tr>
</table>

### Native Rust vs. Typical Web-Wrapped Players

| Metric | Echro Music (Pure Rust) | Typical Electron / WebView Player |
| :--- | :---: | :---: |
| **Runtime** | Compiled native machine code | Embedded Chromium browser engine |
| **Android APK Download** | **`14.55 MB`** (`arm64-v8a`) | Typically 40–100+ MB |
| **Visual Effects** | Native GPU shaders (OpenGL / OpenGL ES) | Heavy DOM / CSS compositing |
| **Credential Storage** | Hardware-backed Keystore / Credential Manager | Often plain files or browser profiles |
| **Cross-Device Sync** | Encrypted local Wi-Fi (`ChaCha20-Poly1305`) | Cloud-only or manual setup |

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🎧 Playback &amp; Audio</h4>
      <ul>
        <li>Native decoding: <b>AAC, FLAC, MP3, Opus, ALAC, WAV</b></li>
        <li>Built-in equalizer &amp; smooth scrubbing</li>
        <li>Persistent mini-player &amp; full Now Playing view</li>
        <li>Background playback with Android MediaSession &amp; notification controls</li>
        <li>Offline caching &amp; local downloads</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🎨 Visuals &amp; Interface</h4>
      <ul>
        <li><b>Dual-Kawase Liquid Glass</b> cards, nav pill &amp; overlays</li>
        <li>Live shifting <b>Kawarp</b> album-art aurora (Light &amp; Dark)</li>
        <li>Adaptive layout for phones, tablets &amp; wide desktops</li>
        <li>Rotating vinyl-disc Song mode &amp; smooth carousels</li>
        <li>Multilingual font rendering (Latin, Devanagari, Bengali &amp; more)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>🎤 Lyrics, Video &amp; Discovery</h4>
      <ul>
        <li>Real-time synchronized lyrics with highlight tracking</li>
        <li>Toggle seamlessly between <b>Song</b> and <b>Music Video</b></li>
        <li>Home, Explore, Moods &amp; Genres, New Releases &amp; Charts</li>
        <li>Infinite-scroll quick picks &amp; instant search</li>
        <li>Listening history &amp; local likes even while signed out</li>
      </ul>
    </td>
    <td valign="top">
      <h4>🔐 Accounts &amp; Privacy</h4>
      <ul>
        <li>YouTube Music playback, library &amp; playlists</li>
        <li><b>Spotify playlist &amp; liked-songs importer</b></li>
        <li>Optional official <b>Spotify OAuth 2.0 PKCE</b> support</li>
        <li>Encrypted <b>PC ↔ phone Wi-Fi pairing</b> (6-digit PIN)</li>
        <li>Zero plaintext secrets &amp; zero tracking telemetry</li>
      </ul>
    </td>
  </tr>
</table>

---

## Screenshots

### Android

<table>
  <tr>
    <td align="center" width="33%"><img src="screenshots/android/echro-mobile-3.jpg" width="100%" alt="Echro Android Home" /><br /><sub><b>Home</b></sub></td>
    <td align="center" width="33%"><img src="screenshots/android/echro-mobile-1.jpg" width="100%" alt="Echro Android Explore" /><br /><sub><b>Explore</b></sub></td>
    <td align="center" width="33%"><img src="screenshots/android/echro-mobile-2.jpg" width="100%" alt="Echro Android Playlists" /><br /><sub><b>Playlists</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="screenshots/android/echro-mobile-4.jpg" width="100%" alt="Echro Android Now Playing" /><br /><sub><b>Now Playing</b></sub></td>
    <td align="center" width="33%"><img src="screenshots/android/echro-mobile-5.jpg" width="100%" alt="Echro Android Music Video" /><br /><sub><b>Music Video</b></sub></td>
    <td align="center" width="33%"><img src="screenshots/android/echro-mobile-6.jpg" width="100%" alt="Echro Android Synced Lyrics" /><br /><sub><b>Synced Lyrics</b></sub></td>
  </tr>
</table>

### Windows

<table>
  <tr>
    <td align="center" width="50%"><img src="screenshots/pc/01-home.png" width="100%" alt="Echro Desktop Home" /><br /><sub><b>Home</b></sub></td>
    <td align="center" width="50%"><img src="screenshots/pc/02-explore.png" width="100%" alt="Echro Desktop Explore" /><br /><sub><b>Explore</b></sub></td>
  </tr>
</table>

<details>
  <summary><b>More desktop screens: History, Library, Spotify import, Settings</b></summary>
  <br />
  <table>
    <tr>
      <td align="center" width="50%"><img src="screenshots/pc/03-history.png" width="100%" alt="Echro Desktop History" /><br /><sub><b>History</b></sub></td>
      <td align="center" width="50%"><img src="screenshots/pc/04-library.png" width="100%" alt="Echro Desktop Library" /><br /><sub><b>Library</b></sub></td>
    </tr>
    <tr>
      <td align="center" width="50%"><img src="screenshots/pc/05-spotify.png" width="100%" alt="Echro Desktop Spotify Import" /><br /><sub><b>Spotify Import</b></sub></td>
      <td align="center" width="50%"><img src="screenshots/pc/06-settings.png" width="100%" alt="Echro Desktop Settings" /><br /><sub><b>Settings</b></sub></td>
    </tr>
  </table>
</details>

---

## Download

<p align="center">
  <a href="https://apps.microsoft.com/detail/9N553GNVLMSB">
    <img src="https://img.shields.io/badge/Download_on-Microsoft_Store_(Windows)-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download from Microsoft Store" />
  </a>
  &nbsp;
  <a href="https://github.com/Tcode-Motion/echro-music/releases/latest/download/echro-music-v1.0.0-arm64-v8a.apk">
    <img src="https://img.shields.io/badge/Direct_Download-Latest_Android_APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Direct download latest Android APK" />
  </a>
</p>

| Platform | Package / Status | Direct Link |
| :--- | :--- | :--- |
| **Windows 10 / 11** | Microsoft Store app, automatic updates (`9N553GNVLMSB`) | [**Download from Microsoft Store →**](https://apps.microsoft.com/detail/9N553GNVLMSB) |
| **Windows 10 / 11** | Direct installer (`.exe` / `.msi`), coming to Releases | [Browse releases/windows](releases/windows/) |
| **Android 8.0+ (`arm64-v8a`)** | Signed release APK, **`14.55 MB`** | [**Direct Download APK (v1.0.0) →**](https://github.com/Tcode-Motion/echro-music/releases/latest/download/echro-music-v1.0.0-arm64-v8a.apk) |
| **iOS (iPhone & iPad)** | *Coming soon* | ⏳ In roadmap |
| **macOS** | *Coming soon* | ⏳ In roadmap |
| **Linux** | *Coming soon* | ⏳ In roadmap |

> **Android install:** click **Direct Download APK** above, open `echro-music-v1.0.0-arm64-v8a.apk` on your phone, and allow *Install unknown apps* if prompted.  
> **Windows install:** click **Download from Microsoft Store** above (or open `ms-windows-store://pdp/?ProductId=9N553GNVLMSB` directly in the Store app).

### Verify Your Download

SHA-256 of `echro-music-v1.0.0-arm64-v8a.apk`:

```text
90e77bab92dc94c7abed63358e48c32d6a2dd62e4a1b28754b3fe96c2f7db4ce
```

On Windows, verify with:

```powershell
certutil -hashfile echro-music-v1.0.0-arm64-v8a.apk SHA256
```

---

## Specifications

| Layer | Technology / Details |
| :--- | :--- |
| **Core** | Pure Rust (`edition = "2024"`) |
| **UI** | `egui` / `eframe` on `glow` (OpenGL / OpenGL ES) |
| **Effects** | Dual-Kawase Liquid Glass, live Kawarp aurora shader |
| **Audio** | `rodio` + `Symphonia` (AAC, FLAC, MP3, Opus, ALAC, WAV), custom EQ, smooth seeking |
| **Video** | `MediaCodec` (Android), native H.264 decoding (Windows) |
| **Security** | Android Keystore (AES-256-GCM), Windows Credential Manager |
| **PC ↔ Phone Sync** | mDNS (`_echro-link._tcp.local.`), HKDF-SHA256 + ChaCha20-Poly1305 |
| **Android Build** | `arm64-v8a`, min SDK 26 (Android 8.0+), target SDK 35, signed R8 release |
| **Music** | YouTube Music playback and library, Spotify playlist import, optional OAuth 2.0 PKCE |

---

## Open-Source Poll

> [!IMPORTANT]
> **Community Goal:** If **Echro Music** grows widely, gains momentum, and receives strong sponsorship or crowdfunding support, **the full source code will be released openly to everyone.**

Want to vote and help decide when Echro goes open source?

<p align="center">
  <a href="https://github.com/Tcode-Motion/echro-music/issues/new?labels=open-source-poll&title=Vote%3A%20Make%20Echro%20Music%20Open%20Source&body=I%20vote%20YES%20for%20open-sourcing%20Echro%20Music!%20%F0%9F%9A%80">
    <img src="https://img.shields.io/badge/Vote_YES-Open_Source_Echro-3DDC84?style=for-the-badge&logo=github&logoColor=white" alt="Vote YES to Open Source Echro" />
  </a>
  <a href="https://paypal.me/TanmoyMajumder27">
    <img src="https://img.shields.io/badge/Back_the_Goal-Sponsor_on_PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Sponsor on PayPal" />
  </a>
</p>

| Milestone | Status |
| :--- | :---: |
| Windows Microsoft Store & Android `v1.0.0` release | ✅ Done |
| Community stars, feedback & open-source poll | 🟢 Open now |
| Strong crowdfunding / sponsorship milestone reached | ⏳ Pending |
| **Full Echro Music source code released publicly** | 🎯 Unlocked after funding |

---

## FAQ

<details>
  <summary><b>Which Android phones are supported?</b></summary>
  <br />
  Android 8.0 (API 26) or newer on an <code>arm64-v8a</code> processor.
</details>

<details>
  <summary><b>How do I move my accounts from PC to phone?</b></summary>
  <br />
  Connect both devices to the same local Wi-Fi network. On Windows, open <b>Settings › Account › Link phone over Wi-Fi</b>. On Android, open <b>Accounts › Link from PC</b> and enter the single-use 6-digit PIN. Your YouTube Music and Spotify sessions transfer encrypted with ChaCha20-Poly1305 and no cloud relay.
</details>

<details>
  <summary><b>Why is the Android APK so small (14.55 MB)?</b></summary>
  <br />
  Because Echro is compiled in pure Rust with link-time optimization (LTO), symbol stripping, and R8 code &amp; resource shrinking — there is no embedded Chromium browser engine inflating the download.
</details>

<details>
  <summary><b>Is the source code available?</b></summary>
  <br />
  Not yet. This repository holds compiled releases, documentation, and screenshots only. If Echro Music grows widely and reaches strong community sponsorship/crowdfunding support, the full source code will be released openly.
</details>

---

## Contributing

- **Report a bug:** include your OS version, app version, steps to reproduce, and screenshots for UI issues.
- **Request a feature:** describe the idea and which platform(s) it applies to.
- **Test releases:** try new builds and report any regressions.
- **Improve docs:** send a pull request. See the [contributing guide](CONTRIBUTING.md).
- **Security:** never commit keystores, `keystore.properties`, API keys, or personal credentials.

### Repository Layout

| Path | Contents |
| :--- | :--- |
| `assets/` | App logo |
| `screenshots/` | `pc/` and `android/` captures |
| `releases/` | `android/` and `windows/` release packages |
| `.github/` | Release workflow & `FUNDING.yml` sponsorship config |

---

## Support

<div align="center">

<img src="assets/echro-logo.png" width="88" height="88" alt="Echro Music logo" />

<br />

**Love Echro Music?** Support independent Rust development and help bring it to **Linux, macOS, and iOS**.

<br />

<p>
  <a href="https://paypal.me/TanmoyMajumder27">
    <img src="https://img.shields.io/badge/Donate-PayPal.me-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal" />
  </a>
  <a href="https://github.com/Tcode-Motion/echro-music/stargazers">
    <img src="https://img.shields.io/badge/Star-on_GitHub-C4182A?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" />
  </a>
</p>

<p>
  <a href="https://github.com/Tcode-Motion/echro-music/issues/new?labels=bug">Report a bug</a> ·
  <a href="https://github.com/Tcode-Motion/echro-music/issues/new?labels=enhancement">Request a feature</a> ·
  <a href="CONTRIBUTING.md">Contributing guide</a>
</p>

</div>

> [!NOTE]
> **Open-source commitment:** if **Echro Music** grows widely and receives strong sponsorship or crowdfunding support, the full source code will be released openly to everyone.

<div align="center">
  <sub>Built in pure Rust · This repository holds release packages, documentation, and screenshots only — not application source code.</sub>
</div>
