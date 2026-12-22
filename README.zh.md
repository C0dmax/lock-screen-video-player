# Lock Screen Video Player

🌐 [English](README.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Italiano](README.it.md) | **简体中文**

> **完全兼容 [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler)：** 我们的视频层严格渲染在 `LockApp.exe` 的 XAML 时钟与微件层之下，当检测到 `Lock Screen Clock Styler` 处于启用状态时会自动隐藏内置翻页时钟，让你轻松将 60 FPS 视频壁纸 + 天气 HUD 与喜爱的自定义时钟搭配使用。

一体化 **Windows 11 锁屏视频播放器**，内置厚玻璃质感 **HTC Sense / Frutiger Aero** 翻页时钟、交互式媒体控制条以及 3D 天气与系统遥测 HUD — 作为独立的 [Windhawk](https://windhawk.net/) 模组构建，无需任何外部脚本。

🌐 **官方网站、组件实时预览、支持与反馈：** https://c0dmax.github.io/lock-screen-video-player/

---

![完整 HUD 预览](preview_1.webp)

![极简控制条模式](preview_2.webp)

## 主要功能
- **60 FPS 硬件加速视频壁纸：** 在 `LockApp.exe` 内流畅播放带音频的 `.mp4`、`.webm` 和 `.mkv` 视频，解锁后自动暂停（桌面 GPU/CPU 占用 0%），并在多次锁屏、播放列表切换和重启后记住每个视频的播放进度。
- **文件夹播放列表模式：** 将 **Video filename** 留空即可自动循环播放 `LocalState` 中的全部视频（或在当前视频播完后自动播放下一个）。
- **3 种 HUD 显示模式：**
  - **Full HUD：** 立体 **HTC Sense / Frutiger Aero** 翻页时钟 + 3D 天气与系统遥测 HUD。
  - **Minimal Player Bar：** 紧凑底部胶囊控制条（`Prev / Play / Next`、进度条、计时器、静音与音量），鼠标无操作 3 秒后自动变暗，移动鼠标即唤醒。
  - **Clean Ambient：** 纯净全屏视频壁纸，隐藏全部界面并静音。
- **HTC Sense 翻页时钟与媒体控制：** 动画翻页数字、系统本地化日期、输入法布局与 `CAPS` 大小写指示、可点击进度条、音量滑块及播放控制按钮，直接在锁屏界面操作。
- **3D 天气与玻璃实时动态特效：** 自动下载 3D HTC Sense 天气图标（`iamBiB/lovelace-htc-flipclock-weather`，MIT），通过 Open-Meteo 获取实时天气与未来 4 小时预报，昼夜自适应毛玻璃色调，并在玻璃表面呈现雨滴、闪电、雪花、微风和星空动画。
- **PC 遥测监控与灵活布局：** 实时显示 GPU 负载/温度、内存占用、电池状态与网络状态。可独立开关视频、时钟或天气 HUD，自由互换左右角落或将组件移至顶部。
- **兼容 Lock Screen Clock Styler：** 内置自动检测可将视频层保持在 `WindhawkMacosGlassClockContainer` 之下，并在启用 [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) 时自动隐藏内置翻页时钟。
- **诊断日志：** 可选滚动日志（最大 2 MB），保存于 `LocalState\Logs\lsvp_debug.log` 以便提交 Bug 报告。

## 兼容性
- **[Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler)：** 视频层（`ZIndex = 0`）严格渲染在 `LockApp.exe` 的 XAML 时钟容器（`ZIndex = 15`）下方。默认情况下（`Lock Screen Clock Styler compatibility = Auto`），内置翻页时钟会自动隐藏以避免时钟重叠；你也可以在模组设置中强制启用 Background/Styler 模式（`Always`）或保留内置翻页时钟（`Off`）。

## 安装步骤
1. 在 [Windhawk](https://windhawk.net/) 中安装 **Lock Screen Video Player**（或手动编译 `lock-screen-video-player.wh.cpp`）。
2. 打开文件资源管理器或按 `Win + R`，前往以下目录：
   ```text
   %LocalAppData%\Packages\Microsoft.LockApp_cw5n1h2txyewy\LocalState
   ```
3. 将你的 `.mp4`、`.webm` 或 `.mkv` 视频**复制**（`Ctrl+C` → `Ctrl+V`，请勿剪切/移动）到该文件夹中。
4. 将 **Video filename or full path** 留空即可自动播放 `LocalState` 中的所有视频，或输入指定文件名（例如 `wallpaper.mp4`）。
5. 按下 `Win + L` 锁定屏幕即可体验！

## 支持与反馈
- 🌐 **项目主页与赞赏：** https://c0dmax.github.io/lock-screen-video-player/
- 🐛 **Bug 报告与功能建议：** [反馈表单](https://tally.so/r/2jrB6M)（可附带 `LocalState\Logs\lsvp_debug.log`）

## 故障排查
- **内置 `Administrator` 账户：** Windows 11 默认在隐藏的内置 `Administrator` 账户下禁用 UWP 应用（包括 `LockApp.exe`）。请改用具有管理员权限的普通用户账户，或为内置 Administrator 启用 UAC 管理员批准模式并重启电脑：
  ```powershell
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v FilterAdministratorToken /t REG_DWORD /d 1 /f
  ```
