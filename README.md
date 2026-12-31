<div align="center">

<img src="./Square150x150Logo.scale-200.png" alt="StickForge" width="120" />

# StickForge

**VR controller stick drift correction for SteamVR — Windows · WinUI 3 · .NET 10**

[English](#-english) · [Русский](#-русский)

[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?logo=windows11&logoColor=white)](#)
[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](#)
[![WinUI 3](https://img.shields.io/badge/UI-WinUI%203-512BD4?logo=windows)](#)
[![SteamVR](https://img.shields.io/badge/SteamVR-OpenVR-1b2838?logo=steam&logoColor=white)](#)
[![ALVR](https://img.shields.io/badge/ALVR-bridge-2f7d32)](#)
[![Tests](https://img.shields.io/badge/recorded%20tests-545%2F545-brightgreen)](#)

</div>

---

## 🇬🇧 English

**StickForge** is a Windows application for correcting analog stick drift in VR controllers. It was tested with Meta Quest 3 through ALVR + SteamVR and is designed around SteamVR controller drivers, so ALVR is not required when using the dedicated SteamVR input driver.

StickForge processes the analog X/Y coordinates of the sticks and can compensate for physical drift before the values reach a game. Buttons, triggers, grip, touch/click, tracking, pose, and haptics are not intended to be modified by the correction pipeline.

### ⚙️ How it works

```mermaid
flowchart LR
    A["VR controllers"] --> B["Input bridge\nSteamVR driver or ALVR bridge"]
    B -- "Raw X/Y over TCP\n127.0.0.1:39531" --> C["StickForge\nFiltering and drift correction"]
    C -- "Corrected X/Y" --> B
    B --> D["SteamVR → game"]
    E["OpenVR observation\nread-only"] -. "Live stick values" .-> C
```

1. **Input bridge** — raw stick coordinates are sent to StickForge over loopback TCP at `127.0.0.1:39531`. The documented protocol uses the `SFR1` magic value, a 36-byte request, and a 32-byte response. See [PROTOCOL.md](PROTOCOL.md).
2. **Correction** — StickForge processes each stick independently using filtering, drift compensation, range normalisation, sensitivity, dead-zone handling, and the response curve.
3. **Return to SteamVR** — the bridge substitutes the corrected X/Y values before they reach the game.
4. **Fail-open behaviour** — if the correction service is unavailable or does not respond in time, the bridge passes the raw value through instead of blocking controller input. The response limit is 15 ms per frame and 60 ms for the first exchange.
5. **Read-only observation** — without an input bridge, StickForge can observe controller state through OpenVR. In this mode, charts, calibration, and preview can work, but StickForge does not write corrected input back into SteamVR.

### 🎮 Modes

| Mode | Behaviour |
|---|---|
| **Passthrough** | Sends raw input unchanged; StickForge only observes it. |
| **Correction Preview** | Runs the correction pipeline and displays the predicted result, but sends the raw value to SteamVR. |
| **Active Correction** | Sends the corrected stick coordinates to SteamVR. |
| **Emergency Bypass** | Immediately returns to raw input. |

### 🧮 Correction pipeline

The left and right sticks are configured independently.

| Stage | Purpose |
|---|---|
| Median filter + One Euro filter | Reduces noisy samples and jitter while keeping latency low. |
| Drift compensation | Subtracts the calibrated centre multiplied by the compensation strength. The adaptive centre follows slow drift without learning from intentional stick movement. |
| Range normalisation | Uses a 24-direction map so a full tilt in any direction can reach the edge of the output range. |
| Sensitivity | Adjusts stick gain. |
| Dead zone — **zone 1** | Values inside the configured dead zone are treated as zero. |
| Response curve | Shapes the response, for example with a linear or exponential curve. |
| Hold — **zone 2** | Can preserve the last corrected position while the raw stick drifts back inside the dead zone, provided the stick has not returned to its release radius. The release radius is configurable. |

The hold stage keeps the last corrected position while the stick moves back inside zone 1, provided the finger is still on the stick and the raw sample has not returned inside the configured release radius (`HoldCenterRadius`). Release is determined from the raw sample in the same frame, avoiding a stale value after a quick release. The two zones are visualised in the stick chart and response-curve view. Their radii can be tuned separately for the left and right sticks.

### 🎧 Headset detection and automatic profiles

StickForge documents two headset-detection sources:

- **ADB** — uses `adb devices -l` and Android properties to identify a connected headset, for example Meta Quest 3. The device key is based on the ADB serial.
- **SteamVR** — uses SteamVR configuration and runtime information, including `vrserver.txt`, `steamvr.vrsettings`, `openvrpaths.vrpath`, and the `vrserver` process.

When both sources identify the same headset, ADB has priority. Device aliases are used to associate streaming-driver identities with the ADB identity so that one physical headset can keep one automatic profile. Automatic profiles can be disabled. The Profiles page supports creating, duplicating, renaming, activating, exporting, and importing JSON profiles.

More detail: [HEADSET_DETECTION.md](HEADSET_DETECTION.md).

### 📱 StickForge Mobile — Meta Quest companion

StickForge Mobile is documented as a Windows companion for managing a Meta Quest headset over ADB. The design includes:

- **Headset information** — serial number, model, Android version, battery level, and free space in `/data`.
- **App list** — installed applications, application icons, and an option to include system apps.
- **OpenXR layer workflow** — a planned/integrated workflow for installing the StickForge OpenXR layer into a game. APK signatures are checked before replacement because Android does not allow an app to be updated in place when the signing certificate differs.
- **Monitoring** — forwards a connection to the layer and reads live stick values and the active profile.
- **Correction preview** — uses emulated stick input because a single ADB channel cannot intercept the real controller sticks. The emulated samples are processed by the correction pipeline. The preview distinguishes raw input from corrected output.
- **Settings** — profile selection and per-stick tuning shared conceptually with the desktop app, with a live preview of the stick chart and response curve.

The Mobile implementation details and current limitations are described in [QUEST_MOBILE.md](QUEST_MOBILE.md). Standalone Quest feasibility and the OpenXR-layer approach are discussed in [QUEST_STANDALONE.md](QUEST_STANDALONE.md).

### 🌍 Interface language

The desktop app and StickForge Mobile are documented as supporting **English** and **Russian**. The language selector is located at the bottom of the navigation pane. The selected language is stored in the application settings (`AppSettings.Language`) and the interface is designed to update without restarting.

### 🖥️ Background operation and app data

The desktop app can stay running in the Windows system tray when its window is closed. The **Stay in the system tray** setting (`runInTray`) controls this behaviour; the correction service and IPC server can continue running in the background. Selecting the tray icon reopens the window, and the tray menu provides an Exit command.

Application settings, profiles, and logs are stored under `%LOCALAPPDATA%\StickForge` (including `settings.json` and `profiles\*.json`).

### 📸 Screenshots

The English-language screenshots show the interface in English.

| Dashboard | Live monitoring |
|:---:|:---:|
| ![Dashboard](./01-dashboard.png) | ![Live monitoring](./02-monitoring.png) |
| **Calibration** | **Correction settings** |
| ![Calibration](./03-calibration.png) | ![Correction settings](./04-correction-settings.png) |
| **Profiles** | **Diagnostics** |
| ![Profiles](./05-profiles.png) | ![Diagnostics](./06-diagnostics.png) |

### 🚀 Download and availability

Download the Windows x64 package: **[win-x64.debug.zip](https://github.com/SomeGuyScripter/StickForge/releases/download/Release/win-x64.debug.zip)**. Extract the ZIP and launch StickForge from the extracted folder.

### 🧩 Input bridges

StickForge documents two ways to connect the correction pipeline to SteamVR:

- **SteamVR input driver** — a dedicated external SteamVR server driver. The documented implementation hooks the SteamVR driver-input path and is intended to work with different headset/controller drivers without requiring ALVR. See [SteamIntegration.md](SteamIntegration.md).
- **ALVR bridge** — a patch to the ALVR server driver that sends stick input through the StickForge protocol. See [ALVRIntegration.md](ALVRIntegration.md).


If both bridges are loaded, the double-correction guard disables the ALVR bridge while the dedicated SteamVR driver is active.

### 📚 Technical documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — components, data flow, correction algorithm, threading, reliability, storage, interface, and localisation.
- [PROTOCOL.md](PROTOCOL.md) — the binary bridge protocol over TCP `127.0.0.1:39531`.
- [HEADSET_DETECTION.md](HEADSET_DETECTION.md) — ADB and SteamVR headset detection and automatic profiles.
- [ALVR_RESEARCH.md](ALVR_RESEARCH.md) — research into the ALVR-to-SteamVR input path and possible interception points.
- [QUEST_STANDALONE.md](QUEST_STANDALONE.md) — standalone Meta Quest limitations and the OpenXR-layer prototype approach.
- [QUEST_MOBILE.md](QUEST_MOBILE.md) — StickForge Mobile design and implementation notes.
- [TEST_PLAN.md](TEST_PLAN.md) — test scenarios, recorded verification, and unverified areas.
- [STATUS.md](STATUS.md) — development and verification history.
- [SteamIntegration.md](SteamIntegration.md) — SteamVR input-driver integration notes.
- [ALVRIntegration.md](ALVRIntegration.md) — ALVR bridge patch and build notes.
- [SCREENSHOTS.md](SCREENSHOTS.md) — screenshot names and historical capture instructions.

### ✅ Recorded status and limitations

- The latest results recorded in the development notes are **517/517 Core tests** and **28/28 Mobile tests** (545 total), with zero build errors and zero build warnings.
- Active correction requires an input bridge (the SteamVR driver or the ALVR bridge). Without a bridge, StickForge can work in OpenVR read-only observation mode.
- StickForge is a Windows application. The desktop correction described here is applied on the PC to the stick X/Y values sent to the game; it does not change the headset's own dead-zone settings.
- StickForge Mobile's preview uses emulated stick input. It does not represent a direct interception of the physical controller sticks over ADB.

### 📄 License

[PolyForm Noncommercial License 1.0.0](LICENSE).

---

## 🇷🇺 Русский

**StickForge** — приложение для Windows, предназначенное для коррекции дрейфа аналоговых стиков VR-контроллеров. Проект проверялся с Meta Quest 3 через ALVR + SteamVR и рассчитан на работу с драйверами контроллеров SteamVR. При использовании собственного драйвера ввода StickForge подключение через ALVR не требуется.

StickForge обрабатывает аналоговые координаты X/Y стиков и компенсирует физический дрейф до того, как значения попадут в игру. Кнопки, триггеры, хват, touch/click, трекинг, положение, ориентация и вибрация не должны изменяться конвейером коррекции.

### ⚙️ Как это работает

```mermaid
flowchart LR
    A["VR-контроллеры"] --> B["Мост ввода\nДрайвер SteamVR или мост ALVR"]
    B -- "Сырые X/Y по TCP\n127.0.0.1:39531" --> C["StickForge\nФильтрация и коррекция дрейфа"]
    C -- "Исправленные X/Y" --> B
    B --> D["SteamVR → игра"]
    E["Наблюдение OpenVR\nтолько чтение"] -. "Текущие значения стиков" .-> C
```

1. **Мост ввода** — исходные координаты стиков передаются в StickForge по локальному TCP-соединению `127.0.0.1:39531`. Документированный протокол использует сигнатуру `SFR1`, запрос размером 36 байт и ответ размером 32 байта. Подробности — в [PROTOCOL.md](PROTOCOL.md).
2. **Коррекция** — StickForge обрабатывает левый и правый стики независимо: фильтрует шум, компенсирует дрейф, нормализует диапазон, применяет чувствительность, мёртвые зоны и кривую отклика.
3. **Возврат в SteamVR** — мост подменяет исходные координаты X/Y исправленными до передачи значений игре.
4. **Безопасный обход при сбое (fail-open)** — если служба коррекции недоступна или не отвечает вовремя, мост передаёт исходное значение, а не блокирует ввод контроллера. Лимит ответа составляет 15 мс на кадр и 60 мс для первого обмена.
5. **Наблюдение без записи** — без моста ввода StickForge может наблюдать состояние контроллеров через OpenVR. В этом режиме доступны графики, калибровка и предпросмотр, но StickForge не записывает исправленный ввод обратно в SteamVR.

### 🎮 Режимы работы

| Режим | Поведение |
|---|---|
| **Passthrough** | Передаёт исходный ввод без изменений; StickForge только наблюдает за ним. |
| **Correction Preview** | Запускает весь конвейер коррекции и показывает прогноз, но в SteamVR отправляет исходное значение. |
| **Active Correction** | Передаёт в SteamVR исправленные координаты стика. |
| **Emergency Bypass** | Немедленно возвращает исходный ввод. |

### 🧮 Конвейер коррекции

Левый и правый стики настраиваются отдельно.

| Этап | Назначение |
|---|---|
| Медианный фильтр + One Euro | Убирает шум и дрожание отсчётов, сохраняя низкую задержку. |
| Компенсация дрейфа | Вычитает откалиброванный центр с учётом силы компенсации. Адаптивный центр отслеживает медленный дрейф, не обучаясь на намеренных движениях стика. |
| Нормализация диапазона | Использует карту из 24 направлений, чтобы полное отклонение в любом направлении достигало края выходного диапазона. |
| Чувствительность | Изменяет усиление стика. |
| Мёртвая зона — **зона 1** | Значения внутри заданной мёртвой зоны превращаются в ноль. |
| Кривая отклика | Меняет характер отклика, например на линейный или экспоненциальный. |
| Удержание — **зона 2** | Может сохранять последнее исправленное положение, пока сырой ввод возвращается внутрь мёртвой зоны, но ещё не достиг радиуса отпускания. Радиус отпускания настраивается. |

Этап удержания сохраняет последнее исправленное положение, пока стик возвращается внутрь зоны 1, если палец всё ещё касается стика и сырой отсчёт ещё не вернулся внутрь заданного радиуса отпускания (`HoldCenterRadius`). Отпускание определяется по сырому отсчёту в том же кадре, чтобы после быстрого отпускания не оставалось устаревшее значение. Обе зоны отображаются на графике стика и на графике кривой отклика. Радиусы можно настраивать отдельно для левого и правого стика.

### 🎧 Определение шлема и автоматические профили

В документации StickForge описаны два источника определения шлема:

- **ADB** — использует `adb devices -l` и свойства Android, чтобы определить подключённый шлем, например Meta Quest 3. Ключ устройства формируется на основе ADB serial.
- **SteamVR** — использует конфигурацию и данные среды SteamVR, включая `vrserver.txt`, `steamvr.vrsettings`, `openvrpaths.vrpath` и процесс `vrserver`.

Если оба источника обнаруживают один и тот же шлем, приоритет отдаётся ADB. Для связи идентификаторов потоковых драйверов с ADB используются псевдонимы устройств: один физический шлем должен соответствовать одному автоматическому профилю. Автоматические профили можно отключить. На странице «Профили» предусмотрены создание, дублирование, переименование, активация, экспорт и импорт профилей JSON.

Подробнее: [HEADSET_DETECTION.md](HEADSET_DETECTION.md).

### 📱 StickForge Mobile — компаньон для Meta Quest

StickForge Mobile описан как Windows-компаньон для управления шлемом Meta Quest через ADB. В проекте предусмотрены:

- **Информация о шлеме** — серийный номер, модель, версия Android, заряд батареи и свободное место в `/data`.
- **Список приложений** — установленные приложения, их иконки и переключатель отображения системных приложений.
- **Работа с OpenXR-слоем** — сценарий установки OpenXR-слоя StickForge в игру. Перед заменой APK проверяется подпись, потому что Android не позволяет обновить приложение на месте, если сертификат подписи отличается.
- **Мониторинг** — перенаправление соединения к слою, чтение текущих значений стиков и активного профиля.
- **Предпросмотр коррекции** — использует эмулируемый ввод стиков, поскольку один канал ADB не позволяет перехватить реальные стики контроллеров. Эмулируемые отсчёты обрабатываются настоящим конвейером коррекции. Сырой ввод и исправленный результат отображаются раздельно.
- **Настройки** — выбор профиля и настройка каждого стика, а также живой предпросмотр графика стика и кривой отклика.

Подробности реализации Mobile и текущие ограничения описаны в [QUEST_MOBILE.md](QUEST_MOBILE.md). Возможности standalone Quest и подход с OpenXR-слоем рассмотрены в [QUEST_STANDALONE.md](QUEST_STANDALONE.md).

### 🌍 Язык интерфейса

Согласно документации, настольное приложение и StickForge Mobile поддерживают **английский** и **русский** языки. Переключатель языка находится внизу навигационной панели. Выбор сохраняется в настройках приложения (`AppSettings.Language`), а интерфейс должен обновляться без перезапуска.

### 🖥️ Фоновый режим и данные приложения

Настольное приложение может продолжать работу в системном трее Windows после закрытия окна. За это отвечает настройка **«Оставаться в системном трее»** (`runInTray`): служба коррекции и IPC-сервер продолжают работать в фоне. Клик по значку возвращает окно, а в меню трея есть пункт «Выход».

Настройки приложения, профили и журналы хранятся в `%LOCALAPPDATA%\StickForge` (включая `settings.json` и `profiles\*.json`).

### 📸 Скриншоты

На скриншотах ниже показан интерфейс на русском языке.

| Панель управления | Мониторинг |
|:---:|:---:|
| ![Панель управления](./01-rudashboard.png) | ![Мониторинг](./02-rumonitoring.png) |
| **Калибровка** | **Настройки коррекции** |
| ![Калибровка](./03-rucalibration.png) | ![Настройки коррекции](./04-rucorrection-settings.png) |
| **Профили** | **Диагностика** |
| ![Профили](./05-ruprofiles.png) | ![Диагностика](./06-rudiagnostics.png) |

### 🚀 Скачать и запустить

Скачайте Windows-пакет для x64: **[win-x64.debug.zip](https://github.com/SomeGuyScripter/StickForge/releases/download/Release/win-x64.debug.zip)**. Распакуйте архив и запустите StickForge из распакованной папки.

### 🧩 Мосты ввода

В документации StickForge описаны два способа связать конвейер коррекции со SteamVR:

- **Драйвер ввода SteamVR** — отдельный внешний драйвер SteamVR. Описанная реализация перехватывает путь ввода драйвера SteamVR и рассчитана на работу с разными драйверами шлемов и контроллеров без обязательного использования ALVR. См. [SteamIntegration.md](SteamIntegration.md).
- **Мост ALVR** — патч серверного драйвера ALVR, который передаёт ввод стиков через протокол StickForge. См. [ALVRIntegration.md](ALVRIntegration.md).


Если загружены оба моста, защита от двойной коррекции отключает мост ALVR, пока активен отдельный драйвер SteamVR.

### 📚 Техническая документация

- [ARCHITECTURE.md](ARCHITECTURE.md) — компоненты, поток данных, алгоритм коррекции, потоки, надёжность, хранилище, интерфейс и локализация.
- [PROTOCOL.md](PROTOCOL.md) — бинарный протокол моста по TCP `127.0.0.1:39531`.
- [HEADSET_DETECTION.md](HEADSET_DETECTION.md) — определение шлема через ADB и SteamVR, автоматические профили.
- [ALVR_RESEARCH.md](ALVR_RESEARCH.md) — исследование пути ввода ALVR → SteamVR и возможных точек перехвата.
- [QUEST_STANDALONE.md](QUEST_STANDALONE.md) — ограничения standalone Meta Quest и подход с прототипом OpenXR-слоя.
- [QUEST_MOBILE.md](QUEST_MOBILE.md) — документация по проектированию и реализации StickForge Mobile.
- [TEST_PLAN.md](TEST_PLAN.md) — сценарии тестирования, записанные результаты и непроверенные области.
- [STATUS.md](STATUS.md) — история разработки и проверок.
- [SteamIntegration.md](SteamIntegration.md) — заметки об интеграции драйвера ввода SteamVR.
- [ALVRIntegration.md](ALVRIntegration.md) — патч и заметки по сборке моста ALVR.
- [SCREENSHOTS.md](SCREENSHOTS.md) — названия скриншотов и исторические инструкции по их созданию.

### ✅ Записанный статус и ограничения

- Последние результаты, записанные в заметках разработки: **517/517 тестов Core** и **28/28 тестов Mobile** (всего 545), ошибок и предупреждений сборки — 0.
- Для активной коррекции необходим мост ввода (драйвер SteamVR или мост ALVR). Без моста StickForge может работать в режиме наблюдения OpenVR только для чтения.
- StickForge — приложение для Windows. Описанная настольная коррекция выполняется на ПК над координатами X/Y стиков, которые передаются игре; настройки мёртвой зоны самого шлема не меняются.
- Предпросмотр StickForge Mobile использует эмулируемый ввод стиков. Он не является непосредственным перехватом физических стиков контроллеров через ADB.

### 📄 Лицензия

[PolyForm Noncommercial License 1.0.0](LICENSE).
