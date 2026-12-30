# TechTink.ir RefurbQA — Technician & User Guide

Welcome to the official guide for **TechTink.ir RefurbQA (`v0.2.1 Beta`)**.

---

## 1. Installation & First Launch

### Single-File Mode (Recommended)
1. Download the single **`TechTinkQA.exe`** from the [Latest Release](https://github.com/mjflare/techtink-qa-releases/releases/latest).
2. Double-click `TechTinkQA.exe` anywhere on Windows (`Desktop`, `Downloads`, or USB drive). It detects whether your system is **AMD64 (`x64`)**, **ARM64**, or **32-bit `x86`**, extracts the matching native binary once to `%LOCALAPPDATA%\TechTink\RefurbQA\bin\<arch>\`, and launches it natively.
3. Accept the **Administrator (UAC)** prompt. Kernel sensor drivers (`LibreHardwareMonitor` / `PawnIO`), `smartctl`, and battery IOCTL queries require elevated privileges.
4. Cached tool packs, native binaries, and exported reports are stored automatically under:
   ```text
   %LOCALAPPDATA%\TechTink\RefurbQA\
     ├── bin\<arch>\  (unpacked native executable for your CPU)
     ├── tools\       (downloaded diagnostic helpers)
     └── Reports\     (default HTML / JSON / CSV report output)
   ```

### Portable USB Folder Mode (100% Offline)
If you want a pre-loaded USB stick for offline workshops with zero internet dependency:
1. Place `TechTinkQA.exe` in a folder (for example `D:\RefurbQA\`).
2. Create a `tools\` directory directly alongside it (`D:\RefurbQA\tools\`) and extract `core-tools.zip`, `prime95.zip`, `furmark.zip`, and `backgrounds.zip` directly into `tools\`.
3. Whenever a `tools\` folder exists next to the `.exe`, RefurbQA uses that local folder instead of `%LOCALAPPDATA%`.

---

## 2. Signing In & Unlocking (`qa.techtink.ir`)

TechTink.ir RefurbQA requires an active browser login session to prevent unauthorized use:
1. Launch `TechTinkQA.exe`. You will see the **Persian sign-in gate**.
2. Click the button to open **[qa.techtink.ir](https://qa.techtink.ir)** in your browser and sign in with your TechTink account (buyers receive access during the 3-day inspection window after order delivery, or whenever enabled by an administrator).
3. On the web portal, click **Launch / Connect RefurbQA** (registers and triggers `techtinkqa://pair?...`) or enter the 6-character pairing code shown in the portal.
4. **Automatic Logout Lock:** If you sign out of your TechTink browser session, the desktop app detects the revocation on its next sync heartbeat, stops any active stress tests, and locks back to the sign-in screen.

---

## 3. Running Key Hardware Tests

### 1-Hour Battery Video Playback Endurance Test
Located under **Battery Report**:
1. Refresh **Win32 IOCTL Telemetry** to inspect Design Capacity, Full Charge Capacity, Health %, Wear %, and Cycle Count.
2. **Unplug the laptop's AC charger** so the system runs strictly on battery power.
3. Choose the target duration (default: **`60 min (1 Hour Standard)`**; `15m`, `30m`, `90m`, and `2h` presets are also available).
4. **Calibrate ~200 nit Brightness (Default On):** RefurbQA automatically detects display brightness control (`WMI` internal panel or `DDC/CI`) and `DXGI` peak luminance (`250`/`300`/`400`/`500 nit` presets), sets screen brightness to the ~200 nit industry baseline before starting, and **restores your original brightness** on pause, stop, or completion.
5. Choose your playback source & audio settings:
   - Default verified **1080p H.264 + AAC Audio** stream (`https://media.w3.org/2010/05/sintel/trailer_hd.mp4`) — plays live with synced stereo audio (or click **Cache Offline (14 MB)** to save locally under `tools\video\` with live progress).
   - Or click **Browse Local Video...** (`.mp4`/`.wmv`/`.mkv`/`.mov`) or **Built-in 1080p Loop** (zero-network GPU motion canvas), and adjust **Mute / Audio Volume (%)** as needed.
6. Click **Start 1-Hour Video Playback Test** (optionally toggle **Fullscreen Video Player** for realistic customer viewing load).
   - RefurbQA automatically prevents screen sleep/dimming while running.
   - Every 2 seconds it samples Win32 battery discharge (`mWh`, `%`, `mW`, `mV`) and plots the live discharge curve.
   - **Real Capacity Verification:** Integrates actual hardware power ($\int P \cdot dt$) divided by observed `%` drop to compute **Real Measured Full Capacity (`mWh` & health %)** vs. the **BMS Reported Capacity**, exposes over-reporting/phantom BMS capacity (`Warn`), computes **Estimated Playback Time** using the **Real Capacity** alongside the BMS claim, and writes the comparison into the exported HTML/JSON QA certificate.

### CPU Stress, TjMax & Throttling
Located under **CPU Stress**:
- Use **Prime95** (`Small FFTs` / `Blend`, auto-downloaded if missing) or the built-in **Native Rust FPU Burn**.
- Monitor live **CPU Package Temperature**, **TjMax Headroom**, **Clock (MHz)**, **Package Power (W)**, and explicit **Thermal Throttling** / **Power Throttling** indicators.

### GPU Stress (FurMark + `memtest_vulkan`)
Located under **GPU Stress**:
- Run **FurMark OpenGL** or **Vulkan** presets (auto-downloadable via the **Download FurMark + GPU Pack** button) alongside **Artifact Scanner** and live GPU temperature/clock/load readout.

### Display Ghosting (`TestUFO`) & Sharpness
Located under **Display & Ghosting**:
- Launches authentic **Blur Busters TestUFO** (`testufo.com/ghosting`, `framerate`, `mprt`, `frameskipping`) in a clean Edge/Chrome app window (stop CPU/GPU stress first for clean VSYNC lock).
- Includes an offline **Text Sharpness Checker** with ClearType / grayscale / font-size inspection.

### Precision Touchpad, ThinkPad Nibble & Touchscreen
- **Touchpad & Nibble:** Uses isolated RawInput so only genuine integrated touchpads/nibbles trigger touchpad QA pass states (external USB/Bluetooth mice are ignored for QA activation). Tracks real simultaneous touch contacts and prevents accidental OS browser/shortcut triggers while testing.
- **Touchscreen:** Draw across the **X + Box** target tiles; once all pattern tiles are hit, the test completes automatically and marks **PASS**.

### Audio & Biometrics
- **Audio:** Uses `Crab Rave` (`tools\audio\crabrave.mp3` with built-in synth fallback) with live **Left / Right / Both** switching, L↔R pan slider, and **0–100%** volume control.
- **Biometrics & IR Cameras:** Lists detected fingerprint sensors, Windows Hello IR cameras, `WbioSrvc`/`NgcSvc` status, and available sign-in options safely without crashing on unsupported IR camera formats.

### Wallpaper, Lock Screen & Report Export
- **System / Overview:** Apply resolution-matched **TechTink Backgrounds** (`Pictures\TechTink Backgrounds`) with 30-minute shuffle, lock-screen background, and small desktop icons.
- **Report Tab:** Choose any custom output folder and export **HTML Certificate + JSON + CSV** containing all test stations, peak stress telemetry, SMART health, and 1-hour battery playback endurance results.

---

## 4. Built-in OTA App Updater & Cache Management

Open the **Module Updates** tab at any time to:
- **Application OTA Update (`TechTinkQA.exe`):** Automatically checks `mjflare/techtink-qa-releases` on startup (or manually via **Check for App Update**) for newer versions or hotfix builds, downloads `TechTinkQA.exe` over WinHTTP with PE & SHA-256 verification, and cleanly replaces/restarts the universal app.
- Check GitHub releases & update `LibreHardwareMonitorLib.dll`, `smartctl.exe`, `PawnIO_setup.exe`, or `memtest_vulkan.exe`.
- Re-download any of the four cloud asset packs (`core-tools`, `prime95`, `furmark`, `backgrounds`) directly into your local `tools\` cache.

---

## 5. CLI / Verification Options

```powershell
# Run hardware & report self-test without GUI
TechTinkQA.exe --selftest --no-admin
```
