# Changelog

All notable changes and binary releases for **TechTink.ir RefurbQA** are documented in this file.
Official release binaries are published exclusively at [mjflare/techtink-qa-releases/releases](https://github.com/mjflare/techtink-qa-releases/releases).

---

## [v0.2.4-beta] — 0.2.4 Beta (2026-12-30)

### Cloud Sync & Reporting Improvements

- **Automatic Site Upload on Report Export**
  - Clicking **Export HTML Certificate + JSON + CSV** inside RefurbQA now automatically uploads the full exported `QaReportBundle` JSON along with **Technician Notes** (`technician_notes` at both top-level and inside `report`) to `POST /api/qa/sessions/{code}/report`.
  - Added live cloud sync status confirmation directly below the export controls (`Synced exported report & technician notes to TechTink.ir...`), while still respecting the OEM product key redaction setting.

---

## [v0.2.3-beta] — 0.2.3 Beta (2026-12-30)

### Bug Fixes & Typography Improvements

- **Persian Typography Rendering Fix**
  - Replaced separated `rooyin_bold` display glyphs on Persian brand titles, login lock screen headings, and the splash slogan with crisp, smoothly connected Windows Segoe UI Bold (`segoeuib.ttf`) / Tahoma Bold glyphs (`persian_font`).
  - Added Tahoma/Segoe Persian fallback fonts to `FontFamily::Monospace` so Persian text stays readable even in monospace diagnostic previews.
  - Removed double visual-RTL conversion on Windows GDI `TextOutW` sharpness samples so Uniscribe shapes and orders Persian text natively.
  - Replaced the hardcoded `v0.1 Beta` splash screen footer string with the live `APP_VERSION_DISPLAY` version string.

---

## [v0.2.2-beta] — 0.2.2 Beta (2026-12-30)

### Highlights & New Features

- **Wi-Fi & Bluetooth Module Power Control + Auto-Enable Prompt**
  - Detects when Wi-Fi or Bluetooth hardware radios are turned OFF or disabled (combining Windows WinRT `Radio` API, `NetAdapter`, `WlanApi`, and PnP `Get-PnpDevice`, filtering out unplugged phantom BT peripherals).
  - Automatically prompts the user via an in-app modal dialog & banner to turn OFF/disabled modules ON before wireless scanning.
  - Added dedicated **Turn Wi-Fi On / Off** and **Turn Bluetooth On / Off** switches right inside **Wi-Fi & Bluetooth** (`Windows.Devices.Radios.Radio.SetStateAsync` + `WlanSvc`/`bthserv`/`NetAdapter`/`PnpDevice` fallback + auto re-scan).

---

## [v0.2.1-beta] — 0.2.1 Beta (2026-12-30)

Usability & clipboard release for browser pairing tokens.

### Highlights & New Features

- **Session Token Paste Button & Native Win32 Clipboard Support**
  - Added a dedicated **`جایگذاری` (Paste)** button right on the Persian browser-login lock screen and a **`Paste`** button in the **TechTink Account & Cloud Sync** modal (`extract_session_code_from_paste` supports raw session codes, full URLs with `?session=`/`?code=`, and `techtinkqa://` deep links, auto-connecting on valid tokens).
  - Wired full native Windows clipboard reading & writing (`OpenClipboard` / `GetClipboardData(CF_UNICODETEXT)` / `SetClipboardData`) into `egui_sw`, enabling `Ctrl+V` paste and `Copy Code` across the entire UI.

---

## [v0.2.0-beta] — 0.2 Beta (2026-12-30)

Feature release adding Over-The-Air self-updates, fullscreen 1080p H.264+AAC video battery endurance testing, ~200-nit brightness calibration, real measured battery capacity vs. BMS comparison, and layout fixes.

### Highlights & New Features

- **Over-The-Air (OTA) Self-Updating Application (`TechTinkQA.exe`)**
  - Added automatic startup update checks and manual one-click **OTA App Self-Updater** inside **Module Updates** + a header **`Update`** notification pill whenever a newer release or hotfix build is published to [`mjflare/techtink-qa-releases`](https://github.com/mjflare/techtink-qa-releases/releases).
  - Downloads universal `TechTinkQA.exe` over native WinHTTP with live MB/% progress, strictly validates PE binary headers and **SHA-256** digest via Windows `bcrypt.dll` (`expected_sha256` from GitHub API / `SHA256SUMS.txt`), atomically replaces the running universal executable after exit, and automatically relaunches the updated version.
  - Launcher (`techtink_launcher`) now prefers embedded version-matched per-arch binaries cleanly and forwards `--launcher-exe` across UAC elevation.

- **Fullscreen 1-Hour Battery Video Playback Test, 200-nit Brightness & Real Capacity Verification**
  - Automatically launches into **fullscreen theater mode** with a two-row translucent **Live Telemetry HUD** (`LIVE`/`PAUSED`, elapsed/target timer, real playback runtime estimate, wattage draw, voltage, `Real ∫P·dt mWh` vs `BMS Δ mWh`, `Real Cap` vs `BMS`, CPU/GPU load & °C, fan RPM/PWM, brightness, and stream/audio controls).
  - Pre-configured with a verified **1080p H.264 + AAC Stereo Audio** stream (`Sintel Trailer` via `https://media.w3.org/2010/05/sintel/trailer_hd.mp4`), editable stream URL field, **Cache Offline (14 MB)** WinHTTP downloader (`tools\video\`), local `.mp4`/`.wmv`/`.mkv` picker, and **Built-in 1080p Motion Video Loop** fallback with synced Media Foundation + **CPAL** stereo audio playback.
  - **Industry-Standard ~200 nit Screen Brightness Calibration:** Automatically probes display peak luminance (`IDXGIOutput6::MaxLuminance` + `WmiMonitorBrightness` internal laptop panel / `dxva2.dll` DDC/CI fallback), locks display brightness to **~200 nits** (`67%` on standard `300 nit` panels, plus `250/300/400/500 nit` presets & slider) during testing, and **automatically restores original brightness** on pause, stop, completion, or exit.
  - **Real Measured Capacity vs. BMS Comparison:** Integrates hardware `IOCTL_BATTERY_QUERY_STATUS.Rate` power draw ($\int P\,dt$) over the test window (`>= 2%` drop), divides by observed `%` State-of-Charge drop to compute **Real Measured Full Capacity (`mWh` & health %)** instead of trusting potentially drifted BMS firmware reports, computes playback runtime from **Real Capacity** alongside **BMS Claimed Runtime**, and highlights over-reporting (`phantom capacity`) vs accurate batteries.

- **Clean Two-Row Apple-Style Header Bar**
  - Separated top brand/controls cleanly from the live device identity & `CPU`/`GPU`/`FAN`/`QA` telemetry strip with narrow-window wrapping so header controls and telemetry badges never overlap.

---

## [v0.1.0-beta] — 0.1 Beta (2026-12-28)

First public beta release of the unified **TechTink.ir RefurbQA** Windows diagnostic suite and cloud companion.

### Highlights & New Features

- **Single-File Universal Native Dispatcher & On-Demand Asset Cache**
  - Single **`TechTinkQA.exe`** (~7.9 MB) embeds Deflate-compressed **native binaries for all 3 architectures (`AMD64`, `x86`, `ARM64`)**, detects the host OS architecture at runtime (`IsWow64Process2` + Win7 fallback), unpacks and executes the exact native binary into `%LOCALAPPDATA%\TechTink\RefurbQA\bin\<arch>\`, and embeds `TechTink.ico` + PE version resources across executable, taskbar, titlebar, and Alt+Tab.
  - Standalone runs automatically cache heavy tool packs under `%LOCALAPPDATA%\TechTink\RefurbQA\tools\`, while traditional portable USB bundles (`bin\<arch>\` + `tools\` alongside `TechTinkQA.exe`) remain 100% supported.
  - Native Windows **WinHTTP streaming downloader** with live byte/MB progress bars across all screens (`CPU Stress`, `GPU Stress`, `Audio`, `Wallpapers`, `Module Updates`, and global footer), automatic `qa.techtink.ir` -> GitHub Releases fallback, safe `lhm_probe` stop/restart, and automatic post-extraction SMART & audio refresh.

- **Initial Battery Video Playback Framework**
  - Added the 1-hour video playback drain test in the **Battery Report** tab (`15m`, `30m`, `60m`, `90m`, and `2h` presets) sampling Win32 `IOCTL_BATTERY_QUERY_STATUS` every 2 seconds without UI stutter, keeping the display awake via `SetThreadExecutionState`, guarding against AC charger connections mid-run, and plotting the live `%` discharge curve for the HTML/JSON/CSV QA certificate.

- **Cloud Auth Gate & Real-Time Web Sync (`qa.techtink.ir`)**
  - Persian browser-login lock screen preventing unauthorized app execution until verified via `qa.techtink.ir` (`techtinkqa://` protocol deep link or 6-character pairing code).
  - Enforces browser-session validity on every sync tick and automatically locks the app and stops active stress tests if the user logs out on the website.
  - Supports forwarding CLI/protocol arguments cleanly across UAC Administrator elevation.

- **Hardware QA Stations (Multi-Arch `x64` / `x86` / `ARM64`)**
  - **UI & Branding:** Apple-inspired dark workspace, 2-second splash intro, default fullscreen mode, F11 toggle, quit confirmation prompt, and live CPU/GPU/Fan sensor header always visible.
  - **Input Testing:** Low-latency RawInput Precision Touchpad with true multi-touch finger counter & mouse isolation, ThinkPad Nibble/TrackPoint hardware detection, OS shortcut guard (`Ctrl+W/R`, `Win` hotkeys blocked while testing), and `X + Box` fullscreen touchscreen tile verification with auto-pass completion and Windows 10/11 edge-swipe gesture suppression (`Widgets` / `Notification Center` disabled while fullscreen).
  - **Stress, Thermal & Fan Control:** Embedded **Prime95** + native Rust FPU burn with `TjMax` estimation + **Thermal** & **Power Throttling** flags; **FurMark** + `memtest_vulkan` VRAM stress; manual **Fan PWM / RPM** override & `PawnIO` / `LibreHardwareMonitor` bridge.
  - **Display & Audio:** Live **Text Sharpness Checker**, official **Blur Busters TestUFO** (`ghosting`, `framerate`, `mprt`, `frameskipping`) launcher with load/Hz sanity warnings; real **Crab Rave** audio file + synth fallback with live `Left` / `Right` / `Both` switching, L↔R balance slider, and `%` volume control.
  - **Platform, Biometrics & Reporting:** Biometric hardware presence & Windows Hello capability inventory (`Wbio` + IR camera crash hardening), SMART health (`smartctl` JSON + `256 MB` sequential read benchmark), SMBIOS/BIOS/TPM/MSDM audit, resolution-matched TechTink wallpaper + lock-screen + small-icons setup, and self-contained HTML/JSON/CSV QA certificate export.
