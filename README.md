# Lock Screen Video Player

🌐 **English** | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [简体中文](README.zh.md)

> **Full Compatibility with [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** Our video layer renders strictly underneath `LockApp.exe`'s XAML clock & widget layer, automatically hiding the built-in Flip Clock when `Lock Screen Clock Styler` is active so you can pair 60 FPS video + Weather HUD with your favorite custom clock.

All-in-one **Windows 11 Lock Screen Video Player** with an integrated **HTC Sense / Frutiger Aero** thick-glass Flip Clock, interactive media controls, and 3D Weather & System Telemetry HUD — built as a standalone [Windhawk](https://windhawk.net/) mod with zero external scripts.

🌐 **Website, Live Widget Preview, Support & Feedback:** https://c0dmax.github.io/lock-screen-video-player/

---

![Full HUD Preview](preview_1.webp)

![Minimal Player Bar Mode](preview_2.webp)

## Features
- **60 FPS Hardware-Accelerated Video Wallpaper:** plays `.mp4`, `.webm`, and `.mkv` videos with audio inside `LockApp.exe`, automatically pausing on unlock (0% desktop GPU/CPU) and remembering playback position per video across locks, playlists, and reboots.
- **Folder Playlist Mode:** leave **Video filename** empty to auto-play all videos in `LocalState` (or auto-advance to the next video when the current one ends).
- **3 HUD Display Modes:**
  - **Full HUD:** volumetric **HTC Sense / Frutiger Aero** Flip Clock + 3D Weather & Telemetry HUD.
  - **Minimal Player Bar:** compact bottom capsule (`Prev / Play / Next`, seek bar, timer, mute & volume) that auto-dims after 3s of mouse inactivity and wakes on movement.
  - **Clean Ambient:** pure full-screen video wallpaper with all UI hidden and audio muted.
- **HTC Sense Flip Clock & Media Controls:** animated flip-digit tiles, native locale date, keyboard layout & `CAPS` lock indicators, clickable seek bar, volume slider, and playback buttons directly on the lock screen.
- **3D Weather & Live Glass Effects:** auto-downloads 3D HTC Sense weather icons (`iamBiB/lovelace-htc-flipclock-weather`, MIT), fetches live weather & 4-hour forecast via Open-Meteo, adapts day/night glass tint, and animates raindrops, lightning, snow, wind, and stars on the glass.
- **PC Telemetry & Flexible Layout:** live GPU load/temp, RAM usage, battery status, and network pills. Independently toggle Video, Clock, or Weather HUD, swap Left/Right corners, or move widgets to the Top.
- **Lock Screen Clock Styler Compatibility:** built-in auto-detection keeps the video layer below `WindhawkMacosGlassClockContainer` and hides our Flip Clock automatically when [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) is active.
- **Diagnostic Logging:** optional rolling log (max 2 MB) saved to `LocalState\Logs\lsvp_debug.log` for bug reports.

## Compatibility
- **[Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** The video layer (`ZIndex = 0`) renders strictly below `LockApp.exe`'s XAML clock container (`ZIndex = 15`). By default (`Lock Screen Clock Styler compatibility = Auto`), our built-in Flip Clock hides automatically so there are no duplicate clocks — or you can force Background/Styler mode (`Always`) or keep our Flip Clock (`Off`) in mod settings.

## Setup
1. Install **Lock Screen Video Player** in [Windhawk](https://windhawk.net/) (or compile `lock-screen-video-player.wh.cpp`).
2. Open Explorer or `Win + R` and navigate to:
   ```text
   %LocalAppData%\Packages\Microsoft.LockApp_cw5n1h2txyewy\LocalState
   ```
3. **Copy** (`Ctrl+C` → `Ctrl+V`, do **not** Cut/Move) your `.mp4`, `.webm`, or `.mkv` files into that folder.
4. Leave **Video filename or full path** empty to auto-play all videos in `LocalState`, or enter a specific filename (e.g. `wallpaper.mp4`).
5. Press `Win + L` to lock your screen and enjoy!

## Support & Feedback
- 🌐 **Project Page & Donations:** https://c0dmax.github.io/lock-screen-video-player/
- 🐛 **Bug Reports & Feature Requests:** [Feedback Form](https://tally.so/r/2jrB6M) (you can attach `LocalState\Logs\lsvp_debug.log`)

## Troubleshooting
- **Built-in `Administrator` account:** Windows 11 disables UWP apps (including `LockApp.exe`) on the hidden built-in `Administrator` account by default. Either use a regular user account with administrator privileges, or enable UAC Admin Approval Mode for built-in Administrator and reboot:
  ```powershell
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v FilterAdministratorToken /t REG_DWORD /d 1 /f
  ```
