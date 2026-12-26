<div align="center">

# DeskDroid 11

### Windows 11-style Linux desktop on Android — single APK, no Termux app, no companion apps

**Created & Developed by Bhavesh Rathod**

[![Release](https://img.shields.io/badge/Release-v1.1.7-0078D4?style=for-the-badge&logo=github)](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/tag/v1.1.7)
[![APK](https://img.shields.io/badge/Download-DeskDroid--11.apk-0f7b0f?style=for-the-badge&logo=android)](https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.1.7/DeskDroid-11.apk)
[![Engine](https://img.shields.io/badge/Engine-DeskDroidX11_120_FPS-7c3aed?style=for-the-badge)](#-deskdroidx11-engine-v110)
[![Arch](https://img.shields.io/badge/Arch-arm64--v8a-111111?style=for-the-badge)](#-install)

<br/>

<img src="screenshots/desktop.png" alt="DeskDroid 11 desktop" width="900" />

<br/>

**DeskDroid 11** is a native Android launcher that boots a full Ubuntu + XFCE Windows 11-style desktop inside the app.  
v1.1.7 introduces the custom **DeskDroidX11 Engine**: ARM64 NEON framebuffer rendering, **zero-copy AHardwareBuffer / EGL GPU display path with automatic fallback**, **VirGL + Zink + Turnip Vulkan 1.4** GPU acceleration, a laptop-style trackpad, two-way clipboard sync, and low-latency native PulseAudio — all in one APK.

</div>

---

## What's new in v1.1.7 (10/10 Custom Native DeskDroidX11 Engine Edition)

| Feature | What it does |
|---|---|
| **DeskDroidX11 120 FPS Engine** | Custom JNI renderer (`libdeskdroid_x11.so`, ARM64 NEON, `-O3 -march=armv8-a+simd`) memory-maps Xvfb's 1920x864 framebuffer, detects dirty scanlines with `memcmp`, converts only changed BGRX rows to RGBA, and presents at Choreographer VSYNC (up to 120 FPS). |
| **Zero-Copy AHardwareBuffer + EGL path** | Allocates an Android `AHardwareBuffer` (R8G8B8A8, GPU sampled image / color output) and bridges it to the rootfs GPU pipeline (`deskdroid_x11_gpu_bridge`) over a Unix socket with `SCM_RIGHTS`; Android renders via EGLImage external texture. Automatic fallback to the proven NEON `ANativeWindow` dirty-row path when zero-copy import is unavailable. |
| **VirGL / Zink + Turnip Vulkan 1.4** | Ubuntu rootfs runs `virgl_test_server` (virglrenderer 1.3.0, vtest protocol v4) with `GALLIUM_DRIVER=zink MESA_LOADER_DRIVER_OVERRIDE=zink EGL_PLATFORM=surfaceless`, backed by Turnip Vulkan 1.4 (Adreno) for real GPU-accelerated GL rendering. |
| **Xvfb native display** | `Xvfb :0 -screen 0 1920x864x24 -fbdir` (no VNC/websockify/noVNC layer) — direct framebuffer capture for minimum latency. |
| **Laptop trackpad + gestures** | C XTest daemon (`x11_input_daemon`, Unix socket binary packets, <2 ms path) supports velocity-accelerated cursor, 1-finger tap left click, double-tap+hold drag (move/resize windows), 2-finger tap right click, 2-finger smooth scrolling. |
| **Floating HUD pill** | Trackpad/Direct-Touch toggle, Show/Hide Keyboard, Right-Click, Ctrl/Alt/Esc/Win modifiers, collapsible HUD. |
| **Two-way clipboard sync** | Android `ClipboardManager` <-> Linux X11 clipboard via DeskDroid clipboard bridge (`xclip`/shared files), automatic both directions. |
| **Low-latency native audio** | PulseAudio null sink + `module-simple-protocol-tcp` (48 kHz s16le stereo, `127.0.0.1:4714`) streamed to Android `AudioTrack` (`USAGE_MEDIA`, `PERFORMANCE_MODE_LOW_LATENCY`). |
| **Performance tuning** | XFWM compositor/shadows/fades disabled for instant window response; lean DeskDroidX11 supervisor with watchdog restart. |

## Install

1. Download **DeskDroid-11.apk** from the v1.1.7 release:
   - https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/download/v1.1.7/DeskDroid-11.apk
2. Install the APK (arm64-v8a Android device).
3. Open DeskDroid 11 and let it download the desktop archive parts from the same release (SHA-256 verified, resumable).
4. The Windows 11-style XFCE desktop boots inside the app with the DeskDroidX11 engine.

> First install downloads the full desktop rootfs (split archive parts). Keep enough free storage (the installer checks before download).

## Release assets (v1.1.7)

| Asset | Purpose |
|---|---|
| `DeskDroid-11.apk` | Android launcher / installer / DeskDroidX11 engine client |
| `manifest.json` | Archive metadata + SHA-256 for each part |
| `deskdroid11-os.tar.zst.partXX` | Split compressed Ubuntu desktop rootfs |

## Architecture

```text
Android APK (DeskDroid 11)
  ├─ CloudInstaller (GitHub Releases, Range resume, SHA-256, zstd stream extract)
  ├─ proot Ubuntu 24.04 rootfs
  │   ├─ Xvfb :0 1920x864x24 -fbdir (XWD framebuffer)
  │   ├─ virgl_test_server (virglrenderer 1.3.0) -> Zink -> Turnip Vulkan 1.4
  │   ├─ XFCE4 Windows 11 themed desktop + DeskDroid Office Suite
  │   ├─ x11_input_daemon (XTest, Unix socket packets)
  │   ├─ deskdroid_x11_gpu_bridge (AHardwareBuffer/dma_buf zero-copy bridge)
  │   ├─ PulseAudio null sink -> simple-protocol-tcp 127.0.0.1:4714
  │   └─ DeskDroid clipboard sync daemon (xclip)
  └─ DeskDroidX11 Android client
      ├─ libdeskdroid_x11.so (JNI, ARM64 NEON dirty-row renderer)
      ├─ DeskDroidSurfaceView (Choreographer 120 FPS)
      ├─ TrackpadController + HUD pill
      ├─ ClipboardSync (ClipboardManager <-> shared files)
      └─ NativeAudioPlayer (AudioTrack low latency)
```

## Screenshots

| Desktop | Office | Excel |
|---|---|---|
| ![](screenshots/desktop.png) | ![](screenshots/deskdroid-office.png) | ![](screenshots/deskdroid-excel.png) |

| OneNote | Store | Games Hub |
|---|---|---|
| ![](screenshots/deskdroid-onenote.png) | ![](screenshots/deskdroid-store.png) | ![](screenshots/games-hub.png) |

| Installer |
| ![](screenshots/installer-ui.png)

## Credits

**DeskDroid 11 is Created & Developed by Bhavesh Rathod.**

- Project / releases: https://github.com/bhaveshrathod890/DeskDroid-11-Releases
- Release: https://github.com/bhaveshrathod890/DeskDroid-11-Releases/releases/tag/v1.1.7

## Notes

- This is an advanced compatibility/desktop runtime project. Performance depends on device CPU/GPU, storage speed, and thermal limits.
- The zero-copy AHardwareBuffer path is used when supported by the device/runtime; the engine automatically falls back to the NEON `ANativeWindow` dirty-row renderer.
- Xvfb/virgl provide the Linux desktop display/GPU path inside the proot rootfs; native Android-side presentation is handled by DeskDroidX11.
