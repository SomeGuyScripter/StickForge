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
[![Tests](https://img.shields.io/badge/tests-361%2F361-brightgreen)](#)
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

### 🌍 Interface language

The UI is available in **Russian** (default) and **English**. Switch with the
**Русский / English** selector at the bottom of the navigation pane — the choice is saved in
`settings.json` (`AppSettings.Language`) and the current page is re-translated immediately, no
restart needed.

### 📸 Screenshots

> [!NOTE]
> The PNG files are not in the repository yet. Capture them once on a machine with StickForge
> running: `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\capture-screenshots.ps1`
> (details: [docs/screenshots/README.md](docs/screenshots/README.md)). Once the files are in
> `docs/screenshots/`, the images below render automatically.

| Dashboard | Live monitoring |
|:---:|:---:|
| ![Dashboard](docs/screenshots/01-dashboard.png) | ![Live monitoring](docs/screenshots/02-monitoring.png) |
| **Calibration** | **Correction settings** |
| ![Calibration](docs/screenshots/03-calibration.png) | ![Correction settings](docs/screenshots/04-correction-settings.png) |
| **Profiles** | **Diagnostics** |
| ![Profiles](docs/screenshots/05-profiles.png) | ![Diagnostics](docs/screenshots/06-diagnostics.png) |

### 🚀 Getting started

**Requirements**

* Windows 11 x64.
* .NET SDK 10 (`net10.0` / `net10.0-windows10.0.26100.0`).
* Windows App SDK and Windows SDK Build Tools (NuGet packages, restored by the build).
* Optional, only to build the input bridges: MSVC with the C++ toolset and Windows SDK (SteamVR
  driver — MinHook and `openvr_driver.h` are already in `integration/steamvr/third_party`); Rust
  (rustup), ALVR v20.14.1 sources, FFmpeg and libclang (ALVR bridge — see
  [integration/alvr/README.md](integration/alvr/README.md)). StickForge itself needs none of this:
  a prebuilt `driver_stickforge.dll` is already in `integration/steamvr/driver`.

**Build**

```powershell
dotnet build StickForge.slnx -c Debug -p:Platform=x64 -v:m --nologo
```

**Run** (packaged WinUI 3 app; `dotnet run` registers a debug identity through the WinApp CLI)

```powershell
dotnet run --project src\StickForge.App\StickForge.App.csproj -c Debug -p:Platform=x64 --no-build
```

Closing the window hides StickForge to the system tray by default (the *Stay in the system tray*
switch, `runInTray`): correction and the IPC server keep working in the background. The tray icon
click re-opens the window and has an **Exit** item.

**Tests**

```powershell
dotnet test tests\StickForge.Core.Tests\StickForge.Core.Tests.csproj -c Debug --nologo
```

**App data** — `%LOCALAPPDATA%\Packages\4a72aa5b-54b3-4dc0-92bc-3ee39157a7b3_m4zktvcx1w1xm\LocalCache\Local\StickForge`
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
See [integration/steamvr/README.md](integration/steamvr/README.md).

**ALVR bridge** — patch and rebuild the ALVR server driver, see
[integration/alvr/README.md](integration/alvr/README.md) (`integration/alvr/apply_patch.ps1`).

### 📁 Repository layout

```
src/StickForge.Core           logic: correction, filters, calibration, IPC server, storage,
                              SteamVR / ADB headset detection
src/StickForge.App            WinUI 3 UI: Dashboard, Live Monitoring, Calibration,
                              Correction Settings, Profiles, Diagnostics; RU/EN localization
                              (Services/L10n.cs, Services/L10nStrings.cs)
tests/StickForge.Core.Tests   xUnit tests (361)
tools/StickForge.Probe        console input-bridge simulator (manual IPC check)
integration/steamvr           SteamVR input driver driver_stickforge.dll
                              (build.ps1, install.ps1, uninstall.ps1, prebuilt driver/)
integration/alvr              ALVR bridge (Rust patch) + apply_patch.ps1
docs/                         architecture, protocol, headset detection, ALVR research,
                              test plan, status history, screenshots
scripts/                      ui_probe.ps1, smoke_shot.ps1, capture-screenshots.ps1
StickForge.slnx               solution (Core, App, Tests, Probe)
.github/workflows/ci.yml      GitHub Actions: build (Debug, x64) + Core tests
LICENSE                       MIT
```

### 📚 Documentation

* [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — components, data flow, algorithm, threads,
  reliability, storage, UI, RU/EN localization, limitations.
* [docs/PROTOCOL.md](docs/PROTOCOL.md) — binary protocol bridge ↔ StickForge (TCP 127.0.0.1:39531).
* [docs/HEADSET_DETECTION.md](docs/HEADSET_DETECTION.md) — headset detection via ADB and SteamVR
  (ADB priority) and how auto profiles work.
* [docs/ALVR_RESEARCH.md](docs/ALVR_RESEARCH.md) — ALVR input chain, interception point, alternatives.
* [docs/TEST_PLAN.md](docs/TEST_PLAN.md) — what is really verified, what is covered only by tests,
  what is not verified.
* [docs/STATUS.md](docs/STATUS.md) — history of checks and fixes (in Russian).
* [integration/alvr/README.md](integration/alvr/README.md) — ALVR bridge: patch, build, revert.
* [integration/steamvr/README.md](integration/steamvr/README.md) — SteamVR input driver: build,
  install, interception, guard against double correction, limitations.
* [docs/screenshots/README.md](docs/screenshots/README.md) — how to capture the screenshots.

### ✅ Status & limitations

* Build (Debug, x64): **0 errors / 0 warnings**; Core tests: **361/361**. The same commands run in CI
  (`.github/workflows/ci.yml`, GitHub Actions `windows-latest`).
* Active correction needs an input bridge (SteamVR driver or ALVR bridge). Without a bridge
  StickForge only observes through OpenVR (read-only) — charts, calibration and preview still work.
* StickForge is a Windows app: it does not install anything on the headset and does not change the
  headset/ALVR dead zone settings. The virtual dead zones (zone 1 / zone 2) live in StickForge and
  work on the PC side, while only the stick X/Y values going to the game are replaced.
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

### 🌍 Язык интерфейса

Интерфейс доступен на **русском** (по умолчанию) и **английском** языках. Переключатель
**Русский / English** — внизу навигационной панели; выбор сохраняется в `settings.json`
(`AppSettings.Language`), а текущая страница переводится сразу, без перезапуска приложения.

### 📸 Скриншоты

> [!NOTE]
> PNG-файлов в репозитории пока нет. Снимите их один раз на машине с запущенным StickForge:
> `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\capture-screenshots.ps1`
> (подробности: [docs/screenshots/README.md](docs/screenshots/README.md)). Как только файлы
> появятся в `docs/screenshots/`, картинки ниже отобразятся автоматически.

| Панель управления | Мониторинг |
|:---:|:---:|
| ![Панель управления](docs/screenshots/01-dashboard.png) | ![Мониторинг](docs/screenshots/02-monitoring.png) |
| **Калибровка** | **Настройки коррекции** |
| ![Калибровка](docs/screenshots/03-calibration.png) | ![Настройки коррекции](docs/screenshots/04-correction-settings.png) |
| **Профили** | **Диагностика** |
| ![Профили](docs/screenshots/05-profiles.png) | ![Диагностика](docs/screenshots/06-diagnostics.png) |

### 🚀 Начало работы

**Требования**

* Windows 11 x64.
* .NET SDK 10 (`net10.0` / `net10.0-windows10.0.26100.0`).
* Windows App SDK и Windows SDK Build Tools (NuGet-пакеты, подтягиваются сборкой).
* Необязательно, только для сборки мостов ввода: MSVC с C++ toolset и Windows SDK (драйвер
  SteamVR — MinHook и `openvr_driver.h` уже лежат в `integration/steamvr/third_party`); Rust
  (rustup), исходники ALVR v20.14.1, FFmpeg и libclang (мост ALVR — см.
  [integration/alvr/README.md](integration/alvr/README.md)). Для самого StickForge ничего из
  этого не нужно: готовый `driver_stickforge.dll` уже лежит в `integration/steamvr/driver`.

**Сборка**

```powershell
dotnet build StickForge.slnx -c Debug -p:Platform=x64 -v:m --nologo
```

**Запуск** (упакованное WinUI 3-приложение; `dotnet run` регистрирует debug-идентичность через
WinApp CLI)

```powershell
dotnet run --project src\StickForge.App\StickForge.App.csproj -c Debug -p:Platform=x64 --no-build
```

По умолчанию закрытие окна скрывает StickForge в системный трей (переключатель «Оставаться в
системном трее», `runInTray`): коррекция и IPC-сервер продолжают работать в фоне. Клик по значку
в трее возвращает окно, пункт «Выход» завершает приложение.

**Тесты**

```powershell
dotnet test tests\StickForge.Core.Tests\StickForge.Core.Tests.csproj -c Debug --nologo
```

**Данные приложения** — `%LOCALAPPDATA%\Packages\4a72aa5b-54b3-4dc0-92bc-3ee39157a7b3_m4zktvcx1w1xm\LocalCache\Local\StickForge`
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
`integration\steamvr\uninstall.ps1`. Подробности — [integration/steamvr/README.md](integration/steamvr/README.md).

**Мост ALVR** — пропатчить и пересобрать server-драйвер ALVR, см.
[integration/alvr/README.md](integration/alvr/README.md) (`integration/alvr/apply_patch.ps1`).

### 📁 Структура репозитория

```
src/StickForge.Core           логика: коррекция, фильтры, калибровка, IPC-сервер, хранилище,
                              детекция шлема SteamVR / ADB
src/StickForge.App            WinUI 3 интерфейс: Панель управления, Мониторинг, Калибровка,
                              Настройки коррекции, Профили, Диагностика; локализация RU/EN
                              (Services/L10n.cs, Services/L10nStrings.cs)
tests/StickForge.Core.Tests   автотесты xUnit (361)
tools/StickForge.Probe        консольный имитатор моста ввода (проверка IPC вручную)
integration/steamvr           драйвер ввода SteamVR driver_stickforge.dll
                              (build.ps1, install.ps1, uninstall.ps1, готовый driver/)
integration/alvr              мост ALVR (Rust-патч) + apply_patch.ps1
docs/                         архитектура, протокол, детекция шлема, исследование ALVR,
                              план проверок, история статуса, скриншоты
scripts/                      ui_probe.ps1, smoke_shot.ps1, capture-screenshots.ps1
StickForge.slnx               решение (Core, App, Tests, Probe)
.github/workflows/ci.yml      GitHub Actions: сборка (Debug, x64) + тесты Core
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
* [docs/TEST_PLAN.md](docs/TEST_PLAN.md) — что реально проверено, что только тестами, что не
  проверено.
* [docs/STATUS.md](docs/STATUS.md) — история проверок и исправлений.
* [integration/alvr/README.md](integration/alvr/README.md) — мост ALVR: патч, сборка, откат.
* [integration/steamvr/README.md](integration/steamvr/README.md) — драйвер ввода SteamVR: сборка,
  установка, перехват, guard против двойной коррекции, ограничения.
* [docs/screenshots/README.md](docs/screenshots/README.md) — как снять скриншоты.

### ✅ Статус и ограничения

* Сборка (Debug, x64): **0 ошибок / 0 предупреждений**; тесты Core: **361/361**. Те же команды выполняет CI
  (`.github/workflows/ci.yml`, GitHub Actions `windows-latest`).
* Для активной коррекции нужен мост ввода (драйвер SteamVR или мост ALVR). Без моста StickForge
  работает в режиме наблюдения OpenVR (только чтение) — графики, калибровка и предпросмотр
  работают.
* StickForge — Windows-приложение: оно ничего не устанавливает в шлем и не меняет настройки
  мёртвой зоны в шлеме/ALVR. Виртуальные мёртвые зоны (зона 1 / зона 2) задаются в StickForge и
  работают на стороне ПК: подменяются только значения X/Y стика, которые уходят в игру.
* Подробная честная история того, что проверено, а что нет, — в
  [docs/STATUS.md](docs/STATUS.md) и [docs/TEST_PLAN.md](docs/TEST_PLAN.md).

### 📄 Лицензия

[MIT](LICENSE) © 2026 someb. В составе драйвера SteamVR используются MinHook (BSD 2-Clause, см.
`integration/steamvr/third_party/minhook/LICENSE.txt`) и заголовок драйвера OpenVR
(`openvr_driver.h` с уведомлением об авторских правах Valve; сам OpenVR публикуется Valve под
лицензией BSD 3-Clause).
