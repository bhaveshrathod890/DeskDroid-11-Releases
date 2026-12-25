# DeskDroid 11 — Releases (v1.0.0)

**DeskDroid 11 — Created & Developed by Bhavesh Rathod**

Tiny cloud-installer APK plus the complete Windows 11-inspired XFCE desktop archive for
arm64 Android (Android 8.0+): resumable downloads, SHA-256 verification, streaming
installation into app storage, and full-screen noVNC boot.

## Download — v1.0.0

| Asset | Size | SHA-256 |
|---|---|---|
| [`DeskDroid-11.apk`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk) | 3.2 MB (3355770 bytes) | `5aba2ddb0e4900b802a1a1382de47da5bc0e99caaff9d8aa55ca232690359108` |
| [`manifest.json`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/manifest.json) | 572 B (572 bytes) | `cfacc974be335ad3eac2dd335402487ef42166b6b99df700a59e2f3a8ae134cc` |
| [`deskdroid11-os.tar.zst.part01`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/deskdroid11-os.tar.zst.part01) | 1.76 GB (1887436800 bytes) | `adb343e59f1de1b4d27460e7028ef0d931bbb96db873579dffb88f620a3fe9fd` |
| [`deskdroid11-os.tar.zst.part02`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/deskdroid11-os.tar.zst.part02) | 1.20 GB (1283593705 bytes) | `8db27f62a9634a32134e1351ce36bc07a47efb2d573934cb069372d0ba4ef510` |

- `DeskDroid-11.apk` is the standalone installer/installer APK.
- `deskdroid11-os.tar.zst` is split into 2 parts of up to 1800 MiB (last part may be smaller).
  Concatenating the parts in numeric order reconstructs the zstd-compressed tar archive
  (3,171,030,505 bytes compressed, 12,229,550,080 bytes uncompressed).
- `manifest.json` lists the version, total sizes, and the exact byte size + SHA-256 of every part.
  The APK fetches this file on first launch and verifies every downloaded part against it.

Direct manifest URL used by the app:
`https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/manifest.json`

## Install

1. Download [`DeskDroid-11.apk`](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.0.0/DeskDroid-11.apk) and install it on an arm64 Android 8.0+ phone
   (allow installing from unknown sources if prompted).
2. Open **DeskDroid 11** and keep an internet connection for the first launch.
3. The app checks free phone storage with `StatFs`, fetches `manifest.json` from this release,
   downloads all parts with HTTP Range resume, verifies each part's SHA-256, and
   stream-decompresses the zstd archive directly into its private app storage.
4. When installation finishes it starts **Xtigervnc (1920×864)** + **websockify** + an **XFCE4**
   desktop inside proot and opens it full-screen through noVNC.

**Storage needed on first launch:** about **14.8 GB** free
(2.95 GB download + 11.39 GB extracted + 512 MB safety margin).
If storage is low, the app stops before downloading and shows a clear warning.
If the connection drops mid-part, tap **Retry** — the download resumes from the last saved byte.

## What's in the desktop archive

- Ubuntu 24.04 LTS rootfs with XFCE4, Windows 11-inspired dark glass theme, icons, themes
  and the DeskDroid 11 Bloom wallpaper
- DeskDroid Office suite in `/opt/DeskDroid-Office` and branded launchers in `/root/Desktop`
- Desktop apps, games, PC Store, settings and phone-storage shortcuts
- Xtigervnc (`Xtigervnc`), noVNC (`/usr/share/novnc`) and websockify
- proot-based boot — no root required
- APK build/source folders, `proc`, `sys`, `dev`, apt archives, user cache and temp files are excluded

## Manual verification (optional)

Download `manifest.json` and every `.part*` file into one directory:

```bash
sha256sum deskdroid11-os.tar.zst.part*
# Compare with the SHA-256 values in manifest.json / the table above.

cat deskdroid11-os.tar.zst.part* > deskdroid11-os.tar.zst
zstd -t deskdroid11-os.tar.zst
```

The parts are `deskdroid11-os.tar.zst.part01` through `deskdroid11-os.tar.zst.part02`. Their sizes add up to
exactly **3,171,030,505 bytes**, matching `compressed_size` in the manifest.

## Requirements

- Android 8.0+ (API 26+), **arm64-v8a**
- About 14.8 GB free storage on first launch
- Internet connection for the first launch

## Credit

**DeskDroid 11 — Created & Developed by Bhavesh Rathod**
