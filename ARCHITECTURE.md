# Архитектура StickForge

StickForge — Windows-приложение (C#, .NET 10, WinUI 3 / Windows App SDK) для компенсации дрифта
аналоговых стиков VR-контроллеров. Оно принимает сырые координаты стиков по loopback-протоколу
от моста ввода, считает скорректированные значения и возвращает их мосту, который подставляет
их в путь ввода SteamVR вместо сырых.

> Область действия: перехват ввода реализован двумя **мостами ввода** (клиенты IPC):
>
> * **драйвер SteamVR** `driver_stickforge.dll` (`integration/steamvr`, см. `integration/steamvr/README.md`) —
>   работает для любого шлема и любой SteamVR-игры, ALVR не нужен: драйвер ставит MinHook-хуки на
>   `IVRDriverInput_001..005` в `vrserver` и подменяет значения осей стиков в `UpdateScalarComponent`;
> * **модуль-мост в ALVR** (`integration/alvr`, патч `server_core`, `stickforge_bridge.rs`) — для тех,
>   кто запускает игры через ALVR.
>
> Если в процессе `vrserver` загружен `driver_stickforge.dll`, мост ALVR отключается (guard двойной
> коррекции) — значения не скорректируются дважды. Определение шлема и авто-профили работают по двум
> источникам — **ADB** (приоритет) и **SteamVR** (`HEADSET_DETECTION.md`) — и не зависят от ALVR.
> Один физический шлем — один авто-профиль: псевдонимы ключей (`deviceAliases`) связывают ADB-ключ
> и SteamVR/ALVR-ключ одного шлема, дубли сливаются при первом применении профиля
> (выживает профиль с пользовательским тюнингом, иначе активный — `HeadsetProfiles.PickMergeSurvivor`).
> Если ни один мост не подключён, приложение всё равно **наблюдает** контроллеры через SteamVR
> OpenVR API **только на чтение** (см. «Наблюдение OpenVR» ниже): стики видны в интерфейсе, работают
> калибровка и предпросмотр; скорректированные значения в SteamVR в этом режиме **не записываются** —
> это честно показано в интерфейсе и журнале.

## Компоненты

```
┌────────────────────────────┐    TCP 127.0.0.1:39531    ┌──────────────────────────────────┐
│ Мосты ввода (любой один):  │  36 байт запрос / 32 ответ │ StickForge.App (WinUI 3)          │
│  1) драйвер SteamVR        │ ─────────────────────────▶ │  StickForgeService                │
│  2) ALVR stickforge_bridge │ ◀───────────────────────── │   ├─ IpcServer (TcpListener)      │
└───────────┬────────────────┘                            │   │    ├─ StickProcessor L/R      │
            │ UpdateScalarComponent / map_button           │   │    │    ├─ фильтры           │
            ▼                                              │   │    │    ├─ калибровка        │
     SteamVR → игра                                        │   │    │    └─ адаптация         │
                                                           │   │    └─ CalibrationSession     │
┌────────────────────────────┐                            │   ├─ AppDataStore (JSON)         │
│ SteamVR (файлы)            │ ──── детекция шлема ─────▶ │   ├─ HeadsetDetector             │
│ vrserver.txt,              │      (только чтение)       │   │   (ADB + SteamVR)            │
│ steamvr.vrsettings         │                            │   │   + HeadsetProfiles          │
├────────────────────────────┤                            │   └─ OpenVrControllerObserver    │
│ adb.exe (USB)              │ ──── детекция шлема ─────▶ │        (OpenVR, только чтение)   │
└────────────────────────────┘                            └───────────────┬──────────────────┘
                                                                          │ VR_Init(Background)
┌────────────────────────────┐                            ┌───────────────▼──────────────────┐
│ SteamVR (OpenVR runtime)   │ ◀─── GetControllerState ── │ OpenVR: контроллеры, стики       │
│  IVRSystem (read-only)     │      (только чтение)       │ (анализ, калибровка, прогноз)    │
└────────────────────────────┘                            └──────────────────────────────────┘
```

### Наблюдение OpenVR (только чтение)

`src/StickForge.Core/Devices/OpenVrControllerObserver.cs` открывает `openvr_api.dll`
(SteamVR runtime) в режиме `VRApplication_Background` и опрашивает `IVRSystem::GetControllerState`
для левого и правого контроллеров (~100 Гц). Это **наблюдение**: OpenVR из обычного приложения не
позволяет записывать состояние контроллеров, поэтому скорректированные значения в SteamVR через
него не передаются.

* `OpenVrNativeDeviceSource` — P/Invoke: `VR_InitInternal`/`VR_ShutdownInternal`/
  `VR_GetGenericInterface`/`VR_IsRuntimeInstalled` (Cdecl), таблица `IVRSystem_026..022` (51
  указатель), вызовы `GetTrackedDeviceIndexForControllerRole`, `GetTrackedDeviceClass`,
  `IsTrackedDeviceConnected`, `GetStringTrackedDeviceProperty`, `GetControllerState` (StdCall).
  `VRControllerState_t` = 64 байта (`unPacketNum`, `ulButtonPressed`, `ulButtonTouched`,
  `Axis[5]`). Используются только функции чтения; ни одна функция записи не вызывается.
* `openvr_api.dll` ищется: явный путь → каталог/`bin\win64` → `runtime` из
  `openvrpaths.vrpath` → `%ProgramFiles(x86)%\Steam\steamapps\common\SteamVR\bin\win64`.
* Подключение выполняется только когда уже запущен процесс `vrserver` (чтобы не запустить SteamVR
  случайно); проверка процесса — раз в 1 с, повторные попытки подключения — не чаще 1,5 с,
  перепоиск контроллеров — раз в 500 мс. Всё (Init, опрос, Shutdown) — на одном фоновом потоке
  `StickForge OpenVR observer` (AboveNormal); `VR_ShutdownInternal` вызывается только на этом же
  потоке.
* Индексы контроллеров: `GetTrackedDeviceIndexForControllerRole(LeftHand/RightHand)`; если роль
  не назначена (`4294967295`, например пока сессия SteamVR не активна), выполняется fallback —
  перебор устройств класса Controller с серийным номером, оканчивающимся на `_Controller_Left` /
  `_Controller_Right` (или `_Left`/`_Right`).
* Кадр `OpenVrControllerFrame`: `Sequence`, валидность и X/Y каждого стика (`Axis0`: x, y),
  touch/click (бит 32 в `ulButtonTouched` / `ulButtonPressed`), `PacketNum`. Кадр поднимается,
  если валидна хотя бы одна сторона.
* Приёмник — `StickForgeService.OnOpenVrFrame`: кадр конвертируется в `IpcRequest` и передаётся в
  `CorrectionPipeline.ProcessObserved(in request, utcNow)` (анализ и запись истории/сэмплов есть,
  коррекция в ответ не применяется, бит `CorrectionApplied` не ставится, `PipelineSnapshot.Observation = true`).
   Если свежий кадр пришёл от моста ввода (драйвер SteamVR или мост ALVR;
   `IpcServer.LastFrameTimestamp` моложе 500 мс), кадры наблюдения в конвейер **не подаются** —
   у моста приоритет.
* Статус (`OpenVrObserverStatus`): доступность, запущен ли SteamVR, подключены ли контроллеры,
  серийники, путь к DLL, ошибка, счётчик кадров; `Describe()` даёт русскую строку для UI.
* Ошибки никогда не роняют приложение: при отказе `VR_InitInternal` (например код 108
  `HmdNotFound`, когда SteamVR запущен без шлема) статус показывает «Наблюдение OpenVR недоступно:
  OpenVR не инициализирован (код 108)», повторные попытки продолжаются; при остановке `vrserver`
  источник освобождается и статус сбрасывается.

### Проекты

| Проект | Назначение |
|---|---|
| `src/StickForge.Core` | Вся логика без внешних зависимостей: IPC-протокол и сервер, конвейер коррекции, фильтры, калибровка, профили, хранилище, детекторы шлема (ADB + SteamVR), read-only наблюдатель OpenVR. |
| `src/StickForge.App` | WinUI 3 интерфейс: Dashboard, Live Monitoring, Calibration, Correction Settings, Profiles, Diagnostics; сервис-обёртка `StickForgeService`. |
| `tests/StickForge.Core.Tests` | xUnit-тесты Core (361 тест). |
| `tools/StickForge.Probe` | Консольный имитатор моста ввода (клиент IPC) для проверки протокола без драйвера/ALVR. |
| `integration/alvr` | Rust-модуль моста `stickforge_bridge.rs`, скрипт применения патча, инструкция. |
| `integration/steamvr` | Драйвер ввода SteamVR `driver_stickforge.dll` (C++/MinHook), `build.ps1`, `install.ps1`/`uninstall.ps1`, инструкция. |

## Поток данных

1. Источник ввода сообщает об изменившихся значениях стиков:
   * драйвер SteamVR (`driver_stickforge.dll`) — в хуке `IVRDriverInput::UpdateScalarComponent` для
     `LEFT_THUMBSTICK_X/Y` или `RIGHT_THUMBSTICK_X/Y`;
   * мост ALVR — `server_core` вызывает `stickforge_bridge::intercept_buttons(entries)` на пакете
     `ClientControlPacket::Buttons` (OpenXR-клиент шлема присылает только изменившиеся значения).
2. Мост кэширует X/Y/touch/click обоих стиков и отправляет запрос `IpcRequest` (36 байт).
3. `IpcServer` (один слушающий сокет на `127.0.0.1`, настраиваемый порт) читает запрос, передаёт
   его в `CorrectionPipeline.Process`, формирует `IpcResponse` (32 байта) и отправляет обратно.
4. `CorrectionPipeline` вызывает `StickProcessor` для левой и/или правой стороны (только для
   сторон с `*_Valid`), обновляет снимок для UI, гистограмму/запись сигналов и метрики задержки.
5. Мост подставляет значения из ответа: драйвер — в тот же вызов `UpdateScalarComponent` (перед
   передачей в оригинальную функцию ввода SteamVR), мост ALVR — в записи `entries` → `map_button`
   → `SetButton` → SteamVR.
6. При любой ошибке на шагах 2–4 ввод не меняется: драйвер вызывает оригинальный
   `UpdateScalarComponent` с исходным значением, мост ALVR возвращает исходные записи: сырые
   значения идут в SteamVR без задержек и без потери функций контроллера.

**Параллельный канал (наблюдение OpenVR).** Если ни один мост ввода не активен (нет свежих кадров IPC
дольше 500 мс), `StickForgeService` подаёт в тот же конвейер кадры от `OpenVrControllerObserver`
через `CorrectionPipeline.ProcessObserved(in request, utcNow)`. В этом режиме:

* анализ, история и запись сэмплов, калибровка (в т.ч. авто) и адаптация нейтрали в Active
  Correction работают как обычно — стики видны в Dashboard / Live Monitoring / Diagnostics;
* в ответ ничего не применяется: `Applied = Raw`, бит `CorrectionApplied` не выставляется,
  `PipelineSnapshot.Observation = true`, в UI источник ввода подписан «наблюдение SteamVR
  (OpenVR) — только чтение»;
* в SteamVR ничего не записывается (OpenVR не даёт писать состояние контроллеров из приложения);
* как только любой мост ввода присылает свежий кадр, кадры наблюдения перестают подаваться в конвейер
  (приоритет у моста) — двойной обработки одного кадра нет.

## Алгоритм коррекции (на каждый стик)

`StickProcessor.Process`:

1. **Отбрасывание выбросов** — медиана последних N сырых отсчётов (окно 1/3/5 из `NoiseWindow`).
2. **Скоростной адаптивный ФНЧ** — One Euro (`minCutoff = 6·(1 − Smoothing)² + 0.35` Гц,
   `beta = 0.8`); при `Smoothing ≈ 0` выключен. Малые движения сглаживаются сильнее, быстрые —
   слабее (сохраняется отзывчивость).
3. **Компенсация дрифта** — вычитание нейтрального центра (калиброванного или отслеживаемого),
   умноженного на `DriftCompensationStrength`. Центр — это смещение покоя стика в координатах
   `[-1, 1]`, поэтому вычитание убирает постоянный и медленно меняющийся дрифт в любом направлении,
   включая диагональный, и возвращает стик в истинный ноль.
4. **Нормализация диапазона по 24 секторам** — если откалибрована граница (`SectorRadii`),
   дельта масштабируется по направлению, чтобы полный наклон стика достигал края `[-1, 1]`
   независимо от нелинейности/асимметрии по направлениям; без калибровки — тождественно.
5. **Чувствительность** — умножение на `Sensitivity`.
6. **Зона 1 (мёртвая зона) + кривая отклика** (`Deadzone`, `ResponseExponent`) и ограничение
   единичным кругом. Диапазоны радиусов — `Deadzone` 0..1, `HoldCenterRadius` 0..1 (эффективно
   не больше `Deadzone − HoldReleaseGap`), `MaxAdaptiveOffset` 0..1; `Deadzone = 1` гасит весь
   диапазон стика.
7. **Удержание «мёртвая зона 2.0»** (`HoldInDeadzone`, `HoldCenterRadius` — радиус отбоя, «зона 2»;
   всегда внутри зоны 1: `EffectiveHoldCenterRadius = min(HoldCenterRadius, Deadzone)`). Если стик
   вышел за `Deadzone` (зона 1) — его скорректированная позиция запоминается (`_holdValue`,
   защёлка `_holdLatched`). Если затем стик резко вернулся внутрь зоны 1, но ещё не дошёл до зоны 2
   (`|pos| > EffectiveHoldCenterRadius`) и палец остаётся на стике (touch не известен или
   `touched`) — в игру продолжает уходить запомненная позиция. Отбой (в игру идёт ровно 0) — когда
   стик встал в центр (ближе зоны 2) или палец снят. Отбой определяется по **сырому** отсчёту
   (`|ToStickSpace(raw)| ≤ EffectiveHoldCenterRadius`), а не по медиане и не по сигналу после
   One Euro: он срабатывает в том же кадре, а медиана и One Euro при этом сбрасываются на сырой
   отсчёт (если отфильтрованное значение ещё вне зоны 2), чтобы старая позиция не вернулась
   через фильтры на следующих кадрах (раньше после резкого отпускания фильтры отдавали старую
   позицию ещё 2–4 кадра, ≈20–40 мс при 100 Гц). Движения внутри зоны 1 без выхода за неё
   ничего не передают; новая команда — только после нового выхода за мёртвую зону.
8. **Применение**: в Active Correction в ответ уходит `corrected` (с учётом удержания), иначе —
   `raw`. В Correction Preview шаги 1–7 считаются полностью (результат и «прогноз» видны в UI), но в
   ответ уходит `raw`.

Фильтры и детекторы работают только в Correction Preview и Active Correction; в Passthrough и
Emergency Bypass они пропускаются (минимальная задержка, значения = сырые).

### Адаптивное отслеживание нейтрали

Включается только в Active Correction при `Tuning.AdaptiveCenter` и наличии центра в калибровке.
Обновляет центр на `Calibration.Center` (не более `MaxAdaptiveOffset` от базового `BaselineCenter`)
только когда стик **в покое**:

* гейт по модулю отфильтрованного сигнала: `0.22` при известном touch, `0.10` при неизвестном;
* гейт по скорости: не быстрее `0.6` ед/с (намеренное движение не обучает);
* накопление статистики Уэлфорда; обновление только после удержания покоя `1.5 с` (touch известен)
  или `3.0 с` (неизвестен), при количестве отсчётов ≥ 8 и стандартном отклонении ≤ `0.03`;
* шаг центра ≤ `0.01` за обновление, сглаживание `α = 1 − exp(−dt·AdaptiveRate)`.

### Автокалибровка центра

В Active Correction при `autoCalibrateOnRest` и отсутствии центра: если `|raw| ≤ 0.25` удерживается
`1.2 с` при std ≤ `0.03` — центр фиксируется как `Auto`.

### Ручная калибровка

`StickCalibrationSession` (отдельно для левого и правого стика):

1. `CenterCapturing` (~1.0 с): покой, `std ≤ 0.04`, `|raw| ≤ 0.5` → `CenterCaptured`.
2. `RangeSweeping` (`SweepDurationSeconds`, по умолчанию 6 с): обводка стика по кругу; по 24 секторам
   копятся максимальные радиусы.
3. Проверка: покрытие ≥ 80% секторов, максимальный радиус ≥ 0.5; иначе `Failed` с причиной
   (`InsufficientCoverage`, `InsufficientRange`, …).
4. Результат сохраняется в профиль (центр + границы секторов + шум покоя + время + источник).

Калибровка, профиль и настройки сохраняются в JSON (см. ниже). Сброс калибровки — в UI и API.

## Режимы

| Режим | Значения в игру | Анализ/фильтры | Адаптация/автокалибровка |
|---|---|---|---|
| Passthrough (0) | сырые | нет | нет |
| Correction Preview (1) | сырые | да (видно в UI) | нет |
| Active Correction (2) | скорректированные | да | да |
| Emergency Bypass (3) | сырые | нет | нет |

Correction Preview отличается от Active Correction **только** тем, что результат не уходит в игру:
конвейер считает всё так же (фильтры, мёртвые зоны 1/2, удержание), в UI оранжевая линия
«Передано в игру (прогноз)» показывает ровно то, что ушло бы в игру при активной коррекции, а в
игру передаётся сырое значение. Публикация режима: `CorrectionPipeline.SetMode` сразу публикует
копию `PipelineSnapshot` с новым `Mode` (без ожидания нового кадра), поэтому подписи «в игру» /
«в игру (прогноз)» в UI переключаются мгновенно.

Emergency Bypass — самый быстрый путь возврата к сырому вводу: конвейер не анализирует и не
фильтрует, сервер отвечает сырыми значениями (`Emergency` в статусе), кнопки/триггеры/трекинг/
вибрация продолжают работать. Выход из режима возвращает предыдущий режим (`previousMode`).

## Потоки и многопоточность

* **Поток приёма IPC** (`IpcServer`): один клиент (мост ввода — драйвер SteamVR или мост ALVR),
  последовательные запрос-ответ.
  Каждый запрос обрабатывается синхронно в этом же потоке — нет очередей и лишних переключений
  контекста; `CorrectionPipeline` защищён мьютексом от чтения из UI-потока.
* **Сервисный таймер** (`System.Threading.Timer` в `StickForgeService`, 100 мс): вызывает
  `Pipeline.Tick()`, применяет изменения калибровки, сохраняет изменённые настройки и поднимает
  `StateChanged`; каждые 20 тиков (≈2 с) опрашивает детектор шлема. Страницы UI по этому событию
  читают неизменяемый снимок `PipelineSnapshot` (`Volatile.Read`) и обновляются в UI-потоке.
  Файловый I/O детектора выполняется вне потока IPC.
* **Запись сигналов** (`SignalRecorder`) и сохранение настроек — с атомарной записью файлов
  (временный файл + `File.Move(overwrite: true)`).
* **Поток наблюдателя OpenVR** (`StickForge OpenVR observer`, фон, `AboveNormal`): раз в 1 с
  проверяет процесс `vrserver`; при его отсутствии источник освобождается (тот же поток вызывает
  `VR_ShutdownInternal`), при появлении — попытка подключения не чаще 1,5 с; перепоиск контроллеров
  раз в 500 мс; опрос `GetControllerState` с интервалом 10 мс (Sleep + короткий SpinWait для
  точности). Обработчики `FrameObserved` вызываются в `try/catch` — исключение в подписчике не
  роняет поток. Поток `IsBackground` — не мешает завершению приложения.
* Никаких блокирующих вызовов в потоке IPC, кроме короткой обработки (десятки микросекунд) и
  чтения снимка; сервер не ждёт UI.

## Надёжность

* **Fail-open на мосту**: нет соединения/таймаут/ошибка → исходные записи.
* **Fail-safe на сервере**: `IpcServer` переживает обрыв клиента, переподключение, мусор в
  сокете; при исключении в обработке запроса возвращается ответ-эхо (сырые значения), соединение
  не роняет приложение.
* **Отключение контроллера/ALVR/SteamVR**: мост просто перестаёт слать запросы; сервер видит
  закрытие сокета, логирует и ждёт; UI показывает «мост не подключён» без фиктивных данных.
  Детектор шлема при исчезновении `vrserver` переходит на `LastKnown` или «не обнаружен».
  Наблюдатель OpenVR при остановке `vrserver` освобождает источник и сбрасывает статус; при
  запущенном SteamVR без шлема `VR_InitInternal` возвращает ошибку (108 `HmdNotFound`) — она
  показывается в статусе и журнале одной строкой (без спама), попытки продолжаются.
* **Наблюдение OpenVR**: ошибки P/Invoke/инициализации перехватываются и превращаются в текст
  статуса; исключения в подписчиках кадров не роняют поток; статус обновляется не чаще раза в
  секунду (или при изменении), чтобы не нагружать UI.
* **Отсутствие двойной передачи**: мост заменяет записи X/Y в том же пакете, а не отправляет
  дополнительные; при ошибке пакет уходит сырым.
* **Ограничение времени**: таймауты моста 15 мс на чтение/запись (60 мс на первый обмен нового
  соединения), переподключение не чаще 500 мс; одиночный таймаут не рвёт соединение
  (запоздавший ответ дренируется по `seq`, разрыв — после 4 таймаутов подряд).
* **Настройки**: повреждённый/нечитаемый JSON не роняет приложение — используются значения по
  умолчанию; запись атомарная.

## Хранилище

`%LOCALAPPDATA%\StickForge` (приложение неупакованное — `WindowsPackageType=None`, данные лежат
в обычной файловой системе; при старом packaged-запуске это был `...\Packages\<id>\LocalCache\Local\StickForge`):

* `settings.json` — активный профиль, режим, `previousMode`, порт IPC, `autoCalibrateOnRest`,
  `logToDisk`, `sweepDurationSeconds`, `autoHeadsetProfiles`, `lastAutoDeviceKey`, `runInTray`
  (закрытие окна сворачивает приложение в системный трей и коррекция продолжает работать в фоне;
  по умолчанию `true`), геометрия плавающей панели (`correctionPanelPinned`, `correctionPanelX/Y`,
  `correctionPanelContentX/Y`).
* `profiles\<guid>.json` — профиль: имя, калибровки левого/правого стика, настройки (tuning)
  каждого стика, а для авто-профиля — `isAutoGenerated`, `deviceKey`, `deviceName`, `deviceDriver`,
  `deviceManufacturer`, `deviceModel`, `deviceSerial`, `deviceAliases` (псевдонимы ключей того же шлема:
  ADB-ключ + SteamVR/ALVR-ключ, до 8 записей).
* `logs\` — файлы журнала при `logToDisk`.
* Экспорт/импорт профиля — JSON-файл; импорт создаёт профиль с новым `Guid`.

## Сборка и публикация

* `dotnet build StickForge.slnx -c Debug -p:Platform=x64` — обычная сборка с россыпью файлов;
  `Debug` остаётся такой для быстрой итерации.
* Выкладка на GitHub: `.github/workflows/release.yml` на push тега `v*` собирает, тестирует и
  публикует single-file exe, считает SHA-256 и создаёт GitHub Release с `StickForge.App.exe` и
  `StickForge.App.exe.sha256` (`gh release create/upload`, `permissions: contents: write`).
  `.github/workflows/ci.yml` на каждый push/PR дополнительно отдаёт exe артефактом
  `StickForge-win-x64`. В репозиторий (и в клон) попадают только исходники: `bin/`, `obj/`,
  `dist/` в `.gitignore`, поэтому те самые ~300 файлов сборки в git не уходят.
* Сборка Release сама собирает один файл: `dotnet build src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64`,
  `dotnet build StickForge.slnx -c Release -p:Platform=x64` или *Build Solution* в Visual Studio
  (Release|x64) — на выходе в `dist\` в корне репозитория ровно один файл `StickForge.App.exe`
  (~89 МБ): .NET runtime, runtime Windows App SDK, все DLL и XAML/EN+RU-ресурсы упакованы внутрь
  (single-file, сжатие, self-extract в `%TEMP%\.net\StickForge.App` при первом запуске).
  `dotnet publish ... -c Release -p:Platform=x64`, `scripts\publish-release.ps1` и `publish.cmd`
  дают тот же файл. `Properties\PublishProfiles\win-x64.pubxml` намеренно не задаёт
  `PublishSingleFile` — профиль импортируется после тела csproj и перекрыл бы значение из него.
  `PublishDir` в csproj и во всех трёх pubxml для Release равен
  `$(MSBuildProjectDirectory)\..\..\dist\`. Release компилируется с `PublishReadyToRun=true`
  (быстрее старт, exe 88,7 МБ); с `-p:PublishReadyToRun=false` exe 69,5 МБ, но холодный старт
  медленнее.
* Автобандлинг Release-сборки — два target'а в конце `StickForge.App.csproj`.
  `_StickForgeBundleOnReleaseBuild` (`AfterTargets="Build"`, условие `Configuration != Debug`,
  `_IsPublishing != 'true'`, `StickForgeBundleOnBuild != 'false'`) вызывает `MSBuild` task на тот
  же проект с `Targets="Publish"` и
  `Properties="Configuration=...;Platform=...;RuntimeIdentifier=...;NoBuild=true;_IsPublishing=true"`.
  `_StickForgeRemoveLooseReleaseOutput` (`AfterTargets="_StickForgeBundleOnReleaseBuild"`) собирает
  `$(OutDir)**\*`, печатает число удаляемых файлов (счётчик — в отдельном свойстве
  `_StickForgeLooseOutputCount`: item-функция `Count()` внутри составного текста `Message` даёт
  MSB4184) и удаляет их вместе с `$(OutDir)` (`ContinueOnError="true"`), если `$(OutDir)` не пуст,
  существует и `GetFullPath(OutDir) != GetFullPath(PublishDir)`. Так исчезает промежуточный
  loose-вывод `bin\x64\Release\net10.0-windows10.0.26100.0\win-x64` (300 файлов / 170,3 МБ).
  Оба target'а пропускаются при `dotnet publish` (там `_IsPublishing=true` ставит .NET SDK) и в
  Debug. `-p:StickForgeBundleOnBuild=false` отключает упаковку (тогда в конце печатается
  напоминание `_StickForgeReleaseBuildHint`), `-p:StickForgeKeepLooseOutput=true` оставляет
  loose-файлы рядом с бандлом. Побочный эффект: после Release-сборки папки `bin\...\win-x64`
  нет, поэтому F5 / `dotnet run -c Release` могут не найти exe до пересборки с одним из флагов
  (Debug не затронут).
* Приложение ссылается на компонентный пакет `Microsoft.WindowsAppSDK.WinUI`, а не на метапакет
  `Microsoft.WindowsAppSDK`: без Widgets, AI, ML и Search (нет `onnxruntime.dll`, `DirectML.dll`,
  `Microsoft.Windows.Search.dll` и т. п.).
* `Microsoft.Windows.SDK.BuildTools.WinApp` не подключается: пакет нужен только для `dotnet run`
  *упакованных* приложений (регистрирует loose-layout MSIX через `winapp` CLI), у неупакованного
  проекта его target'ы неактивны (`_WinAppRunSupportActive=false`), а восстановление тянуло бы ~63 МБ.
  `dotnet run` идёт обычным путём .NET SDK и запускает `StickForge.App.exe` напрямую.
* Target `_StickForgeKeepOnlyEnglishAndRussianWinUIResources` в `StickForge.App.csproj` исключает
  из payload Windows App SDK (`MicrosoftWindowsAppSDKFilesExcluded`) все `*.mui`, кроме `en-us`
  и `ru-RU` (было ~90 языковых папок × 2 файла).
* Требования WinAppSDK к single-file: `EnableMsixTooling=true` (для встроенного `resources.pri`),
  `IncludeAllContentForSelfExtract=true` (Dll SxS redirection) и `WindowsPackageType=None` —
  приложение при этом остаётся неупакованным, MSIX не собирается. Из-за
  `IncludeAllContentForSelfExtract` .NET SDK пишет `NETSDK1244` — предупреждение подавлено через
  `NoWarn` в csproj.
* Версии NuGet-пакетов приложения закреплены: `Microsoft.WindowsAppSDK.WinUI` 2.7.2 и `Microsoft.Windows.SDK.BuildTools` 10.0.28000.3231 (было `Version="*"`): плавающая версия позволяла бы новому релизу пакета молча изменить релизную сборку. Тестовые пакеты (`Microsoft.NET.Test.Sdk` 17.14.1, `xunit` 2.9.3, `xunit.runner.visualstudio` 3.1.4, `coverlet.collector` 6.0.4) уже были закреплены.

## Интерфейс (WinUI 3, русский/английский)

* **Панель управления** — текущий режим, карточка «Мост ввода (IPC)» (показывается, когда виден
  ALVR или подключён хотя бы один клиент IPC), строка «Источник ввода» (мост ввода — драйвер
  SteamVR или ALVR / наблюдение OpenVR только для чтения / нет данных) и состояние наблюдателя,
  задержка обработки, активный профиль, живые значения левого/правого стика и график (подпись
  «Передано в игру» в Active Correction и «Передано в игру (прогноз)» в Correction Preview).
  При наблюдении OpenVR в режиме Active Correction показывается предупреждение, что коррекция без
  моста ввода в SteamVR не передаётся.
* **Мониторинг** — график сигналов в реальном времени, отдельные карточки левого/правого стика
  (сырое, после фильтра, скорректированное, «В игру» / «В игру (прогноз)», нейтраль, дрейф, шум;
  в Preview — прогноз), графики сигналов и задержки, границы зон на графике стика.
* **Калибровка** — ручная калибровка (центр + обводка 360°), прогресс, результат, сброс, отдельно
  для левого/правого стика; авто-применение к активному профилю.
* **Настройки коррекции** — ползунки/числовые поля параметров для каждого стика, сброс к
  значениям по умолчанию; визуальный предпросмотр: график стика, целиком построенный
  относительно нейтрали (калиброванного центра) — центр графика и есть нейтраль, векторы
  рисуются как `raw − neutral` / `filtered − neutral`, поэтому границы **зоны 1** (мёртвая
  зона, `Deadzone`, янтарная заливка) и **зоны 2** (радиус отбоя удержания, `HoldCenterRadius`,
  розовый пунктир) всегда концентричны ободу и перекрестию; радиус по направлению θ —
  `R · BoundaryAt(SectorRadii, θ) / Sensitivity` (отсюда 24-секторная форма при карте
  диапазона), без искусственного увеличения малых зон (ползунок меняет размер зоны на любом
  значении), с подписями радиусов в углу и легендой; при «Силе компенсации дрейфа» ≠ 1
  фактическая граница нуля смещается на `(сила − 1) × нейтраль`, а зоны на графике остаются
  вокруг нейтрали; оба радиуса настраиваются ползунками «Радиус жёлтой зоны — мёртвая зона
  (зона 1)» (`DeadzoneSlider`) и «Радиус отбоя — розовая граница зоны 2» (`HoldCenterSlider`) в
  карточке «Зоны 1 и 2» сразу под предпросмотром и их
  дублями в плавающей панели («Радиус жёлтой зоны (зона 1, мёртвая зона)», «Радиус отбоя
  (розовая зона 2)»); график кривой отклика со второй (розовой пунктирной) вертикалью зоны 2;
  пояснение удержания с текущими радиусами зон.
* **Профили** — карточка «Шлем SteamVR и автоматические профили» (имя, бейдж, детали, источник,
  переключатель авто-профилей, кнопка «Выбрать профиль шлема»), список профилей с бейджами
  «активный»/«шлем» и читаемыми контрастными подписями, действия: создать, сделать активным,
  дублировать, переименовать, удалить, экспорт/импорт.
* **Диагностика** — IPC-сервер (клиенты, кадры, ошибки, задержки), окружение и процессы
  (SteamVR: vrserver/vrmonitor/vrcompositor, OVRServer_x64, ALVR, шлем ADB/SteamVR, отдельно
  источники ADB и SteamVR, «Наблюдение OpenVR» и «Контроллеры OpenVR»), журнал событий, смена
  порта IPC.

Строка заголовка окна: «StickForge — Коррекция дрифта стиков VR-контроллеров · SteamVR»;
в шапке — выбор профиля, выбор режима, кнопка «Аварийный обход», статус моста.

**Фоновый режим (системный трей).** При `runInTray = true` (по умолчанию) закрытие окна не
завершает приложение: окно скрывается, иконка остаётся в системном трее, IPC-сервер и коррекция
продолжают работать. Клик по иконке (или пункт «Открыть StickForge») возвращает окно, пункт
«Выход» завершает приложение. При `runInTray = false` закрытие окна завершает процесс.

**Локализация (RU/EN).** Язык интерфейса переключается в нижней части навигационной панели
(«Русский» / «English», `LanguageCombo` в `MainWindow.xaml`) и сохраняется в `settings.json`
(`AppSettings.Language`, по умолчанию `ru`; значения нормализуются: всё, кроме `en`, — `ru`).
Русский — исходный язык: XAML и строки Core остаются русскими, а `Services/L10n.cs` переводит
их во время обхода визуального дерева (`L10n.Apply` в `Loaded` страниц и в
`MainWindow.ApplyLanguage` → `L10n.T` по словарю `Services/L10nStrings.cs`, плюс правила
`Composite` для составных строк Core: сообщений об ошибках ADB/OpenVR, `Describe()` наблюдателя,
описаний источника ввода и т. п.). Значения параметров, имена и данные профилей не переводятся.
При переключении языка `MainWindow.ApplyLanguage` заново применяет перевод к дереву и
пересоздаёт текущую страницу; бейджи внутри `DataTemplate` списка профилей переводятся
отдельно (`ProfilesPage.TranslateRealizedContainers`). Словарь (`En`, 600 записей) и правила
(`Composite`, 434 регулярных и фразовых) лежат в `Services/L10nStrings.cs`; `LanguageCombo`
помечен `Tag="l10n-skip"`, чтобы названия языков не переводились.

## Ограничения

* Драйвер ввода SteamVR `driver_stickforge.dll` собран (`integration/steamvr/build.ps1` → BUILD OK),
  установлен в `%LOCALAPPDATA%\StickForge\steamvr\driver` и прописан внешним драйвером в
  `openvrpaths.vrpath` (вместе с ALVR). Сквозная проверка «живой `vrserver` с драйвером → подмена
  стика в игре» не проводилась (требует запуска SteamVR с реальным шлемом); проверены сборка,
  загрузка DLL и guard двойной коррекции в мосте ALVR — см. `integration/steamvr/README.md`.
* Rust-мост ALVR пересобран с guard'ом двойной коррекции (`GetModuleHandleW(L"driver_stickforge.dll")`)
  и установлен (ALVR v20.14.1, `cargo build --release --features gpl`, EXIT_CODE=0;
  `%USERPROFILE%\Desktop\ALVRS\bin\win64\driver_alvr_server.dll`, оригинал — в
  `win64_original_20.14.1`). Связка «настоящий `stickforge_bridge.rs` (`_research\bridge_probe`) →
  IPC → пайплайн Active Correction → подмена X/Y в `entries`» проверена без шлема; живой поток
  `Buttons` от шлема и игра не проверялись — см. `TEST_PLAN.md`.
* Если ни драйвер SteamVR, ни мост ALVR не установлены (или приложение не запущено/не в трее),
  моста ввода нет: StickForge видит шлем (ADB/SteamVR), видит контроллеры и стики через
  **read-only наблюдение OpenVR**, строит графики, калибрует и считает прогноз, но **не может
  записать** скорректированные значения в SteamVR — для этого нужен драйвер ввода
  (`integration/steamvr`) или мост ALVR (`integration/alvr`).
* Наблюдение OpenVR проверено на живом SteamVR в состоянии «шлем/контроллеры не подключены»
  (инициализация с ошибкой 108 `HmdNotFound` обрабатывается штатно). Поток `GetControllerState` с
  реально подключёнными контроллерами в приложении ещё не наблюдался — проверены структура
  `VRControllerState_t` (64 байта), перечисление устройств и получение состояния через отдельную
  пробу `_research/openvr_probe`.
* Визуальная проверка интерфейса выполнялась через UI Automation (дерево элементов и тексты), без
  визуального просмотра скриншотов.
