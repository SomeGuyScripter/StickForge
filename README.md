<div align="center">

<img src="src/StickForge.App/Assets/Square150x150Logo.scale-200.png" alt="StickForge" width="120" />

# StickForge

**VR controller stick drift correction for SteamVR — Windows 11 · WinUI 3 · .NET 10**

[English](#-english) · [Русский](#-русский)

[![Windows 11](https://img.shields.io/badge/Windows-11%20x64-0078D4?logo=windows11&logoColor=white)](#)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](#)
[![C#](https://img.shields.io/badge/C%23-WinUI%203-512BD4?logo=csharp&logoColor=white)](#)
[![SteamVR / OpenVR](https://img.shields.io/badge/SteamVR-OpenVR-1b2838?logo=steam&logoColor=white)](#)
[![ALVR](https://img.shields.io/badge/ALVR-bridge-2f7d32)](#)
[![Tests](https://img.shields.io/badge/tests-545%2F545-brightgreen)](#)
[![Build](https://img.shields.io/badge/build-0%20errors%20%2F%200%20warnings-brightgreen)](#)

</div>

---

## 🇬🇧 English

**StickForge** is a Windows app that fixes analog stick drift of VR controllers (tested with
Meta Quest 3 through ALVR + SteamVR, but it works with any SteamVR headset/controller driver).
It intercepts the raw analog stick input, analyses it, compensates physical drift and passes
only the corrected coordinates to SteamVR / the game. Buttons, triggers, grip, touch/click,
tracking, pose and haptics are left untouched.

### ⚙️ How it works

```mermaid
flowchart LR
    A["VR controllers"] --> B["Input bridge<br/>SteamVR driver or ALVR bridge"]
    B -- "TCP 127.0.0.1:39531<br/>raw X/Y (36 bytes)" --> C["StickForge<br/>median → One Euro → drift compensation<br/>→ dead zone 1 → hold zone 2"]
    C -- "corrected X/Y (32 bytes)" --> B
    B --> D["SteamVR → game"]
    E["SteamVR OpenVR<br/>(read-only observation)"] -. "live sticks for charts" .-> C
```

1. **Input bridge** — raw stick X/Y values are sent to StickForge over loopback TCP
   (`127.0.0.1:39531`, 36-byte request / 32-byte response, magic `SFR1`). Either bridge is enough:
   - **SteamVR input driver** `driver_stickforge.dll` (`integration/steamvr`) — a regular external
     SteamVR server driver. It hooks `IVRDriverInput` in `vrserver.exe` (MinHook) and replaces the
     stick axes in `UpdateScalarComponent`. Works with any headset and any controller driver; ALVR
     is not required.
   - **ALVR bridge** (`integration/alvr`) — a patched ALVR server driver (`stickforge_bridge.rs`).

   If both are loaded, the ALVR bridge disables itself (double-correction guard), so correction is
   never applied twice.
2. **Correction (Core)** — median filter → One Euro → drift compensation with adaptive centre →
   direction-dependent range normalisation (24 sectors) → sensitivity → dead zone (zone 1) →
   response curve → **hold** (“dead zone 2.0”).
3. **Back to the game** — the corrected X/Y value replaces the raw one.
4. **Fail-open** — if StickForge is not running or does not answer in time (15 ms per frame,
   60 ms on the first exchange), the raw value goes to SteamVR.
5. **OpenVR observation (read-only)** — when no bridge is connected, StickForge still shows the
   live sticks through `IVRSystem::GetControllerState`: charts, calibration and preview work, but
   nothing is written to SteamVR (this is shown in the UI and the log).

### 🎮 Modes

| Mode | What it does |
|---|---|
| **Passthrough** | Raw input goes to SteamVR unchanged; StickForge only observes. |
| **Correction Preview** | The full correction pipeline runs and the forecast is drawn in the UI, but the **raw** value is sent to SteamVR. |
| **Active Correction** | The **corrected** value is sent to SteamVR. |
| **Emergency Bypass** | Instant return to raw input (emergency switch). |

### 🧮 Correction pipeline

Left and right sticks are tuned separately.

| Stage | What it does |
|---|---|
| Median filter + One Euro | removes jitter and smooths the signal with low latency |
| Drift compensation | subtracts the calibrated centre × compensation strength; the adaptive centre follows slow drift without learning from intentional moves |
| Range normalisation | 24-direction map: full tilt in any direction reaches the edge (1.0) |
| Sensitivity | scales the stick gain |
| Dead zone — **zone 1** (yellow) | values inside the dead zone become zero: the stick does not drift at rest |
| Response curve | linear / exponential stick response |
| Hold — **zone 2** (pink, “dead zone 2.0”) | once the stick has left the dead zone, the last corrected position is kept while the stick drifts back inside the zone but the finger is still on it. Release happens **in the same frame** as the raw sample returns inside the release radius (`HoldCenterRadius`), so there is no stale value after a quick release. Both radii are adjustable and drawn on the stick chart and on the response curve. |

### 🎧 Headset detection & auto profiles

* **Two sources** — **ADB** (`adb devices -l` + `adb shell getprop` → e.g. “Meta Quest 3”,
  key `adb:<serial>`) and **SteamVR** (`vrserver.txt`, `steamvr.vrsettings` → `LastKnown`,
  `openvrpaths.vrpath`, the `vrserver` process). ALVR is not used for detection.
* **ADB wins** when both sources see a headset.
* **One physical headset — one auto profile**: key aliases (`deviceAliases`) link the ADB key and
  the SteamVR/ALVR key of the same headset (streaming drivers `alvr`, `virtualdesktop`, `vrdesktop`
  are linked; direct PC headsets are not). A SteamVR profile is rebound to the ADB key when ADB
  appears, and legacy duplicates are merged on first apply — the profile with user tuning survives,
  otherwise the active one (`HeadsetProfiles.PickMergeSurvivor`).
* Auto profiles can be switched off. In the **Profiles** page you can create, duplicate, rename,
  activate, export and import (JSON) profiles.

### 📱 StickForge Mobile (Meta Quest companion)

`src/StickForge.App.Mobile` is a WinUI 3 companion that talks to a Meta Quest over ADB:

* **Headset** — serial number, model, Android version, battery, free space in `/data`.
* **Apps** — installed apps with icons, a switch for system apps, and installing the StickForge
  OpenXR layer into a game. The APK signature is read with `apksigner` and classified against the
  StickForge keystore: **StickForge** (same key → in-place replace, data kept), **Android Debug**
  (built with the Android Debug key — a modified or side-loaded build, *not* a store signature),
  **Other** or **Unknown**. Anything except StickForge needs uninstall + install (data erased),
  because Android refuses to replace an app signed with a different key; the confirmation dialog
  shows the real signer DN and certificate SHA-256 and is created on the UI thread through
  `DispatcherQueue` (`RPC_E_WRONG_THREAD (0x8001010E)` fix).
* **Monitoring** — `adb forward` to the layer (`127.0.0.1:39533`), sends the active profile and
  polls the live stick values.
* **Preview** — correction preview with **emulated sticks**: the real sticks cannot be
  intercepted through a single ADB channel, so the input is emulated (`Services/StickEmulation.cs`)
  and fed through the real `StickProcessor` with the active profile. Two modes: **Stick drift**
  (random jerks, sensor jitter, no touch) and **Clean motion** (raised-cosine eased segments with
  zero velocity at both ends and no added noise — smooth, no trembling). Both modes regularly
  reach the rim of the stick (radius 1.0). Red is the raw emulated input, green is the result
  after the correction pipeline; the dead-zone and hold-zone rings use the radii of the profile.
* **Settings** — the profile and the per-stick tuning shared with the desktop app
  (`settings.json`, `profiles\*.json`), plus a **live settings preview** pinned above the tuning
  controls: the stick canvas (raw/corrected dots and trails, dead-zone and hold-zone rings), the
  response curve (`Controls/ResponseCurvePlot`) and the raw/corrected/hold readouts follow the
  sliders as you move them (using the unsaved UI values), with the same two emulation modes.

Run: `src\StickForge.App.Mobile\bin\x64\Debug\net10.0-windows10.0.26100.0\win-x64\StickForge.Mobile.exe`
(or `dotnet run --project src\StickForge.App.Mobile\StickForge.App.Mobile.csproj -c Debug -p:Platform=x64`).

### 🌍 Interface language

The UI is available in **English** (default) and **Russian** — in both the desktop app and
StickForge Mobile. Switch with the **Русский / English** selector at the bottom of the navigation
pane — the choice is saved in `settings.json` (`AppSettings.Language`) and the current page is
re-translated immediately, no restart needed.

### 📸 Screenshots

> [!NOTE]
> The PNG files are not in the repository yet. Capture them once on a machine with StickForge
> running: `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\capture-screenshots.ps1`
> (details: [docs/screenshots/SCREENSHOTS.md](docs/screenshots/SCREENSHOTS.md)). Once the files are in
> `docs/screenshots/`, the images below render automatically.

| Dashboard | Live monitoring |
|:---:|:---:|
| ![Dashboard](docs/screenshots/01-dashboard.png) | ![Live monitoring](docs/screenshots/02-monitoring.png) |
| **Calibration** | **Correction settings** |
| ![Calibration](docs/screenshots/03-calibration.png) | ![Correction settings](docs/screenshots/04-correction-settings.png) |
| **Profiles** | **Diagnostics** |
| ![Profiles](docs/screenshots/05-profiles.png) | ![Diagnostics](docs/screenshots/06-diagnostics.png) |

### 🚀 Getting started

**Download** — grab `StickForge.App.exe` from the [latest release](../../releases/latest) (or from
the `StickForge-win-x64` artifact of any CI run on the [Actions](../../actions) tab). That is the
whole app in one file (~85 MB): no installer, and neither the .NET runtime nor the Windows App
SDK runtime has to be installed — both are inside the exe, together with WinUI, the XAML and the
EN/RU strings. Requirements: Windows 10 1809 (build 17763) or later, x64. On first start the exe
unpacks itself into `%TEMP%\.net\StickForge.App` (~220 MB, takes a few seconds) and reuses that
cache afterwards. The executable is not code-signed, so SmartScreen may show *Windows protected
your PC* — pick *More info → Run anyway* (the SHA-256 is attached to the release). Only `bin/`
and `obj/` contain the hundreds of loose build files; both are ignored by git, so a fresh clone
of the repository holds sources only.

**Requirements**

* Windows 11 x64.
* .NET SDK 10 (`net10.0` / `net10.0-windows10.0.26100.0`).
* Windows App SDK and Windows SDK Build Tools (NuGet packages, restored by the build).
* Optional, only to build the input bridges: MSVC with the C++ toolset and Windows SDK (SteamVR
  driver — MinHook and `openvr_driver.h` are already in `integration/steamvr/third_party`); Rust
  (rustup), ALVR v20.14.1 sources, FFmpeg and libclang (ALVR bridge — see
  [integration/alvr/ALVRIntegration.md](integration/alvr/ALVRIntegration.md)). StickForge itself needs none of this:
  a prebuilt `driver_stickforge.dll` is already in `integration/steamvr/driver`.

**Build**

```powershell
dotnet build StickForge.slnx -c Debug -p:Platform=x64 -v:m --nologo
```

**Run** — StickForge is an unpackaged WinUI 3 app: just start the built executable (double-click in
Explorer, or the command below). The Windows App SDK runtime is copied next to the exe, so neither
Visual Studio nor a registered MSIX package is needed.

```powershell
src\StickForge.App\bin\x64\Debug\net10.0-windows10.0.26100.0\win-x64\StickForge.App.exe

# equivalent (builds if needed, then starts the same exe):
dotnet run --project src\StickForge.App\StickForge.App.csproj -c Debug -p:Platform=x64 --no-build
```

**Release (one file)** — a Release build produces exactly one executable, `dist\StickForge.App.exe`:

```powershell
# Release build (or Build Solution in Visual Studio, Release|x64): compiles, bundles the whole
# app into dist\StickForge.App.exe and removes the intermediate loose files
dotnet build src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64

# easiest: double-click publish.cmd in the repository root (or run it from a terminal)
publish.cmd

# the same by hand:
dotnet publish src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64

# or the helper script (prints the size, then deletes the intermediate build output):
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\publish-release.ps1
```

Afterwards the `dist\` folder contains only `StickForge.App.exe` (~85 MB): the .NET runtime, the
Windows App SDK runtime, all DLLs and the XAML / EN+RU resources are bundled inside. On first start
the exe unpacks itself into `%TEMP%\.net\StickForge.App` and reuses that cache afterwards. Copy the
exe anywhere and double-click it.

> **What are the ~300 files in `src\StickForge.App\bin\x64\Release\...\win-x64`?** They exist only
> while a Release build is running: the compiler has to lay every DLL, `.winmd`, `.pri` and `.mui`
> out on disk before the bundler can pack them into the exe. At the end of the build
> (`_StickForgeBundleOnReleaseBuild` + `_StickForgeRemoveLooseReleaseOutput` in the csproj) the loose
> files are bundled into `dist\StickForge.App.exe` and deleted, so only the single exe remains. They
> stay behind only if the build was interrupted, or with `-p:StickForgeKeepLooseOutput=true`
> (bundle, keep the loose files) / `-p:StickForgeBundleOnBuild=false` (no bundling; a hint is
> printed). They are never in git (`bin/`, `obj/`, `dist/` are ignored). The only thing to distribute
> is `dist\StickForge.App.exe`.

The build is trimmed of everything StickForge does not use: only the
WinUI component of the Windows App SDK is referenced (no Widgets/AI/ML/Search, no `onnxruntime.dll`
/ `DirectML.dll`) and of the ~90 WinUI language folders only `en-us` and `ru-RU` are kept.
`Debug` stays a normal loose-files build for fast iteration. Release is compiled ReadyToRun
(faster start); adding `-p:PublishReadyToRun=false` shrinks the exe to ~66 MB at the cost of a
slightly slower cold start.

Closing the window hides StickForge to the system tray by default (the *Stay in the system tray*
switch, `runInTray`): correction and the IPC server keep working in the background. The tray icon
click re-opens the window and has an **Exit** item.

**Tests**

```powershell
dotnet test tests\StickForge.Core.Tests\StickForge.Core.Tests.csproj -c Debug --nologo
dotnet test tests\StickForge.App.Mobile.Tests\StickForge.App.Mobile.Tests.csproj -c Debug -p:Platform=x64 --nologo
```

**Publish to GitHub** — the repository is already initialised (branch `main`, no remote yet).
Create an empty repository on github.com (no README, no `.gitignore`, no license) and push:

```powershell
git remote add origin https://github.com/<your-name>/<repo>.git
git push -u origin main

# the tag is the release: it triggers .github/workflows/release.yml, which builds the
# single-file exe on a Windows runner and attaches dist\StickForge.App.exe and
# StickForge.App.exe.sha256 to a GitHub Release named after the tag
git tag v0.1.0
git push origin v0.1.0
```

Every push to `main` also runs `.github/workflows/ci.yml` (build + 517 Core tests + 28 Mobile
tests) and uploads the single-file exe as a build artifact (`StickForge-win-x64`). If the tag push ends with `403`,
enable *Settings → Actions → General → Workflow permissions → Read and write* and
re-run the workflow from the *Actions* tab.

**App data** — `%LOCALAPPDATA%\StickForge`
(`settings.json`, `profiles\*.json`, logs).

### 🔌 Input bridges

**SteamVR input driver** (any headset, ALVR not needed). A prebuilt
`integration\steamvr\driver\bin\win64\driver_stickforge.dll` is already in the repository, so
`build.ps1` is only needed after editing `src\stickforge_driver.cpp`:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File integration\steamvr\build.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File integration\steamvr\install.ps1
```

The driver is copied to `%LOCALAPPDATA%\StickForge\steamvr\driver` and registered in
`openvrpaths.vrpath`; SteamVR picks it up on the next start. Uninstall: `integration\steamvr\uninstall.ps1`.
See [integration/steamvr/SteamIntegration.md](integration/steamvr/SteamIntegration.md).

**ALVR bridge** — patch and rebuild the ALVR server driver, see
[integration/alvr/ALVRIntegration.md](integration/alvr/ALVRIntegration.md) (`integration/alvr/apply_patch.ps1`).

### 📁 Repository layout

```
src/StickForge.Core           logic: correction, filters, calibration, IPC server, storage,
                              SteamVR / ADB headset detection
src/StickForge.App            WinUI 3 UI: Dashboard, Live Monitoring, Calibration,
                              Correction Settings, Profiles, Diagnostics; RU/EN localization
                              (Services/L10n.cs, Services/L10nStrings.cs)
src/StickForge.App.Mobile     WinUI 3 companion for Meta Quest over ADB: headset status, apps
                              with icons, OpenXR layer installer, monitoring, correction preview
                              with stick emulation; RU/EN localization (Services/L10n*.cs)
tests/StickForge.Core.Tests   xUnit tests (517)
tests/StickForge.App.Mobile.Tests  xUnit tests for Mobile (28)
tools/StickForge.Probe        console input-bridge simulator (manual IPC check)
tools/StickForge.Quest        console Quest helper (ADB experiments)
integration/steamvr           SteamVR input driver driver_stickforge.dll
                              (build.ps1, install.ps1, uninstall.ps1, prebuilt driver/)
integration/alvr              ALVR bridge (Rust patch) + apply_patch.ps1
docs/                         architecture, protocol, headset detection, ALVR research,
                              test plan, status history, screenshots
scripts/                      ui_probe.ps1, smoke_shot.ps1, capture-screenshots.ps1,
                              publish-release.ps1
publish.cmd                   double-click: Release single-file build → dist\StickForge.App.exe
StickForge.slnx               solution (Core, App, App.Mobile, Core.Tests, App.Mobile.Tests, Probe, Quest)
.github/workflows/ci.yml      GitHub Actions: build (Debug, x64), Core + Mobile tests, single-file artifact
.github/workflows/release.yml GitHub Actions: tag v* → GitHub Release with StickForge.App.exe
LICENSE                       MIT
```

### 📚 Documentation

* [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — components, data flow, algorithm, threads,
  reliability, storage, UI, RU/EN localization, limitations.
* [docs/PROTOCOL.md](docs/PROTOCOL.md) — binary protocol bridge ↔ StickForge (TCP 127.0.0.1:39531).
* [docs/HEADSET_DETECTION.md](docs/HEADSET_DETECTION.md) — headset detection via ADB and SteamVR
  (ADB priority) and how auto profiles work.
* [docs/ALVR_RESEARCH.md](docs/ALVR_RESEARCH.md) — ALVR input chain, interception point, alternatives.
* [docs/QUEST_STANDALONE.md](docs/QUEST_STANDALONE.md) — Meta Quest 3 standalone: what is possible and an OpenXR layer prototype plan (in Russian).
* [docs/QUEST_MOBILE.md](docs/QUEST_MOBILE.md) — StickForge Mobile: a Windows ADB companion for Quest — headset status, app list with icons, APK signature check, installing our native OpenXR layer into games, live monitoring and the correction preview with stick emulation (in Russian).
* [layer/README.md](layer/README.md) — the native OpenXR layer (C++/NDK): build, protocol, limitations.
* [docs/TEST_PLAN.md](docs/TEST_PLAN.md) — what is really verified, what is covered only by tests,
  what is not verified.
* [docs/STATUS.md](docs/STATUS.md) — history of checks and fixes (in Russian).
* [integration/alvr/ALVRIntegration.md](integration/alvr/ALVRIntegration.md) — ALVR bridge: patch, build, revert.
* [integration/steamvr/SteamIntegration.md](integration/steamvr/SteamIntegration.md) — SteamVR input driver: build,
  install, interception, guard against double correction, limitations.
* [docs/screenshots/SCREENSHOTS.md](docs/screenshots/SCREENSHOTS.md) — how to capture the screenshots.

### ✅ Status & limitations

* Build (Debug, x64): **0 errors / 0 warnings**; Release (x64): **0 errors / 0 warnings**; Core tests:
  **517/517**, Mobile tests: **28/28** (Debug, x64; a few loopback-TCP/timing Core tests can flake
  when the whole suite runs in parallel — they pass individually). The same commands run in CI
  (`.github/workflows/ci.yml`, GitHub Actions `windows-latest`).
* Unpackaged app: `StickForge.App.exe` starts standalone (no Visual Studio, no MSIX registration
  needed) — the Windows App SDK runtime is copied next to the executable.
* Release output: a single `dist\StickForge.App.exe` (~85 MB, compressed single-file). A Release
  build (`dotnet build ... -c Release -p:Platform=x64`, or Build Solution in Visual Studio,
  Release|x64) bundles everything and deletes the intermediate loose files itself, so only the one
  exe remains; `dotnet publish`, `scripts\publish-release.ps1` and `publish.cmd` do the same —
  see *Release (one file)* above.
* Active correction needs an input bridge (SteamVR driver or ALVR bridge). Without a bridge
  StickForge only observes through OpenVR (read-only) — charts, calibration and preview still work.
* StickForge is a Windows app: it does not install anything on the headset and does not change the
  headset/ALVR dead zone settings. The virtual dead zones (zone 1 / zone 2) live in StickForge and
  work on the PC side, while only the stick X/Y values going to the game are replaced.
* StickForge Mobile's **Preview** page and the live preview on **Settings** emulate the stick
  input (a single ADB channel cannot intercept the real sticks): the chart shows the emulated raw
  input in red versus the output of the real correction pipeline in green, driven by the active
  profile.
* The detailed, honest history of what was verified and what was not is in
  [docs/STATUS.md](docs/STATUS.md) and [docs/TEST_PLAN.md](docs/TEST_PLAN.md) (both in Russian).

### 📄 License

[MIT](LICENSE) © 2026 someb. The SteamVR driver bundles MinHook (BSD 2-Clause, see
`integration/steamvr/third_party/minhook/LICENSE.txt`) and the OpenVR driver header
(`openvr_driver.h`, which carries the Valve copyright notice; OpenVR itself is published by
Valve under the BSD 3-Clause license).

---

## 🇷🇺 Русский

**StickForge** — приложение для Windows, которое исправляет дрифт аналоговых стиков
VR-контроллеров (проверялось на Meta Quest 3 через ALVR + SteamVR, но работает с любым шлемом и
любым драйвером контроллеров SteamVR). Оно перехватывает исходный аналоговый ввод стиков,
анализирует его, компенсирует физический дрейф и передаёт в SteamVR / игру только
скорректированные координаты. Кнопки, триггеры, хват, touch/click, трекинг, позиция, ориентация
и вибрация не меняются.

### ⚙️ Как это работает

```mermaid
flowchart LR
    A["VR-контроллеры"] --> B["Мост ввода<br/>драйвер SteamVR или мост ALVR"]
    B -- "TCP 127.0.0.1:39531<br/>сырой ввод X/Y (36 байт)" --> C["StickForge<br/>медиана → One Euro → компенсация дрейфа<br/>→ мёртвая зона 1 → удержание зона 2"]
    C -- "скорректированный X/Y (32 байта)" --> B
    B --> D["SteamVR → игра"]
    E["SteamVR OpenVR<br/>(наблюдение только чтение)"] -. "живые стики для графиков" .-> C
```

1. **Мост ввода** — сырые значения стиков X/Y приходят в StickForge по loopback-TCP
   (`127.0.0.1:39531`, запрос 36 байт / ответ 32 байта, magic `SFR1`). Достаточно любого из двух:
   - **драйвер ввода SteamVR** `driver_stickforge.dll` (`integration/steamvr`) — обычный внешний
     server-драйвер SteamVR. Он ставит MinHook-хуки на `IVRDriverInput` в `vrserver.exe` и
     подменяет оси стика в `UpdateScalarComponent`. Работает с любым шлемом и любым драйвером
     контроллеров, ALVR не нужен;
   - **мост ALVR** (`integration/alvr`) — пропатченный server-драйвер ALVR (`stickforge_bridge.rs`).

   Если загружены оба, мост ALVR сам отключается (guard против двойной коррекции), поэтому
   коррекция никогда не применяется дважды.
2. **Коррекция (Core)** — медианный фильтр → One Euro → компенсация дрейфа с адаптивным центром →
   направленная нормализация диапазона (24 сектора) → чувствительность → мёртвая зона (зона 1) →
   кривая отклика → **удержание** («мёртвая зона 2.0»).
3. **Обратно в игру** — скорректированное значение X/Y заменяет сырое.
4. **Fail-open** — если StickForge не запущен или не успел ответить (15 мс на кадр, 60 мс на
   первый обмен), в SteamVR уходит сырое значение.
5. **Наблюдение OpenVR (только чтение)** — когда мост ввода не подключён, StickForge всё равно
   показывает живые стики через `IVRSystem::GetControllerState`: графики, калибровка и
   предпросмотр работают, но в SteamVR ничего не записывается (это честно показано в интерфейсе
   и в журнале).

### 🎮 Режимы

| Режим | Что делает |
|---|---|
| **Passthrough** | Сырой ввод уходит в SteamVR без изменений; StickForge только наблюдает. |
| **Correction Preview** (предпросмотр) | Весь конвейер коррекции работает, прогноз рисуется в интерфейсе, но в SteamVR уходит **сырое** значение. |
| **Active Correction** (активная коррекция) | В SteamVR уходит **скорректированное** значение. |
| **Emergency Bypass** (аварийный обход) | Мгновенный возврат к сырому вводу (аварийный переключатель). |

### 🧮 Конвейер коррекции

Левый и правый стик настраиваются отдельно.

| Этап | Что делает |
|---|---|
| Медианный фильтр + One Euro | убирает дрожание и сглаживает сигнал с малой задержкой |
| Компенсация дрейфа | вычитает калиброванный центр × силу компенсации; адаптивный центр следует за медленным дрейфом и не обучается на намеренных движениях |
| Нормализация диапазона | карта по 24 направлениям: полный наклон в любую сторону достигает края (1.0) |
| Чувствительность | масштабирует отклик стика |
| Мёртвая зона — **зона 1** (жёлтая) | значения внутри зоны обнуляются: стик не дрифтует в покое |
| Кривая отклика | линейная / нелинейная кривая отклика |
| Удержание — **зона 2** (розовая, «мёртвая зона 2.0») | если стик хотя бы раз вышел за мёртвую зону, последняя скорректированная позиция удерживается, пока стик дрейфует внутрь зоны, но палец на стике. Отбой происходит **в том же кадре**, когда сырой отсчёт попадает внутрь радиуса отбоя (`HoldCenterRadius`) — поэтому после резкого отпускания стика устаревшее значение не отправляется. Оба радиуса настраиваются ползунками и рисуются на графике стика и на графике кривой отклика. |

### 🎧 Определение шлема и авто-профили

* **Два источника** — **ADB** (`adb devices -l` + `adb shell getprop` → например «Meta Quest 3»,
  ключ `adb:<serial>`) и **SteamVR** (`vrserver.txt`, `steamvr.vrsettings` → `LastKnown`,
  `openvrpaths.vrpath`, процесс `vrserver`). ALVR для детекции не используется.
* **Приоритет у ADB**, если шлем видят оба источника.
* **Один физический шлем — один авто-профиль**: псевдонимы ключей (`deviceAliases`) связывают
  ADB-ключ и SteamVR/ALVR-ключ одного шлема (потоковые драйверы `alvr`, `virtualdesktop`,
  `vrdesktop` связываются; прямые PC-шлемы — нет). SteamVR-профиль перепривязывается к ADB-ключу
  при появлении ADB, а легаси-дубли сливаются при первом применении — выживает профиль с
  пользовательскими настройками, иначе активный (`HeadsetProfiles.PickMergeSurvivor`).
* Авто-профили можно выключить. На странице **«Профили»** профиль можно создать, дублировать,
  переименовать, сделать активным, экспортировать и импортировать (JSON).

### 📱 StickForge Mobile (компаньон для Meta Quest)

`src/StickForge.App.Mobile` — WinUI 3-компаньон, который общается с Meta Quest по ADB:

* **Шлем** — серийный номер, модель, версия Android, батарея, свободное место в `/data`.
* **Приложения** — установленные приложения с иконками, переключатель системных приложений и
  установка нашего OpenXR-слоя в игру. Подпись APK читается через `apksigner` и сравнивается с
  ключом StickForge: **StickForge** (тот же ключ → замена на месте, данные сохраняются),
  **Android Debug** (сборка подписана отладочным ключом Android — это модифицированная или
  сторонняя сборка, а *не* подпись магазина), **Other** или **Unknown**. Всё, кроме StickForge,
  требует удаления и установки заново (данные стираются), потому что Android не заменяет
  приложение, подписанное другим ключом; диалог подтверждения показывает настоящее имя
  подписанта (DN) и SHA-256 сертификата и создаётся в UI-потоке через `DispatcherQueue` (фикс
  `RPC_E_WRONG_THREAD (0x8001010E)`).
* **Мониторинг** — `adb forward` до слоя (`127.0.0.1:39533`), отправка активного профиля и
  опрос живых значений стиков.
* **Предпросмотр** — предпросмотр коррекции с **эмуляцией стиков**: перехватить реальные стики
  через один канал ADB нельзя, поэтому ввод эмулируется (`Services/StickEmulation.cs`) и
  прогоняется через настоящий `StickProcessor` с активным профилем. Два режима: **Стик-дрифт**
  (случайные рывки, джиттер датчика, касания нет) и **Чистое движение** (сегменты с
  raised-cosine сглаживанием, нулевая скорость на концах и без шума — движение плавное, без
  тряски). Оба режима регулярно доходят до самого края стика (радиус 1.0). Красный — сырой
  эмулируемый ввод, зелёный — результат после конвейера коррекции; кольца мёртвой зоны и зоны
  удержания берутся из радиусов профиля.
* **Настройки** — профиль и настройки коррекции по стикам, общие с настольным приложением
  (`settings.json`, `profiles\*.json`), плюс **живой предпросмотр настроек** в закреплённой
  верхней области над ползунками: Canvas стика (красная/зелёная точки и следы, кольца мёртвой
  зоны и зоны удержания), кривая отклика (`Controls/ResponseCurvePlot`) и показания «сырой
  ввод / после коррекции / удержание» обновляются прямо при движении ползунков по несохранённым
  значениям UI, с теми же двумя режимами эмуляции.

Запуск: `src\StickForge.App.Mobile\bin\x64\Debug\net10.0-windows10.0.26100.0\win-x64\StickForge.Mobile.exe`
(или `dotnet run --project src\StickForge.App.Mobile\StickForge.App.Mobile.csproj -c Debug -p:Platform=x64`).

### 🌍 Язык интерфейса

Интерфейс доступен на **английском** (по умолчанию) и **русском** языках — и в настольном
приложении, и в StickForge Mobile. Переключатель **Русский / English** — внизу навигационной
панели; выбор сохраняется в `settings.json` (`AppSettings.Language`), а текущая страница
переводится сразу, без перезапуска приложения.

### 📸 Скриншоты

> [!NOTE]
> PNG-файлов в репозитории пока нет. Снимите их один раз на машине с запущенным StickForge:
> `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\capture-screenshots.ps1`
> (подробности: [docs/screenshots/SCREENSHOTS.md](docs/screenshots/SCREENSHOTS.md)). Как только файлы
> появятся в `docs/screenshots/`, картинки ниже отобразятся автоматически.

| Панель управления | Мониторинг |
|:---:|:---:|
| ![Панель управления](docs/screenshots/01-dashboard.png) | ![Мониторинг](docs/screenshots/02-monitoring.png) |
| **Калибровка** | **Настройки коррекции** |
| ![Калибровка](docs/screenshots/03-calibration.png) | ![Настройки коррекции](docs/screenshots/04-correction-settings.png) |
| **Профили** | **Диагностика** |
| ![Профили](docs/screenshots/05-profiles.png) | ![Диагностика](docs/screenshots/06-diagnostics.png) |

### 🚀 Начало работы

**Скачать** — взять `StickForge.App.exe` из [последнего релиза](../../releases/latest) (или из
артефакта `StickForge-win-x64` любого прогона CI на вкладке [Actions](../../actions)). Это всё
приложение в одном файле (~85 МБ): установщик не нужен, ни .NET Runtime, ни Windows App SDK
Runtime ставить не надо — и то и другое внутри exe, вместе с WinUI, XAML и строками EN/RU.
Требования: Windows 10 1809 (сборка 17763) или новее, x64. При первом запуске exe распаковывает
себя в `%TEMP%\.net\StickForge.App` (~220 МБ, несколько секунд) и дальше переиспользует этот
кэш. Код не подписан, поэтому SmartScreen может показать *Windows защитила ваш компьютер* —
выберите *Подробнее → Выполнить в любом случае* (SHA-256 приложен к релизу). Ровно те сотни
свободных файлов лежат только в `bin/` и `obj/`; оба каталога в `.gitignore`, так что свежий
клон репозитория содержит лишь исходники.

**Требования**

* Windows 11 x64.
* .NET SDK 10 (`net10.0` / `net10.0-windows10.0.26100.0`).
* Windows App SDK и Windows SDK Build Tools (NuGet-пакеты, подтягиваются сборкой).
* Необязательно, только для сборки мостов ввода: MSVC с C++ toolset и Windows SDK (драйвер
  SteamVR — MinHook и `openvr_driver.h` уже лежат в `integration/steamvr/third_party`); Rust
  (rustup), исходники ALVR v20.14.1, FFmpeg и libclang (мост ALVR — см.
  [integration/alvr/ALVRIntegration.md](integration/alvr/ALVRIntegration.md)). Для самого StickForge ничего из
  этого не нужно: готовый `driver_stickforge.dll` уже лежит в `integration/steamvr/driver`.

**Сборка**

```powershell
dotnet build StickForge.slnx -c Debug -p:Platform=x64 -v:m --nologo
```

**Запуск** — StickForge — неупакованное WinUI 3-приложение: достаточно запустить собранный exe
(двойным кликом в Проводнике или командой ниже). Runtime Windows App SDK копируется рядом с exe,
поэтому ни Visual Studio, ни зарегистрированный MSIX-пакет не нужны.

```powershell
src\StickForge.App\bin\x64\Debug\net10.0-windows10.0.26100.0\win-x64\StickForge.App.exe

# то же самое (при необходимости соберёт и запустит тот же exe):
dotnet run --project src\StickForge.App\StickForge.App.csproj -c Debug -p:Platform=x64 --no-build
```

**Release (один файл)** — сборка Release сама собирает один исполняемый файл `dist\StickForge.App.exe`:

```powershell
# сборка Release (или Build Solution в Visual Studio, Release|x64): компилирует, упаковывает всё
# приложение в dist\StickForge.App.exe и удаляет промежуточную россыпь файлов
dotnet build src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64

# проще всего: двойной клик по publish.cmd в корне репозитория (или запустить из терминала)
publish.cmd

# то же самое вручную:
dotnet publish src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64

# или вспомогательный скрипт (печатает размер, затем удаляет промежуточный вывод сборки):
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\publish-release.ps1
```

После этого в папке `dist\` лежит только `StickForge.App.exe` (~85 МБ): runtime .NET, runtime
Windows App SDK, все DLL и XAML-ресурсы / ресурсы EN+RU упакованы внутрь. При первом запуске exe
распаковывает себя в `%TEMP%\.net\StickForge.App` и дальше переиспользует этот кэш. Файл можно
скопировать куда угодно и запустить двойным кликом.

> **А что за ~300 файлов в `src\StickForge.App\bin\x64\Release\...\win-x64`?** Они есть только во
> время сборки Release: компилятор обязан разложить все DLL, `.winmd`, `.pri` и `.mui` на диске,
> прежде чем упаковщик соберёт из них один файл. В конце сборки
> (`_StickForgeBundleOnReleaseBuild` + `_StickForgeRemoveLooseReleaseOutput` в csproj) файлы
> упаковываются в `dist\StickForge.App.exe` и удаляются, так что остаётся только один exe. Они
> остаются, только если сборку прервать, или с `-p:StickForgeKeepLooseOutput=true` (упаковать,
> файлы оставить) / `-p:StickForgeBundleOnBuild=false` (не упаковывать; печатается напоминание).
> В git они не попадают (`bin/`, `obj/`, `dist/` в `.gitignore`). Раздавать нужно только
> `dist\StickForge.App.exe`.

Из сборки выброшено всё, что StickForge не
использует: подключён только компонент WinUI из Windows App SDK (без Widgets/AI/ML/Search, без
`onnxruntime.dll` / `DirectML.dll`), а из ~90 языковых папок WinUI оставлены только `en-us` и
`ru-RU`. `Debug` остаётся обычной сборкой с россыпью файлов для быстрой итерации. Release собран
с ReadyToRun (быстрее старт); с `-p:PublishReadyToRun=false` exe весит ~66 МБ, но холодный старт
чуть медленнее.

По умолчанию закрытие окна скрывает StickForge в системный трей (переключатель «Оставаться в
системном трее», `runInTray`): коррекция и IPC-сервер продолжают работать в фоне. Клик по значку
в трее возвращает окно, пункт «Выход» завершает приложение.

**Тесты**

```powershell
dotnet test tests\StickForge.Core.Tests\StickForge.Core.Tests.csproj -c Debug --nologo
dotnet test tests\StickForge.App.Mobile.Tests\StickForge.App.Mobile.Tests.csproj -c Debug -p:Platform=x64 --nologo
```

**Выкладка на GitHub** — репозиторий уже инициализирован (ветка `main`, remote ещё не задан).
Создайте пустой репозиторий на github.com (без README, `.gitignore` и лицензии) и отправьте код:

```powershell
git remote add origin https://github.com/<ваш-ник>/<репозиторий>.git
git push -u origin main

# тег — это релиз: запускает .github/workflows/release.yml, который собирает
# однофайловый exe на Windows-ранере и прикрепляет dist\StickForge.App.exe
# и StickForge.App.exe.sha256 к GitHub Release с именем тега
git tag v0.1.0
git push origin v0.1.0
```

Каждый push в `main` также запускает `.github/workflows/ci.yml` (сборка + 517 тестов Core + 28 тестов
Mobile) и загружает однофайловый exe как артефакт сборки (`StickForge-win-x64`). Если push тега
завершил сборку с `403`, включите *Settings → Actions → General → Workflow permissions →
Read and write* и перезапустите workflow на вкладке *Actions*.

**Данные приложения** — `%LOCALAPPDATA%\StickForge`
(`settings.json`, `profiles\*.json`, журналы).

### 🔌 Мосты ввода

**Драйвер ввода SteamVR** (любой шлем, ALVR не нужен). Готовый
`integration\steamvr\driver\bin\win64\driver_stickforge.dll` уже лежит в репозитории, поэтому
`build.ps1` нужен только после правки `src\stickforge_driver.cpp`:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File integration\steamvr\build.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File integration\steamvr\install.ps1
```

Драйвер копируется в `%LOCALAPPDATA%\StickForge\steamvr\driver` и регистрируется в
`openvrpaths.vrpath`; SteamVR подхватывает его при следующем запуске. Удаление:
`integration\steamvr\uninstall.ps1`. Подробности — [integration/steamvr/SteamIntegration.md](integration/steamvr/SteamIntegration.md).

**Мост ALVR** — пропатчить и пересобрать server-драйвер ALVR, см.
[integration/alvr/ALVRIntegration.md](integration/alvr/ALVRIntegration.md) (`integration/alvr/apply_patch.ps1`).

### 📁 Структура репозитория

```
src/StickForge.Core           логика: коррекция, фильтры, калибровка, IPC-сервер, хранилище,
                              детекция шлема SteamVR / ADB
src/StickForge.App            WinUI 3 интерфейс: Панель управления, Мониторинг, Калибровка,
                              Настройки коррекции, Профили, Диагностика; локализация RU/EN
                              (Services/L10n.cs, Services/L10nStrings.cs)
src/StickForge.App.Mobile     WinUI 3 компаньон для Meta Quest по ADB: статус шлема, приложения
                              с иконками, установщик OpenXR-слоя, мониторинг, предпросмотр
                              коррекции с эмуляцией стиков; локализация RU/EN (Services/L10n*.cs)
tests/StickForge.Core.Tests   автотесты xUnit (517)
tests/StickForge.App.Mobile.Tests  автотесты xUnit для Mobile (28)
tools/StickForge.Probe        консольный имитатор моста ввода (проверка IPC вручную)
tools/StickForge.Quest        консольный помощник для Quest (опыты с ADB)
integration/steamvr           драйвер ввода SteamVR driver_stickforge.dll
                              (build.ps1, install.ps1, uninstall.ps1, готовый driver/)
integration/alvr              мост ALVR (Rust-патч) + apply_patch.ps1
docs/                         архитектура, протокол, детекция шлема, исследование ALVR,
                              план проверок, история статуса, скриншоты
scripts/                      ui_probe.ps1, smoke_shot.ps1, capture-screenshots.ps1,
                              publish-release.ps1
publish.cmd                   двойной клик: Release в один файл → dist\StickForge.App.exe
StickForge.slnx               решение (Core, App, App.Mobile, Core.Tests, App.Mobile.Tests, Probe, Quest)
.github/workflows/ci.yml      GitHub Actions: сборка (Debug, x64), тесты Core + Mobile, однофайловый артефакт
.github/workflows/release.yml GitHub Actions: тег v* → GitHub Release с StickForge.App.exe
LICENSE                       MIT
```

### 📚 Документация

* [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — компоненты, поток данных, алгоритм, потоки,
  надёжность, хранилище, интерфейс, локализация RU/EN, ограничения.
* [docs/PROTOCOL.md](docs/PROTOCOL.md) — бинарный протокол мост ↔ StickForge (TCP 127.0.0.1:39531).
* [docs/HEADSET_DETECTION.md](docs/HEADSET_DETECTION.md) — как определяется шлем по ADB и SteamVR
  (приоритет ADB) и как работают авто-профили.
* [docs/ALVR_RESEARCH.md](docs/ALVR_RESEARCH.md) — исследование цепочки ввода ALVR, точка
  перехвата, альтернативы.
* [docs/QUEST_STANDALONE.md](docs/QUEST_STANDALONE.md) — Meta Quest 3 standalone: что возможно и
  план прототипа OpenXR-слоя.
* [docs/QUEST_MOBILE.md](docs/QUEST_MOBILE.md) — StickForge Mobile: Windows-компаньон для Quest
  по ADB — статус шлема, список приложений с иконками, проверка подписи APK, установка нашего
  нативного OpenXR-слоя в игры, мониторинг и предпросмотр коррекции с эмуляцией стиков.
* [layer/README.md](layer/README.md) — нативный OpenXR-слой (C++/NDK): сборка, протокол, ограничения.
* [docs/TEST_PLAN.md](docs/TEST_PLAN.md) — что реально проверено, что только тестами, что не
  проверено.
* [docs/STATUS.md](docs/STATUS.md) — история проверок и исправлений.
* [integration/alvr/ALVRIntegration.md](integration/alvr/ALVRIntegration.md) — мост ALVR: патч, сборка, откат.
* [integration/steamvr/SteamIntegration.md](integration/steamvr/SteamIntegration.md) — драйвер ввода SteamVR: сборка,
  установка, перехват, guard против двойной коррекции, ограничения.
* [docs/screenshots/SCREENSHOTS.md](docs/screenshots/SCREENSHOTS.md) — как снять скриншоты.

### ✅ Статус и ограничения

* Сборка (Debug, x64): **0 ошибок / 0 предупреждений**; Release (x64): **0 ошибок / 0 предупреждений**;
  тесты Core: **517/517**, тесты Mobile: **28/28** (Debug, x64; несколько сетевых/тайминговых
  тестов Core могут флакать при параллельном прогоне всего набора — поодиночке проходят). Те же
  команды выполняет CI (`.github/workflows/ci.yml`, GitHub Actions `windows-latest`).
* Приложение неупакованное: `StickForge.App.exe` запускается самостоятельно (без Visual Studio и без
  регистрации MSIX-пакета) — runtime Windows App SDK копируется рядом с exe.
* Релизный вывод — один файл `dist\StickForge.App.exe` (~85 МБ, сжатый single-file). Сборка Release
  (`dotnet build ... -c Release -p:Platform=x64` или Build Solution в Visual Studio, Release|x64)
  сама упаковывает приложение и удаляет промежуточные loose-файлы, так что остаётся только один
  exe; `dotnet publish`, `scripts\publish-release.ps1` и `publish.cmd` делают то же самое — см.
  «Release (один файл)» выше.
* Для активной коррекции нужен мост ввода (драйвер SteamVR или мост ALVR). Без моста StickForge
  работает в режиме наблюдения OpenVR (только чтение) — графики, калибровка и предпросмотр
  работают.
* StickForge — Windows-приложение: оно ничего не устанавливает в шлем и не меняет настройки
  мёртвой зоны в шлеме/ALVR. Виртуальные мёртвые зоны (зона 1 / зона 2) задаются в StickForge и
  работают на стороне ПК: подменяются только значения X/Y стика, которые уходят в игру.
* Страница **«Предпросмотр»** и живой предпросмотр в **«Настройках»** StickForge Mobile
  эмулируют ввод стиков (перехватить реальные стики через один канал ADB нельзя): на графике
  красным показан эмулируемый сырой ввод, зелёным — результат настоящего конвейера коррекции с
  активным профилем.
* Подробная честная история того, что проверено, а что нет, — в
  [docs/STATUS.md](docs/STATUS.md) и [docs/TEST_PLAN.md](docs/TEST_PLAN.md).

### 📄 Лицензия

[MIT](LICENSE) © 2026 someb. В составе драйвера SteamVR используются MinHook (BSD 2-Clause, см.
`integration/steamvr/third_party/minhook/LICENSE.txt`) и заголовок драйвера OpenVR
(`openvr_driver.h` с уведомлением об авторских правах Valve; сам OpenVR публикуется Valve под
лицензией BSD 3-Clause).
