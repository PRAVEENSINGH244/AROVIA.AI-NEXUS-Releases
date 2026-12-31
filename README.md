<div align="center">

# AROVIA.AI Nexus — Official Releases

**Integrated Project Launcher** — *A New Path to Growth*

[https://img.shields.io/badge/Latest%20Release-v1.9.0%20(Build%2010]-0E204C?style=for-the-badge)
[https://img.shields.io/badge/Android-APK%20Download-3DDC84?style=for-the-badge&logo=android&logoColor=white]
[https://img.shields.io/badge/Windows-Setup%20EXE-0078D6?style=for-the-badge&logo=windows&logoColor=white]
[https://img.shields.io/badge/Released-31%20Dec%202026-22BDDE?style=for-the-badge]

Official public download and **auto-update** channel for **AROVIA.AI Nexus** on **Android** and **Windows PC**.

[**⬇ Download Latest Release**](../../releases/latest)

</div>

---

## Downloads

Visit the [**Releases**](../../releases/latest) page and choose the installer for your device:

| Platform | Asset Name | Type | Notes |
| :--- | :--- | :--- | :--- |
| **Android** | `AROVIA.AI.Nexus.v1.9.0.apk` | Mobile & Tablet App | Android 5.0+ (API 21+) |
| **Windows PC** | `AROVIA.AI.Nexus.Setup.v1.9.0.exe` | Desktop Installer | Windows 10 / 11 (64-bit) with shortcuts |
| **Auto-Update** | `version.json` | Metadata | Used internally by the in-app updater |

---

## What's New in `v1.9.0` (Build 10)

### Windows Desktop Release
- **Native Windows Desktop App (`.exe`):** Launch all your connected web portals on PC powered by Microsoft Edge **WebView2**.
- **Enterprise Workspace Dashboard:** Fixed deep-navy sidebar, top toolbar with real-time server search, custom vector hero banner with live server stats, and hover-reactive multi-column server cards.
- **Window & Branding Polish:** Transparent app icon (no white background) and **`AROVIA.AI Nexus | v1.9.0`** title bar.
- **Direct File Downloads:** PDF, Excel, CSV, Word, and ZIP exports save directly to your `Downloads` folder with a clickable **OPEN** button.
- **Keyboard Shortcuts:** `F5` to reload • `Esc` to exit full-screen mode.

### Shared & Mobile Improvements
- **Dual Auto-Updater:** Checks this repository seamlessly for both Android (`.apk`) and Windows (`Setup.exe`) updates.
- **Auto Splash Screen:** 5-second branded splash screen opens directly to your server list.
- **Exit Confirmation:** Prompts `YES` / `NO` before exiting.
- **Minimized Full-Screen Icon:** Compact, low-opacity (`20%`) exit icon keeps underlying page controls unobstructed.
- **Notifications Center:** Header bell icon with unread indicator for app updates and server changes.
- **Auto Project Logos:** Automatically fetches each project's `favicon.ico` (globe fallback).
- **UI Fixes:** Icon-only Refresh button, `SafeArea` fix for bottom sheets after full-screen exit, and cleaner footer.

---

## Installation Guide

### Android (Phone / Tablet)
1. Download **`AROVIA.AI.Nexus.v1.9.0.apk`** from the latest release.
2. Open the downloaded file to start installation.
3. If prompted, enable **Install unknown apps** for your browser or file manager.
4. Launch **AROVIA.AI Nexus**, tap the **Settings** gear icon, and add your project server URLs.

### Windows PC (10 / 11)
1. Download **`AROVIA.AI.Nexus.Setup.v1.9.0.exe`** from the latest release.
2. Double-click the setup file to install (if SmartScreen appears, click **More info → Run anyway**).
3. Launch **AROVIA.AI Nexus** from your **Desktop** or **Start Menu** shortcut.

> **Prerequisite:** Microsoft Edge **WebView2 Runtime** (pre-installed on most Windows 10/11 computers).

---

## Automatic Updates

AROVIA.AI Nexus automatically checks this repository for newer versions:

| Platform | Manual Check Path | Update Behavior | Data Safety |
| :--- | :--- | :--- | :--- |
| **Android** | **Manage Servers → CHECK UPDATE** or **Notifications Bell** | Downloads `.apk` with live progress & opens installer | Saved servers preserved |
| **Windows** | **Sidebar → Check Updates**, **Manage Servers → CHECK UPDATE**, or **Bell** | Downloads `Setup.exe`, installs silently & auto-restarts | Saved servers preserved in `%APPDATA%` |

---

## Release History

| Version | Build | Date | Summary |
| :--- | :---: | :--- | :--- |
| **`v1.9.0`** | `10` | 31 Dec 2026 | Windows Desktop `.exe`, Enterprise Dashboard UI, transparent icon, title bar, dual auto-updater |
| **`v1.8.0`** | `9` | 31 Dec 2026 | Auto-splash, exit dialog, minimized full-screen icon, notifications bell, auto-favicons, SafeArea fix |
| **`v1.7.0`** | `8` | 28 Dec 2026 | Official AROVIA.AI logo, light cyan splash theme, permissions & tappable download notifications |
| **`v1.6.0`** | `7` | 28 Dec 2026 | Native Android `DownloadManager` + `blob:`/`data:` exports, status dots, fixed footer |

---

## FAQ

- **Will updating erase my saved servers?**
  No. All configured server addresses and notification logs are stored outside the app binaries and remain intact across every update.
- **Why does SmartScreen / "Unknown apps" prompt appear?**
  Internal/direct releases are distributed outside the Play Store and Microsoft Store. Click **More info → Run anyway** (Windows) or allow **Install unknown apps** (Android).
- **Is an internet connection required to use saved LAN/Static-IP servers?**
  No. Internet is only needed when checking for app updates.

---

<div align="center">

Designed & Developed By : **AROVIA.AI**

</div>
