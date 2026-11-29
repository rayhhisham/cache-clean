# Cache Clean

**Clean the junk. Keep your files.**

Cache Clean is a small, fast, safe disk-space cleaner for Windows 10 and 11.
It scans first, shows exactly what it found and how big each category is, and
only deletes what you tick. Your documents, projects, photos and saves are
never touched.

> Made by **Hisham** · Contact: **rayhhishampc@gmail.com**

---

## Download

**[⬇ Download Cache Clean (Windows 64-bit)](../../releases/latest)**

- Version 1.0.0
- Windows 10 / 11 (64-bit)
- Free
- ~53 MB installer

> **Windows SmartScreen may warn** the first time, because the app is new and
> not yet code-signed. Click **More info → Run anyway**. The app is safe.
>
> Some antivirus tools may flag the installer as *unknown* — this is a false
> positive for new, unsigned apps. It contains no malware.

---

## What it cleans

| Category | What it removes |
|---|---|
| Temp files | `%TEMP%`, `Windows\Temp`, `AppData\Local\Temp` |
| Windows Update downloads | `SoftwareDistribution\Download` (service paused during clean, then restarted) |
| Windows junk | INetCache, crash dumps, error reports, thumbnails, Delivery Optimization |
| Browser caches | Chrome, Edge, Brave and Firefox **cache folders only** |
| Adobe media caches | After Effects / Premiere Pro media and peak files |
| GPU shader caches | D3DSCache and NVIDIA DXCache |
| App caches | Discord and VS Code cache folders |
| Developer caches | npm and pip package caches |
| Windows component cleanup | DISM `StartComponentCleanup` |
| Recycle Bin | Optional, clearly marked **permanent** |

## Safety

- Your documents, projects, photos, videos and game saves are **never touched**.
- It only deletes known cache/temp locations from a **fixed allow-list**.
- Symlinks and junctions are skipped, never followed.
- A category only runs if **you tick it**.
- The Recycle Bin is **off by default** and marked permanent.
- **No telemetry, no ads, no background service, no accounts.**

## Features

- One-click scan with real, measured sizes per category.
- Tick / untick any category — the **"Found X ready to delete"** total updates live.
- A growing **"freed so far"** counter.
- Runs elevated so protected caches can be cleaned too.
- Settings: remember ticked categories, quit after cleaning, keep browser caches.
- Clean, modern, frameless Windows UI. Single window. Lightweight.
- Simple install and a one-click uninstall.

## System requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 Runtime — installed automatically if missing
- Administrator rights (needed for protected cache folders)
- ~90 MB free disk space

## Install

1. Download `CacheClean_Setup.exe`.
2. Run it (accept the SmartScreen prompt if shown).
3. Choose a folder, pick your shortcuts, click **Install**.
4. Launch Cache Clean and press **Scan**.

## Uninstall

Open **Windows Settings → Apps → Installed apps → Cache Clean → Uninstall**, or
run `Uninstall Cache Clean.exe` from `C:\Program Files\Cache Clean`.
Uninstalling removes the program files, shortcuts and registry entry. Your
settings/logs in `%APPDATA%\CacheClean` are left alone.

## Built with

- Python + [pywebview](https://pywebview.flowrl.com/) (WebView2 backend)
- Packaged with PyInstaller

## License

MIT — see [LICENSE](LICENSE).

## Contact

Hisham — **rayhhishampc@gmail.com**

---

*Cache Clean only removes known cache and temporary files. It is not affiliated
with Microsoft, Adobe, Google or NVIDIA.*
