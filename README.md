<div align="center">

# DeskDroid 11 — Windows 11 Desktop Environment for Android

**Created, Designed & Developed by Bhavesh Rathod**

[![Creator](https://img.shields.io/badge/Creator-Bhavesh%20Rathod-0078D4?style=for-the-badge&logo=github&logoColor=white)](#credits--ownership)
[![Release](https://img.shields.io/badge/Release-v1.0.0-60CDFF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20%C2%B7%20arm64--v8a-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#system-requirements)
[![Installer](https://img.shields.io/badge/Installer-3.2%20MB%20Cloud%20APK-4F7CFF?style=for-the-badge&logo=android&logoColor=white)](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk)
[![License](https://img.shields.io/badge/Copyright-%C2%A9%202026%20Bhavesh%20Rathod-8B5CF6?style=for-the-badge&logo=creativecommons&logoColor=white)](#credits--ownership)

<a href="https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk">
  <img src="https://img.shields.io/badge/Download_Latest_DeskDroid--11.apk_(v1.0.0)-0078D4?style=for-the-badge&logo=android&logoColor=white&labelColor=0D1526" alt="Download Latest DeskDroid-11.apk (v1.0.0)" height="56">
</a>

**Tiny 3.2 MB cloud installer APK · Full Windows 11-inspired Linux desktop · Offline Office Suite · Live-Updating DeskDroid Store**

<img src="screenshots/desktop.png" alt="DeskDroid 11 desktop — glowing Windows 11 Bloom wallpaper with 10 desktop icons" width="100%">

*DeskDroid 11 desktop at 1920×864 — glowing Windows 11 Bloom wallpaper, all 10 desktop icons and the dark-glass XFCE4 panel.*

[**⬇️ Download APK**](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk) &nbsp;·&nbsp; [**🖼️ Visual Tour**](#visual-tour) &nbsp;·&nbsp; [**⚖️ Why DeskDroid 11?**](#why-deskdroid-11) &nbsp;·&nbsp; [**❓ FAQ**](#faq) &nbsp;·&nbsp; [**📦 Checksums**](#checksums)

</div>

---

<a name="visual-tour"></a>
## 🖼️ Visual Tour

### 🪟 The Desktop

<img src="screenshots/desktop.png" alt="DeskDroid 11 desktop at 1920x864 — Windows 11 Bloom wallpaper, 10 desktop icons, dark-glass XFCE4 panel and dock" width="100%">

**DeskDroid 11 Desktop** — a Windows 11-inspired XFCE4 desktop running in full-screen noVNC at 1920×864: glowing Bloom wallpaper, ten touch-friendly icons (DeskDroid Store, Settings, Games Hub, DeskDroid OneNote, VS Code, DeskDroid Word, PowerPoint, DeskDroid Excel, Windows Apps, Phone Storage) and a dark-glass panel and dock.

<table width="100%">
<tr>
<td width="50%" align="center" valign="top">
<img src="screenshots/deskdroid-office.png" alt="DeskDroid Word — offline Office Suite word processor" width="100%">
<b>DeskDroid Word</b><br>
<sub>Office 365-style ribbon, real <code>.docx</code> editing, find &amp; replace, live word count and instant PDF export — fully offline.</sub>
</td>
<td width="50%" align="center" valign="top">
<img src="screenshots/deskdroid-excel.png" alt="DeskDroid Excel — offline spreadsheet app" width="100%">
<b>DeskDroid Excel</b><br>
<sub>Formulas, sorting &amp; filters, currency/percentage formatting, tables and charts in a fast PyQt6 spreadsheet.</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<img src="screenshots/deskdroid-onenote.png" alt="DeskDroid OneNote — offline notes with sections, pages, tags and checklists" width="100%">
<b>DeskDroid OneNote</b><br>
<sub>Color-coded sections, searchable pages, tags, to-do checklists, Draw ink canvas and auto-saved JSON notebooks.</sub>
</td>
<td width="50%" align="center" valign="top">
<img src="screenshots/deskdroid-store.png" alt="DeskDroid Store — built-in ARM64 catalog, live sync and offline-ready bundles" width="100%">
<b>DeskDroid Store</b><br>
<sub>Built-in ARM64 catalog with live catalog sync, offline cache fallback, category tabs and SHA-256-verified app bundles.</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<img src="screenshots/games-hub.png" alt="DeskDroid 11 Games Hub — per-game Wine containers, FEX/WowBox64, DXVK and Game Mode" width="100%">
<b>Games Hub</b><br>
<sub>Isolated per-game Wine containers, FEX/WowBox64 + DXVK support, scanner for <code>.exe</code>/<code>.bat</code>/<code>.cmd</code> and one-tap Game Mode.</sub>
</td>
<td width="50%" align="center" valign="top">
<img src="screenshots/installer-ui.png" alt="DeskDroid 11 Cloud Installer UI — downloading the desktop with live MB, speed and HTTP Range resume" width="100%">
<b>Cloud Installer UI</b><br>
<sub>The tiny 3.2 MB APK downloading the split archive with live MB / total MB, speed, HTTP Range resume and SHA-256 verification.</sub>
</td>
</tr>
</table>

---

<a name="why-deskdroid-11"></a>
## ⚖️ Why DeskDroid 11?

| Capability | **DeskDroid 11** 👑<br>*by Bhavesh Rathod* | Basic Android Launchers | Manual Termux Setups |
|---|---|---|---|
| **Zero Root** | ✅ No root, no `su`, no ADB, no Shizuku | ✅ Works without root | ⚠️ Often needs root scripts or fragile proot hacks |
| **Zero Terminal Setup** | ✅ One-tap 3.2 MB APK: storage check → download → verify → extract → boot | ❌ Home-screen reskin only — no Linux desktop | ❌ Manual `pkg install`, X11/VNC config, start scripts & dependency fixes |
| **Real Offline Office Suite** | ✅ DeskDroid Word, Excel & OneNote preinstalled — edit `.docx`, spreadsheets & notes offline, plus LibreOffice Impress | ❌ Mobile/web viewers only | ⚠️ DIY installs, rarely preconfigured out of the box |
| **Live-Updating Store** | ✅ DeskDroid Store syncs its catalog live and installs SHA-256-verified bundles — **no APK reinstall** | ❌ Play Store only — desktop software unsupported | ⚠️ Manual downloads and package reconfiguration |
| **Windows 11-Style Desktop** | ✅ Bloom wallpaper, dark-glass XFCE4 panel, 10 icons, 1920×864 | ⚠️ Theme only — not a real desktop | ⚠️ Generic desktop; theming is DIY |
| **Full-Screen Desktop Inside the App** | ✅ Xtigervnc + websockify + noVNC built in — no extra VNC client | ❌ Not available | ❌ Separate VNC viewer + manual session |
| **Verified & Resumable Install** | ✅ SHA-256 per part · HTTP Range resume · zstd stream-extract directly into app storage | N/A | ⚠️ Manual unzip/repack, usually no checksum verification |
| **Setup Effort** | ✅ Install APK → open → desktop boots | ✅ Fast — but it is not a desktop | ❌ Hours of terminal work and troubleshooting |

---

<a name="faq"></a>
## ❓ FAQ

<details>
<summary><b>☁️ How does the 3.2 MB cloud installer work?</b></summary>

<br>

DeskDroid 11 ships as a **tiny 3.2 MB installer APK** instead of embedding a multi-gigabyte desktop archive inside it. On first launch it:

1. **Checks free storage** with Android's `StatFs` API and shows a clear low-storage warning before downloading anything — it needs about **14.8 GB free** (~2.95 GiB download + ~11.39 GiB extracted + 512 MiB safety margin).
2. **Fetches `manifest.json`** from this GitHub Release (`v1.0.0`), which contains the version, total uncompressed/compressed sizes, and the exact byte size + SHA-256 of every archive part.
3. **Downloads the split archive with OkHttp + HTTP Range resume** — `deskdroid11-os.tar.zst.part01` (1,800.0 MiB) and `part02` (1,224.1 MiB) — while showing live **MB / total MB**, transfer speed and the current part. If the connection drops, tap **Retry** and it resumes from the last saved byte instead of starting over.
4. **Verifies SHA-256** of each part before using it.
5. **Stream-decompresses the zstd archive directly into app storage** (`filesDir`) using zstd-jni + a streaming tar extractor — no second compressed copy and no temporary tar file.
6. **Boots the desktop**: `Xtigervnc`/`Xvnc` at **1920×864×24**, `websockify` on `127.0.0.1:6080` → `127.0.0.1:5901`, and `startxfce4` inside proot. The app then opens `http://127.0.0.1:6080/vnc.html` full-screen in a WebView and hides the noVNC control bar.

</details>

<details>
<summary><b>🛍️ How does DeskDroid Store update apps without reinstalling the APK?</b></summary>

<br>

**DeskDroid Store** is part of the desktop environment, not the Android APK — so app catalogs and app installs update independently of the installer:

- **Live catalog sync** runs every time DeskDroid Store opens (5-second timeout), merging fresh entries from its remote catalog over the built-in ARM64 catalog. The last synced catalog is cached in `~/.cache/deskdroid-store/apps.json`, so the store still works **offline** if the network is unavailable.
- **Bundle installs need no new APK**: when you install an app, the store downloads its `.tar.gz` bundle, verifies its **SHA-256** checksum, safely extracts it to `/opt/DeskDroid-Apps/<app>`, creates the `.desktop` entry and icon, and records it in `installed.json` — all inside the already-installed desktop filesystem.
- **Apps are ARM64 Linux builds** that run natively (or through Wine + FEX/WowBox64 + DXVK for Windows apps/tools) inside the same proot desktop.
- The APK only handles installing and launching the desktop, so store apps and catalog updates never require re-downloading the 3.2 MB installer or reinstalling the APK. The store shows honest **Live Synced / Offline Cache / Built-in Catalog** and **Native ARM64 / Bundle · Verified** badges.

</details>

<details>
<summary><b>📱 Which phones are supported and how much storage is required?</b></summary>

<br>

- **Android 8.0+ (API 26+)** with an **arm64-v8a** (64-bit ARM) processor — most Snapdragon, Exynos, Dimensity and Tensor phones.
- **6 GB+ RAM** recommended for a smooth desktop (the XFCE4 desktop, proot and apps share the phone's memory).
- **About 14.8 GB free storage** on first launch:
  - **2.95 GiB** (3,171,030,505 bytes) compressed archive download across 2 parts
  - **11.39 GiB** (12,229,550,080 bytes) uncompressed tar stream streamed into the desktop filesystem
  - **512 MiB** safety margin
  - The installer checks free space first with `StatFs` and stops with a clear low-storage warning before downloading anything if space is insufficient.
- **Internet connection on first launch only** — once installed, the desktop runs fully offline.
- **No root, no `su`, no ADB, no Shizuku and no PC required.**

</details>

<details>
<summary><b>👤 Who created DeskDroid 11? (Creator &amp; copyright)</b></summary>

<br>

**DeskDroid 11 — Created, Designed & Developed by Bhavesh Rathod.**

- **Creator, Designer & Lead Developer:** [Bhavesh Rathod](https://github.com/bhaveshrathod890)
- **Owned & maintained by:** Bhavesh Rathod
- **Created & maintained by Bhavesh Rathod:** DeskDroid 11 branding, the Windows 11-inspired desktop theme and Bloom wallpaper setup, DeskDroid Office Suite (Word, Excel, OneNote), DeskDroid Store, Games Hub, the cloud-installer APK, and every release asset in this repository.
- **Copyright:** © 2026 **Bhavesh Rathod**. All rights reserved.

</details>

---

## ✨ Feature Highlights

| | Feature | Highlights |
|---|---|---|
| 🪟 | **Windows 11-Inspired Desktop** | Glowing Bloom wallpaper, dark-glass XFCE4 panel and 10 touch-friendly desktop icons on Ubuntu 24.04 LTS inside proot — no root required. |
| 📝 | **Offline Office Suite** | **DeskDroid Word**, **DeskDroid Excel** and **DeskDroid OneNote** built with PyQt6 — Office 365-style ribbons, `.docx` editing with PDF export, spreadsheets, notes, checklists and ink canvas. LibreOffice Impress is included for PowerPoint files. |
| 🛍️ | **DeskDroid Store** | Built-in ARM64 catalog with live sync + offline cache, category tabs, download queue with progress/speed/ETA, and SHA-256-verified bundle installs for apps, games and Windows tools. |
| 🎮 | **Games Hub & Windows Apps** | Per-game Wine containers, Windows app integration (Wine + FEX/WowBox64 + DXVK), plus quick-access **Phone Storage**, **VS Code** and **Settings** desktop icons. |
| ☁️ | **Tiny Cloud Installer APK** | Only **3.2 MB** — checks free storage with `StatFs`, fetches `manifest.json` from GitHub Releases, downloads split archive parts with resumable **HTTP Range** requests, and shows live **MB / total MB + speed**. |
| 🔐 | **Verified & Streaming** | Verifies **SHA-256** for every archive part and stream-decompresses the zstd archive **directly into app storage** — no second compressed archive or temporary tar file. |
| 🖥️ | **Full-Screen noVNC Desktop** | Boots **Xtigervnc 1920×864 + websockify + XFCE4** and displays it full-screen in a WebView through noVNC, with the noVNC control bar and `#noVNC_control_bar_anchor` hidden. |

---

## 📋 System Requirements

- **Android 8.0+** (API 26 or newer)
- **arm64-v8a** devices
- **6 GB+ RAM**
- **About 14.8 GB free storage** on first launch (2.95 GiB download + 11.39 GiB extracted + 512 MiB safety margin). Low storage shows a clear warning before anything is downloaded.
- **Internet connection for the first launch only** — the installed desktop then runs fully offline
- No root, `su`, ADB or Shizuku required

---

## 🚀 Install in 3 Steps

1. **Download & install the APK** — tap the **Download Latest DeskDroid-11.apk (v1.0.0)** button above (direct link: [`DeskDroid-11.apk`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk)), allow installation from unknown sources if prompted, and install it. You can also copy the APK to `/sdcard/Download/DeskDroid-11.apk` and open it on the phone.
2. **Open DeskDroid 11 and let it install the desktop** — keep an internet connection for this first launch. The app checks free storage (`StatFs`, needs about **14.8 GB**), fetches `manifest.json` from this release, downloads the archive parts with resumable HTTP Range requests, verifies every part's SHA-256, and stream-decompresses the zstd archive directly into its private app storage.
3. **Use your Windows 11 desktop** — DeskDroid 11 starts **Xtigervnc 1920×864 + websockify + XFCE4** and opens the full-screen noVNC desktop automatically. If the connection drops during download, tap **Retry** to resume from the last saved byte; later launches skip installation and boot straight to the desktop.

Direct manifest URL used by the app:
`https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/manifest.json`

---

<a name="checksums"></a>
## 📦 Release v1.0.0 — Assets & Checksums

| Asset | Size | SHA-256 |
|---|---|---|
| [`DeskDroid-11.apk`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk) | 3.2 MiB (3,355,770 bytes) | `5aba2ddb0e4900b802a1a1382de47da5bc0e99caaff9d8aa55ca232690359108` |
| [`manifest.json`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/manifest.json) | 572 B (572 bytes) | `cfacc974be335ad3eac2dd335402487ef42166b6b99df700a59e2f3a8ae134cc` |
| [`deskdroid11-os.tar.zst.part01`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/deskdroid11-os.tar.zst.part01) | 1.76 GiB (1,887,436,800 bytes) | `adb343e59f1de1b4d27460e7028ef0d931bbb96db873579dffb88f620a3fe9fd` |
| [`deskdroid11-os.tar.zst.part02`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/deskdroid11-os.tar.zst.part02) | 1.20 GiB (1,283,593,705 bytes) | `8db27f62a9634a32134e1351ce36bc07a47efb2d573934cb069372d0ba4ef510` |

- `DeskDroid-11.apk` — standalone cloud-installer APK (**3.2 MB**), `targetSdk 28`, `arm64-v8a` proot + zstd-jni jniLibs intact, no embedded rootfs.
- `deskdroid11-os.tar.zst` is split into **2 parts** (1800 MiB max each); concatenating the parts in numeric order reconstructs the zstd archive: **3,171,030,505 bytes compressed → 12,229,550,080 bytes uncompressed tar stream**.
- `manifest.json` contains the version, author/credit, total sizes, and exact byte size + SHA-256 of every `.part*` file.

### Manual verification (optional)

```bash
# Download manifest.json and every deskdroid11-os.tar.zst.part* into one folder, then:
sha256sum deskdroid11-os.tar.zst.part*
# Compare with the SHA-256 values above / in manifest.json.

cat deskdroid11-os.tar.zst.part* > deskdroid11-os.tar.zst
zstd -t deskdroid11-os.tar.zst
```

---

<a name="credits--ownership"></a>
## 👤 Credits & Ownership

<div align="center">

### **DeskDroid 11 — Created, Designed & Developed by Bhavesh Rathod**

**Owner, Creator, Designer & Lead Developer: Bhavesh Rathod**

</div>

- **Project:** DeskDroid 11 — Windows 11 Desktop Environment for Android
- **Creator & Owner:** **Bhavesh Rathod**
- **Desktop stack:** Ubuntu 24.04 LTS · XFCE4 · Xtigervnc · noVNC · websockify · proot
- **Installer APK:** Kotlin · Material 3 · OkHttp · zstd-jni · proot
- **Office Suite:** DeskDroid Word · DeskDroid Excel · DeskDroid OneNote
- **Store:** DeskDroid Store — built-in ARM64 catalog with live sync and SHA-256-verified bundles
- **Games:** Games Hub — Wine · FEX/WowBox64 · DXVK · Game Mode
- **Copyright:** © 2026 **Bhavesh Rathod**. All DeskDroid 11 branding, desktop design, Office suite, Store, installer APK and release assets are created and maintained by Bhavesh Rathod.

<div align="center">

**Made with ❤️ for Android by Bhavesh Rathod**

</div>
