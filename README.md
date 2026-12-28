# TechTink.ir RefurbQA (`v0.1 Beta`)

Official public distribution repository for **TechTink.ir RefurbQA** — the refurbished laptop hardware diagnostic, stress-testing, and QA certification suite for Windows.

> **Note:** All public releases, downloadable binaries, user guides, and changelogs are published **exclusively** in this repository ([`mjflare/techtink-qa-releases`](https://github.com/mjflare/techtink-qa-releases/releases)).

---

## Downloads — Latest Release (`v0.1.0-beta`)

**[Browse All Release Assets](https://github.com/mjflare/techtink-qa-releases/releases/latest)** | **[View Changelog](CHANGELOG.md)** | **[Read Technician & User Guide](docs/USER_GUIDE.md)**

### Main Standalone Application (Single-File `.exe`)

Download **one file** (~5 MB) — no installer required. Heavy helper packs download automatically on first launch or on demand inside the app and are cached permanently under `%LOCALAPPDATA%\TechTink\RefurbQA\tools\`.

| File | Target Architecture | Recommended For | Direct Download |
| :--- | :--- | :--- | :--- |
| **`TechTinkQA.exe`** | Universal (`x86` host + native `x64`/`ARM64` child helpers) | **Recommended for all laptops** (Win 7 SP1 / 10 / 11) | [Download `TechTinkQA.exe`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/TechTinkQA.exe) |
| `TechTinkQA-amd64.exe` | Native 64-bit (`x86_64`) | Dedicated 64-bit Intel/AMD Windows 10/11 | [Download `TechTinkQA-amd64.exe`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/TechTinkQA-amd64.exe) |
| `TechTinkQA-arm64.exe` | Native ARM64 (`aarch64`) | Snapdragon / Windows on ARM laptops | [Download `TechTinkQA-arm64.exe`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/TechTinkQA-arm64.exe) |
| `TechTinkQA-x86.exe` | Native 32-bit (`x86`) | Legacy 32-bit Windows installations | [Download `TechTinkQA-x86.exe`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/TechTinkQA-x86.exe) |

### Optional / Offline Asset Packs & Checksums

| Archive | Contents | Direct Download |
| :--- | :--- | :--- |
| `core-tools.zip` | LibreHardwareMonitor, smartmontools, PawnIO driver installer, audio test file *(auto-fetched on first login)* | [Download `core-tools.zip`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/core-tools.zip) |
| `prime95.zip` | Embedded Prime95 AVX2/FPU CPU stress binaries (`win32` + `win64`) | [Download `prime95.zip`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/prime95.zip) |
| `furmark.zip` | Embedded FurMark OpenGL/Vulkan GPU stress + `memtest_vulkan` VRAM verifier | [Download `furmark.zip`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/furmark.zip) |
| `backgrounds.zip` | Resolution-matched TechTink desktop & lock-screen wallpaper packs | [Download `backgrounds.zip`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/backgrounds.zip) |
| `SHA256SUMS.txt` | SHA-256 checksums for verifying every binary & archive | [Download `SHA256SUMS.txt`](https://github.com/mjflare/techtink-qa-releases/releases/latest/download/SHA256SUMS.txt) |

---

## Quick Start

1. Download **`TechTinkQA.exe`** from [Releases](https://github.com/mjflare/techtink-qa-releases/releases/latest).
2. Double-click **`TechTinkQA.exe`** and accept the Windows Administrator (UAC) prompt (required for kernel CPU/GPU temperature, fan RPM/PWM control, SMART health, and battery IOCTL telemetry).
3. On the Persian sign-in lock screen, click the browser link to sign in to **[qa.techtink.ir](https://qa.techtink.ir)** — the app unlocks automatically via `techtinkqa://` and streams live diagnostics to your dashboard.
4. `core-tools.zip` is cached automatically in `%LOCALAPPDATA%\TechTink\RefurbQA\tools\` on first unlock so subsequent runs work offline.

---

## Documentation

- **[User & Technician Guide](docs/USER_GUIDE.md)** — Full walkthrough of every QA test station, 1-hour battery video playback endurance testing, offline setup, and report export
- **[Changelog](CHANGELOG.md)** — Version history and feature breakdown
- **[Release Policy](docs/RELEASE_POLICY.md)** — Official release channel & security verification rules
- **[Third-Party Notices](THIRD_PARTY_NOTICES.md)** — Attributions for bundled diagnostic kernels and tools

## System Requirements

- **OS:** Windows 7 SP1, Windows 10, or Windows 11 (`x86`, `x64`, or `ARM64`)
- **Account:** Active TechTink.ir account via [qa.techtink.ir](https://qa.techtink.ir) (3-day buyer verification window after delivery or admin-enabled access)
- **Permissions:** Local Administrator rights recommended for hardware sensors & driver checks
