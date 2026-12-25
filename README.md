<div align="center">

# DeskDroid 11 — Windows 11 Desktop Environment for Android

**Created, Designed & Developed by Bhavesh Rathod**

[![Creator](https://img.shields.io/badge/Creator-Bhavesh%20Rathod-0078D4?style=for-the-badge&logo=github&logoColor=white)](#credits--ownership)
[![Release](https://img.shields.io/badge/Release-v1.0.0-60CDFF?style=for-the-badge&logo=github&logoColor=black)](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20%C2%B7%20arm64--v8a-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#system-requirements)
[![Installer](https://img.shields.io/badge/Installer-3.2%20MB-4F7CFF?style=for-the-badge&logo=android&logoColor=white)](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk)

<a href="https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk">
  <img src="https://img.shields.io/badge/Download_Latest_DeskDroid--11.apk_(v1.0.0)-0078D4?style=for-the-badge&logo=android&logoColor=white&labelColor=0D1526" alt="Download Latest DeskDroid-11.apk (v1.0.0)" height="52">
</a>

**Tiny 3.2 MB cloud installer APK · Full Windows 11-inspired Linux desktop · Offline Office Suite · DeskDroid Store**

<img src="screenshots/desktop.png" alt="DeskDroid 11 desktop — glowing Windows 11 Bloom wallpaper with 10 desktop icons" width="100%">

*DeskDroid 11 desktop running at 1920×864 — glowing Bloom wallpaper, all 10 desktop icons and the dark-glass XFCE4 panel.*

</div>

---

## 🖥️ Screenshots

| DeskDroid Office Suite | DeskDroid Store |
|:---:|:---:|
| ![DeskDroid Word — Office Suite on DeskDroid 11](screenshots/deskdroid-office.png) | ![DeskDroid Store — built-in catalog, featured apps and offline-ready bundles](screenshots/deskdroid-store.png) |
| **DeskDroid Word** — part of the offline DeskDroid Office Suite (Word, Excel, OneNote) | **DeskDroid Store** — built-in ARM64 catalog with live sync + offline mode |

---

## ✨ Feature Highlights

| | Feature | Highlights |
|---|---|---|
| 🪟 | **Windows 11-Inspired Desktop** | Glowing Bloom wallpaper, dark-glass XFCE4 panel and 10 touch-friendly desktop icons on Ubuntu 24.04 LTS inside proot — no root required. |
| 📝 | **Offline Office Suite** | **DeskDroid Word**, **DeskDroid Excel** and **DeskDroid OneNote** built with PyQt6 — Office 365-style ribbons, `.docx` editing with PDF export, spreadsheets, notes, checklists and ink canvas. LibreOffice Impress is included for PowerPoint files. |
| 🛍️ | **DeskDroid Store** | Built-in ARM64 catalog with live sync + offline cache, category tabs, download queue with progress/speed/ETA, and SHA-256-verified bundle installs for apps, games and Windows tools. |
| 🎮 | **Games Hub & Windows Apps** | Per-game Wine profiles, Windows app integration (Wine + FEX/WowBox64 + DXVK), plus quick-access **Phone Storage**, **VS Code** and **Settings** desktop icons. |
| ☁️ | **Tiny Cloud Installer APK** | Only **3.2 MB** — checks free storage with `StatFs`, fetches `manifest.json` from GitHub Releases, downloads split archive parts with resumable **HTTP Range** requests, and shows live **MB / total MB + speed**. |
| 🔐 | **Verified & Streaming** | Verifies **SHA-256** for every archive part and stream-decompresses the zstd archive **directly into app storage** — no second compressed archive or temporary tar file. |
| 🖥️ | **Full-Screen noVNC Desktop** | Boots **Xtigervnc 1920×864 + websockify + XFCE4** and displays it full-screen in a WebView through noVNC, with the noVNC control bar and `#noVNC_control_bar_anchor` hidden. |

---

## 📋 System Requirements

- **Android 8.0+** (API 26 or newer)
- **arm64-v8a** devices
- **6 GB+ RAM**
- **About 14.8 GB free storage** on first launch (2.95 GiB download + 11.39 GiB extracted + 512 MB safety margin). Low storage shows a clear warning before anything is downloaded.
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
- **Store:** DeskDroid Store — built-in ARM64 catalog with SHA-256-verified bundles
- **Copyright:** © 2026 **Bhavesh Rathod**. All DeskDroid 11 branding, desktop design, Office suite, Store, installer APK and release assets are created and maintained by Bhavesh Rathod.

<div align="center">

**Made with ❤️ for Android by Bhavesh Rathod**

</div>
