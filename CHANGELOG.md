# Changelog

All notable changes and binary releases for **TechTink.ir RefurbQA** are documented in this file.
Official release binaries are published exclusively at [mjflare/techtink-qa-releases/releases](https://github.com/mjflare/techtink-qa-releases/releases).

---

## [v0.1.0-beta] — 0.1 Beta (2026-12-28)

First public beta release of the unified **TechTink.ir RefurbQA** Windows diagnostic suite and cloud companion.

### Highlights & New Features

- **Single-File Standalone Distribution & On-Demand Asset Cache**
  - Slim universal `TechTinkQA.exe` (~5.18 MB) with embedded `RooyinFree` fonts and report branding.
  - Standalone runs automatically cache heavy tool packs under `%LOCALAPPDATA%\TechTink\RefurbQA\tools\`, while traditional portable USB bundles with an adjacent `tools\` folder remain 100% supported.
  - Automatic background fetch for `core-tools.zip` (`LibreHardwareMonitor`, `smartmontools`, `PawnIO`, audio sample) plus 1-click UI downloads for `prime95.zip`, `furmark.zip`, and `backgrounds.zip` with fallback from `qa.techtink.ir` to official GitHub release assets.
  - Runtime native OS architecture detection (`IsWow64Process2`) so universal `x86` `TechTinkQA.exe` launches native `amd64`/`arm64`/`x86` child helpers.

- **1-Hour Battery Video Playback Endurance Test & Runtime Calculator**
  - Added a dedicated video playback drain test in the **Battery Report** tab defaulting to **60 minutes (1 hour)** (with `15m`, `30m`, `60m`, `90m`, and `2h` presets).
  - Supports both a zero-file **Built-in 1080p Motion Video Loop** and custom `.mp4`/`.wmv`/`.mkv`/`.mov`/`.avi` playback via **Windows Media Foundation (`IMFSourceReader`)**, plus a fullscreen theater player overlay.
  - Samples Win32 `IOCTL_BATTERY_QUERY_STATUS` every 2 seconds without UI stutter, keeps the display awake via `SetThreadExecutionState`, guards against AC charger connections mid-run, and calculates:
    - **Estimated Total Playback Time (100% -> 0% at current battery health)**
    - **New-Battery Design Equivalent Time** & **Remaining Time**
    - **Average Power Draw (W)**, **Drain Rate (%/hr)**, and live **% Discharge Curve**
  - Automatically records results to the `battery` QA station summary and HTML/JSON/CSV certificate.

- **Cloud Auth Gate & Real-Time Web Sync (`qa.techtink.ir`)**
  - Persian browser-login lock screen preventing unauthorized app execution until verified via `qa.techtink.ir` (`techtinkqa://` protocol deep link or 6-character pairing code).
  - Enforces browser-session validity on every sync tick and automatically locks the app and stops active stress tests if the user logs out on the website.
  - Supports forwarding CLI/protocol arguments cleanly across UAC Administrator elevation.

- **Hardware QA Stations (Multi-Arch `x64` / `x86` / `ARM64`)**
  - **UI & Branding:** Apple-inspired dark workspace, 2-second splash intro, default fullscreen mode, F11 toggle, quit confirmation prompt, and live CPU/GPU/Fan sensor header always visible.
  - **Input Testing:** Low-latency RawInput Precision Touchpad with true multi-touch finger counter & mouse isolation, ThinkPad Nibble/TrackPoint hardware detection, OS shortcut guard (`Ctrl+W/R`, `Win` hotkeys blocked while testing), and `X + Box` touchscreen tile verification with auto-pass completion.
  - **Stress, Thermal & Fan Control:** Embedded **Prime95** + native Rust FPU burn with `TjMax` estimation + **Thermal** & **Power Throttling** flags; **FurMark** + `memtest_vulkan` VRAM stress; manual **Fan PWM / RPM** override & `PawnIO` / `LibreHardwareMonitor` bridge.
  - **Display & Audio:** Live **Text Sharpness Checker**, official **Blur Busters TestUFO** (`ghosting`, `framerate`, `mprt`, `frameskipping`) launcher with load/Hz sanity warnings; real **Crab Rave** audio file + synth fallback with live `Left` / `Right` / `Both` switching, L↔R balance slider, and `%` volume control.
  - **Platform, Biometrics & Reporting:** Biometric hardware presence & Windows Hello capability inventory (`Wbio` + IR camera crash hardening), SMART health (`smartctl` JSON + `256 MB` sequential read benchmark), SMBIOS/BIOS/TPM/MSDM audit, resolution-matched TechTink wallpaper + lock-screen + small-icons setup, and self-contained HTML/JSON/CSV QA certificate export.
