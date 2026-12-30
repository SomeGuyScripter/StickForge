# StickForge — статус проверки и журнал изменений

> Этот файл — история проверок и исправлений (перенесён из прежнего README.md).
> Актуальное описание проекта и инструкции — в [README.md](../README.md).

Приложение для Windows, которое исправляет дрифт аналоговых стиков VR-контроллеров
(проверялось на Meta Quest 3 через ALVR + SteamVR): перехватывает исходный аналоговый ввод
стиков, анализирует его, компенсирует физический дрейф и передаёт в SteamVR/игру только
скорректированные координаты. Кнопки, триггеры, хват, touch/click, трекинг, позиция,
ориентация и вибрация не меняются.

Перехват работает без ALVR — через собственный внешний драйвер SteamVR
(`integration/steamvr`, `driver_stickforge.dll`), а для пользователей ALVR есть также мост
ввода для ALVR (`integration/alvr`).

* **Интерфейс** — WinUI 3 (Windows App SDK), русский язык, стиль Windows 11.
* **Определение шлема и авто-профили** — по двум источникам: **ADB** (`adb devices -l`,
  `adb shell getprop` → «Meta Quest 3», ключ `adb:<serial>`) и **SteamVR** (`vrserver.txt`,
  `steamvr.vrsettings` → `LastKnown`, `openvrpaths.vrpath`, процесс `vrserver`). Если шлем
  обнаружен обоими способами, приоритет у ADB; если только одним — используется он. ALVR для
  детекции не используется; работают любые драйверы SteamVR.
* **Наблюдение контроллеров (OpenVR, только чтение)** — при запущенном SteamVR приложение читает
  состояние стиков через `IVRSystem::GetControllerState` (`openvr_api.dll`, `VRApplication_Background`),
  показывает сырой ввод/анализ/калибровку/прогноз в интерфейсе, когда мост ввода (IPC) не подключён.
  В SteamVR в этом режиме ничего не записывается — активная коррекция возможна только через мост
  ввода: драйвер ввода StickForge для SteamVR (`integration/steamvr`, работает с любыми драйверами
  контроллеров) или пропатченный ALVR (`integration/alvr`). Если загружены оба, мост ALVR
  автоматически отключается (guard по `driver_stickforge.dll`), чтобы коррекция не применилась дважды.
  Ограничение: с драйвером ALVR (`alvr_server`) SteamVR считает приложение legacy и
  `GetControllerState` возвращает `False` даже при подключённых контроллерах (IVRInput-вариант
  исследовался в пробе, но default-биндинги не применились) — см. `docs/TEST_PLAN.md`.
* **Предпросмотр vs активная коррекция** — «Предпросмотр» (Correction Preview) выполняет весь анализ
  и коррекцию тот же, что и «Активная коррекция», и показывает прогноз в интерфейсе (включая жёлтую
  линию «в игру (прогноз)»), но в SteamVR/игру отправляет сырой ввод. В «Активной коррекции» в игру
  уходит скорректированное значение (жёлтая линия «в игру»). Прочие режимы: Passthrough,
  Emergency Bypass.
* **Фоновый режим (системный трей)** — переключатель «Оставаться в системном трее после закрытия
  окна» (`runInTray`, по умолчанию включён): закрытие окна скрывает StickForge в трей, коррекция и
  IPC-сервер продолжают работать; значок в трее открывает окно по клику и даёт пункт «Выход».
* **Коррекция** — медианный фильтр → One Euro → вычитание адаптивного центра →
  направленная нормализация диапазона (24 сектора) → чувствительность → мёртвая зона и
  кривая отклика. Без обучения центра на намеренных движениях.
* **«Мёртвая зона 2.0» — удержание последней позиции за мёртвой зоной** (настраивается отдельно
  для левого и правого стика: `HoldInDeadzone`, `HoldCenterRadius`): если стик хотя бы раз вышел
  за мёртвую зону, его последняя скорректированная позиция запоминается и передаётся в игру; если
  дрейф возвращает стик внутрь зоны, но он не отцентрирован и палец на стике — приложение
  продолжает передавать запомненную позицию (в игру уходит то же значение, будто стик не
  двигался); когда стик вернулся ближе `HoldCenterRadius` к нейтрали или палец снят — отбой
  (в игру уходит ровно 0; отбой определяется по сырому отсчёту в том же кадре, не дожидаясь
  медианы и сглаживания); дёрганье внутри зоны без выхода за неё ничего не передаёт. Удержание
  работает, только если мёртвая зона больше радиуса возврата (иначе неактивно — интерфейс
  показывает это текстом-подсказкой). Обе зоны визуализируются на графике стика (границы зоны 1 —
  мёртвая зона, жёлтая заливка, и зоны 2 — радиус отбоя, розовый пунктир; график строится
  относительно нейтрали, поэтому зоны всегда по центру) и на графике кривой отклика; оба радиуса
  настраиваются ползунками «Радиус жёлтой зоны — мёртвая зона (зона 1)» и «Радиус отбоя —
  розовая граница зоны 2» в карточке «Зоны 1 и 2» сразу под предпросмотром и их дублями в
  плавающей панели.
* **«Настройки коррекции»** — сила компенсации, чувствительность, сглаживание, фильтрация шума,
  адаптивный центр, радиус жёлтой зоны (зона 1, мёртвая зона), радиус отбоя (розовая зона 2), удержание, кривая отклика, отдельно левый/правый стик,
  график стика с исходными/исправленными координатами и нейтралью, а также плавающая панель
  управления коррекцией поверх прокручиваемого содержимого (перетаскивается, закрепляется/открепляется,
  состояние и позиция сохраняются в `settings.json`).
* **Калибровка** — автоматическая (центр по покою) и ручная (центр + обводка 360°), отдельно
  левый/правый стик, сохранение/сброс, авто-применение профилей.

## Структура репозитория

```
src/StickForge.Core         логика: коррекция, фильтры, калибровка, IPC-сервер, хранилище, детекция SteamVR
src/StickForge.App          WinUI 3 интерфейс (Dashboard, Live Monitoring, Calibration,
                            Correction Settings, Profiles, Diagnostics)
tests/StickForge.Core.Tests автотесты xUnit (360 тестов)
tools/StickForge.Probe      консольный имитатор моста (проверка IPC вручную)
integration/steamvr         драйвер ввода SteamVR driver_stickforge.dll (см. integration/steamvr/README.md)
integration/alvr            Rust-мост для ALVR + скрипт патча (см. integration/alvr/README.md)
docs/                       архитектура, протокол, детекция шлема, исследование ALVR, план проверок
scripts/                    ui_probe.ps1 (UI Automation), smoke_shot.ps1
_research/ALVR              исходники и wiki ALVR (для сверки точки перехвата)
StickForge.slnx             решение (Core, App, Tests, Probe)
```

## Требования

* Windows 11 x64.
* .NET SDK 10 (проекты на `net10.0` / `net10.0-windows10.0.26100.0`).
* Windows App SDK 2.7.2 и Windows App SDK Build Tools (NuGet, подтягиваются сборкой).
* Для сборки моста ALVR — Rust (rustup), исходники ALVR v20.14.1, FFmpeg n7.1 gpl-shared и
  libclang (см. `integration/alvr/README.md`; собрано на rustc 1.101.0); для работы самого
  StickForge ничего из этого не требуется.
* Для сборки драйвера ввода SteamVR — MSVC с C++ toolset и Windows SDK (MinHook и
  `openvr_driver.h` уже в `integration/steamvr/third_party`); готовый `driver_stickforge.dll`
  уже лежит в `integration/steamvr/driver`.

## Сборка

```powershell
dotnet build StickForge.slnx -c Debug -p:Platform=x64 -v:m --nologo
```

Только приложение:

```powershell
dotnet build src\StickForge.App\StickForge.App.csproj -c Debug -p:Platform=x64 -v:m
```

## Запуск

Приложение неупакованное (WinUI 3, `WindowsPackageType=None`, Windows App SDK self-contained):
`StickForge.App.exe` запускается напрямую — двойным кликом или командой

```powershell
src\StickForge.App\bin\x64\Debug\net10.0-windows10.0.26100.0\win-x64\StickForge.App.exe
# или то же самое (dotnet run при необходимости сначала соберёт проект):
dotnet run --project src\StickForge.App\StickForge.App.csproj -c Debug -p:Platform=x64 --no-build
```

Рядом с exe лежат runtime-файлы Windows App SDK (`Microsoft.WindowsAppRuntime.dll`,
`Microsoft.ui.xaml.dll`, `CoreMessagingXP.dll`, …), поэтому ни регистрация пакета, ни Visual
Studio не нужны. До 28.12.2026 приложение было packaged (MSIX): прямой запуск exe без
идентичности пакета падал (`0xe0434352` в `KERNELBASE.dll` / `0xc000027b` в
`Microsoft.UI.Xaml.dll`), а работал только `dotnet run`, который через WinApp CLI регистрирует
debug-идентичность.

Остановка: закрыть окно (при `runInTray=true` окно сворачивается в трей — завершать через пункт
«Выход» в трее) или `Get-Process StickForge.App | Stop-Process -Force`.

Данные приложения (настройки, профили, журналы) хранятся в `%LOCALAPPDATA%\StickForge`
(см. `docs/ARCHITECTURE.md`). `settings.json` и `profiles\` из старого packaged-пути
`%LOCALAPPDATA%\Packages\4a72aa5b-54b3-4dc0-92bc-3ee39157a7b3_m4zktvcx1w1xm\LocalCache\Local\StickForge`
скопированы в новое место.

## Тесты

```powershell
dotnet test tests\StickForge.Core.Tests\StickForge.Core.Tests.csproj -c Debug --nologo
```

Проверка IPC вручную (имитатор моста, без ALVR):

```powershell
dotnet run --project tools\StickForge.Probe\StickForge.Probe.csproj -c Debug
```

## Документация

* [docs/ARCHITECTURE.md](ARCHITECTURE.md) — компоненты, поток данных, алгоритм, потоки,
  надёжность, хранилище, UI, ограничения.
* [docs/PROTOCOL.md](PROTOCOL.md) — бинарный протокол мост ↔ StickForge (TCP 127.0.0.1:39531).
* [docs/HEADSET_DETECTION.md](HEADSET_DETECTION.md) — как определяется шлем по ADB и SteamVR
  (приоритет ADB) и как работают авто-профили.
* [docs/ALVR_RESEARCH.md](ALVR_RESEARCH.md) — исследование цепочки ввода ALVR, точка
  перехвата, альтернативы (OpenVR-драйвер, P/Invoke, HID).
* [docs/TEST_PLAN.md](TEST_PLAN.md) — что реально проверено, что только тестами, что не
  проверено.
* [integration/alvr/README.md](../integration/alvr/README.md) — как применить и собрать мост ALVR.
* [integration/steamvr/README.md](../integration/steamvr/README.md) — драйвер ввода SteamVR: сборка,
  установка, перехват, guard против двойной коррекции с ALVR, ограничения.

## Статус проверки (честно)

**Проверено на этой машине:** сборка App и решения (0 ошибок / 0 предупреждений); 360/360
автотестов Core; запуск приложения; фоновый режим (системный трей): закрытие окна скрывает
приложение (процесс жив, лог «Окно скрыто в системный трей: коррекция продолжается в фоне»),
клик по значку в трее возвращает окно, IPC-сервер при скрытом окне продолжает отвечать
(32-байтные ответы, `mode=2`, `status=0x09`), переключатель «Оставаться в системном трее»
через UI Automation меняет `runInTray` в `settings.json` и поведение при закрытии окна
(`false` — процесс завершается); «мёртвая зона 2.0» и плавающая панель «Настроек коррекции»
через UI Automation: переключатель удержания, слайдер радиуса возврата, подсказка-статус,
строка «Удержание» в превью и в панели, синхронизация переключателей панели и страницы,
сохранение `holdInDeadzone`/`holdCenterRadius` в профиль и восстановление значения после
перезапуска приложения; авто-профиль по реальным файлам запущенного SteamVR
(«Meta Quest Pro», драйвер `alvr_server`), переименование авто-профиля при уточнении имени;
детекция шлема по ADB на подключённом по USB Meta Quest 3 («Meta Quest 3», ключ
`adb:2G0YC5ZH0104SS`) и приоритет ADB над SteamVR при одновременном наличии обоих источников;
работа страниц «Профили», «Диагностика», «Панель управления» через UI Automation (строки
«Источник ввода», «Наблюдение OpenVR», «Контроллеры OpenVR»); переключатель авто-профилей;
наблюдение OpenVR на живом SteamVR без шлема (ошибка 108 `HmdNotFound` показывается в статусе и
журнале, приложение не падает); проба OpenVR на живом SteamVR со шлемом (инициализация, FnTable
`IVRSystem_026`, перечисление устройств и контроллеров, размер `VRControllerState_t` = 64 байта);
применение/идемпотентность/откат `integration/alvr/apply_patch.ps1` на копии исходников ALVR;
размер/позиция/минимальный размер окна и отсутствие обрезанного содержимого на всех 6 страницах
(UI Automation при 1600×1050 и 1250×775, прокрутка `ScrollPattern`); показ «Моста ввода» при
видимом ALVR (проверено с `ALVR Dashboard.exe` и без него) и при подключённом IPC-клиенте
(индикатор «Мост ввода подключён · 127.0.0.1:39531», журнал «Мост ввода подключился к StickForge»);
исправление страницы «Профили»
(причина — колонка `Auto` с длинным переносимым текстом сжимала колонку `*` до нуля);
сборка Rust-моста ALVR в составе `alvr_server_openvr` 20.14.1 (rustc 1.101.0,
`cargo build --release --features gpl` → EXIT_CODE=0) и установка пропатченного драйвера
`%USERPROFILE%\Desktop\ALVRS\bin\win64\driver_alvr_server.dll` (оригиналы — в
`win64_original_20.14.1`); загрузка этого драйвера SteamVR (`vrserver.txt` 27.12.2026 14:47:44:
«Loaded server driver alvr_server (IServerTrackedDeviceProvider_004) from …\ALVRS\bin\win64\driver_alvr_server.dll»,
сервер ALVR работает внутри `vrserver.exe` и слушает UDP 9943 и TCP 7756); связка «настоящий
Rust-мост (`_research\bridge_probe` компилирует `stickforge_bridge.rs` и вызывает
`intercept_buttons`) → IPC → пайплайн Active Correction → ответ → подмена X/Y в `entries`» —
при запущенном StickForge мост получает скорректированные X/Y, при `STICKFORGE_DISABLE=1` или
недоступном порте возвращает исходные `entries` (fail-open); IPC-протокол через
`_research\ipc_probe.py` (32-байтные ответы, magic `SFR1`, `mode=2`, `status=0x09`,
17–63 мкс на кадр); наблюдение OpenVR на свежем SteamVR без шлема — ошибка 108 (`HmdNotFound`)
в статусе и журнале, без спама и падений; драйвер ввода SteamVR `driver_stickforge.dll`
собран (`integration\steamvr\build.ps1` → BUILD OK) и зарегистрирован в `openvrpaths.vrpath`
(внешний драйвер `%LOCALAPPDATA%\StickForge\steamvr\driver`), в живой сессии SteamVR с
драйвером `alvr_server` перехват подтверждён по логу драйвера (~184 запроса/с, ok≈requests,
timeouts=3, errors=0, avg≈134 мкс, connected=1, replaced≈stick); guard против двойной
коррекции с ALVR (`GetModuleHandleW("driver_stickforge.dll")` в `stickforge_bridge.rs`)
собран (`bridge_probe` компилирует мост, EXIT=0), ALVR пересобран и пропатченный
`driver_alvr_server.dll` установлен (hash совпадает, бэкап предыдущей версии —
`driver_alvr_server.dll.bridge-noguard.bak`); после замены «Мост ALVR» → «Мост ввода»
приложение запущено, IPC-клиент подключён (журнал: «Мост ввода подключился к StickForge»,
«Источник ввода: мост ввода (IPC) — коррекция передаётся в SteamVR»), IPC-ответы получены.

Исправление «коррекция в реальном времени» (28.12.2026, по логам живой сессии): драйвер
`driver_stickforge.dll` рвал соединение на одиночном таймауте и переподключался каждые ~31 мс
(в логе 831 подключение / 829 разрывов, 545 таймаутов, 4449 из 26148 обновлений стика
уходили без коррекции). Теперь одиночный таймаут не рвёт соединение (запоздавший ответ
дренируется по `seq`, до 6 подряд), таймауты 15 мс / 60 мс на первый обмен, разрыв — после 4
таймаутов подряд; в `IpcServer` потоки приёма/клиентов получили приоритет Highest, а запись в
журнал и событие состояния выполняются после первого ответа. Собраны: Core/App (0 ошибок,
0 предупреждений, 320/320 тестов), `driver_stickforge.dll` (249344 байта, доставлен в
`%LOCALAPPDATA%\StickForge\steamvr\driver\bin\win64` заменой файла, старый —
`driver_stickforge.dll.old-20261228`), ALVR `driver_alvr_server.dll` (доставлен заменой на
месте, старый — `driver_alvr_server.dll.old-20261228`), обновлены `docs/PROTOCOL.md`,
`docs/ARCHITECTURE.md`, `docs/ALVR_RESEARCH.md`, `integration/alvr/README.md`,
`integration/steamvr/README.md`. В живой сессии новый драйвер пока не проверялся: он
загрузится при следующем старте SteamVR (текущий `vrserver.exe` держит старую копию).

Исправление «мгновенный отбой зоны 2.0» (28.12.2026): после максимального отклонения и
резкого отпускания стика в центр мёртвой зоны 2 приложение ещё 2–4 кадра отправляло старую
позицию (воспроизведено: при «пружинном» возврате 0.9444, 0.9444, 0.7988, 0.5219 → 0, при
мгновенном 0.9444, 0.9444 → 0). Причина — отбой определялся по медиане 5 сырых отсчётов и по
сигналу после One Euro, которые отстают. Теперь отбой решается по сырому отсчёту: как только
сырое значение попадает в зону 2 (`|raw| ≤ EffectiveHoldCenterRadius`), в этом же кадре в игру
уходит 0, удержание снимается, а медиана и One Euro сбрасываются на сырой отсчёт, чтобы старая
позиция не вернулась через фильтры. Компромисс: одиночный выброс сырого значения ровно в
центр теперь тоже снимает удержание (раньше его отсекала медиана) — это цена отбоя без
задержки; выбросы наружу (к полному отклонению) по-прежнему отсекаются медианой. Собрано:
0 ошибок / 0 предупреждений, 323/323 теста (добавлены
`Hold_SnapReleaseToCentre_StopsOutputInTheSameFrame`,
`Hold_SpringReleaseThroughRing_StopsOutputAsSoonAsStickEntersZone2`,
`Hold_ReleaseDetectedOnRawSample_EvenWhileMedianStillShowsOldPosition`), `StickForge.Core.dll`
(`992cc59a…`) доставлен в `AppX`; приложение в момент доставки не было запущено — новый код
вступит в силу при следующем запуске.

Унификация авто-профилей шлема (28.12.2026): раньше при поочерёдной детекции ADB и SteamVR
создавались два авто-профиля — «Meta Quest 3» (ключ `adb:2G0YC5ZH0104SS`) и «Meta Quest Pro» (ключ
`steamvr:alvr_server:230YC0XXXX00XX`: ALVR отдаёт фиктивные модель и серийник), потому что
ключи устройства разные. Теперь один физический шлем получает один профиль: в авто-профиле
появились псевдонимы ключей (`deviceAliases`), приоритет ADB сохраняется, потоковые драйверы
(`alvr`, `virtualdesktop`, `vrdesktop`) связывают SteamVR-ключ с ADB-идентичностью (прямые PC-шлемы — нет),
SteamVR-профиль при появлении ADB перепривязывается к ADB-ключу (старый ключ становится псевдонимом), а уже
существующие дубли сливаются при первом же применении профиля (выживает профиль с пользовательскими настройками, иначе активный — `HeadsetProfiles.PickMergeSurvivor`; файл дубля
удаляется, в журнале — «Дублирующий авто-профиль «…» объединён с профилем шлема «…» и удалён»).
Флаппинг источников ADB ↔ SteamVR больше не считается новой сессией (`SameSessionMarker`).
Собрано: 0 ошибок / 0 предупреждений, 360/360 тестов (добавлено 37 тестов политики авто-профилей в
`HeadsetDetectorTests` и `AdbHeadsetDetectorTests`, включая `HasCustomTuning`, `PickMergeSurvivor` и
`LegacyDuplicateMerge_KeepsUserTuning_AndLeavesOneProfileFindableFromBothSources`); `StickForge.App.dll`
(`7eb1f6b0…`) и `StickForge.Core.dll` (`d28f7abd…`) доставлены в `AppX` при незапущенном приложении;
слияние легаси-дублей на диске выполнится при первом применении профиля новым кодом (после запуска
приложения); при слиянии выживает профиль с пользовательскими настройками, дубль удаляется.

**Не проверено:** реальные пакеты `Buttons` от живой сессии Quest 3 → ALVR (пропатченный) →
StickForge → SteamVR → игра (на момент проверки шлем не подключён, `adb devices` пуст);
поток
`GetControllerState` в приложении с реально подключёнными контроллерами (в живой сессии SteamVR с
драйвером `alvr_server` контроллеры находятся: `connected = True`, но `GetControllerState` = `False`;
`IVRInput` — `bActive = False`, default-биндинги манифеста не применились; причина не найдена);
живой дрифт физического стика (алгоритм проверен на синтетике); другие шлемы (только юнит-тесты);
визуальный вид интерфейса (только UIA/тексты); работа guard'а двойной коррекции в живом
`vrserver.exe` с одновременно загруженными `driver_stickforge.dll` и пропатченным ALVR (код
собран и установлен, но SteamVR после установки не запускался); сквозное чтение
скорректированных значений из SteamVR тестовой пробой (реальные контроллеры занимают роли 1/2).

**Ограничение:** для активной коррекции нужен мост ввода — драйвер ввода StickForge для SteamVR
(`integration/steamvr`) или пропатченный ALVR (`integration/alvr`). Драйвер SteamVR перехватывает
стики любых драйверов контроллеров, но если путь компонента или сторона контроллера не
распознаны, значение проходит без коррекции (fail-open, счётчики в логе драйвера). Без
установленного моста ввода StickForge определяет шлем (ADB/SteamVR) и видит стики через
read-only наблюдение OpenVR — графики, калибровка и предпросмотр работают, но записать
скорректированные значения в SteamVR не может.

**Чего приложение не делает:** оно не устанавливается в шлем (это Windows-приложение, а не APK),
не меняет настройки мёртвой зоны в самом шлеме/ALVR и не «лезет» в систему шлема. Вся логика
«мёртвой зоны 2.0» работает на стороне ПК при перехвате ввода: приложение подменяет только
значения стиков X/Y, которые уходят в игру; штатную мёртвую зону шлема/игры менять не требуется —
виртуальная мёртвая зона задаётся в StickForge, а удержание позиции маскирует дрейф.

Локализация RU/EN и документация (28.12.2026): в приложение добавлен английский язык с
переключателем «Русский / English» внизу навигационной панели (`LanguageCombo` в
`MainWindow.xaml`); выбор сохраняется в `settings.json` (`AppSettings.Language`, по умолчанию
`ru`). Русский — исходный язык: XAML и строки Core остаются русскими, перевод выполняется
обходом визуального дерева (`Services/L10n.cs`: `L10n.Apply`/`L10n.T` по словарю
`Services/L10nStrings.cs` — 600 записей — и 434 правилам `Composite` для составных строк Core).
При переключении языка текущая страница пересоздаётся (`MainWindow.ApplyLanguage`), бейджи
внутри `DataTemplate` списка профилей переводятся отдельно
(`ProfilesPage.TranslateRealizedContainers`). Собрано: 0 ошибок / 0 предупреждений, 361/361 тест
(добавлен `AppSettings_Language_DefaultsRu_CloneNormalizeAndRoundTrip`), файлы доставлены в
`AppX` (SHA256 совпали). Переключение языка в живом UI (клик по `LanguageCombo`, перевод
страниц) не проверялось — только сборка, тесты настроек и симуляция перевода строк Core.
Документация: README.md переписан как двуязычный (English + Русский), прежний текст перенесён
в `docs/STATUS.md`; добавлены `docs/screenshots/README.md`, `scripts/capture-screenshots.ps1`
(съёмка скриншотов через `PrintWindow` без переключения окон; скриншоты ещё не сняты) и
`.gitignore`; счётчики тестов в `docs/ARCHITECTURE.md` и `docs/TEST_PLAN.md` обновлены
(360 → 361), в `docs/ARCHITECTURE.md` добавлен раздел о локализации.

Публикация на GitHub (28.12.2026): из корня удалён случайный пустой файл `$null`; `.gitignore`
дополнен — игнорируется `integration/steamvr/build/` (промежуточные файлы MSVC: `.obj`, `.exp`,
`.lib` и машинно-зависимый `build_driver.bat`), но намеренно не игнорируется готовый пакет драйвера
`integration/steamvr/driver/bin/win64/driver_stickforge.dll` (шаблон `bin/` его исключал — добавлено
исключение `!integration/steamvr/driver/bin/`), чтобы `install.ps1` работал сразу после клона;
SHA256 этой DLL совпадает с `build\driver_stickforge.dll`, сама DLL новее исходника
`src\stickforge_driver.cpp`. Сухой прогон `git add -A` (`_research/gitignore_check.py`:
`git check-ignore --no-index` во временном репозитории) — в коммит попало бы 116 файлов (~2.4 МБ)
из 7668 файлов рабочей копии. В `integration/steamvr/README.md` и в README.md (EN/RU) отмечено,
что готовый DLL уже в репозитории и `build.ps1` нужен только после правки исходника.
Абсолютные пути вида `C:\Users\<имя>\Desktop\ALVRS\…` в документации заменены на
`%USERPROFILE%\Desktop\ALVRS\…` (10 вхождений в `docs/ALVR_RESEARCH.md`,
`docs/ARCHITECTURE.md`, `docs/STATUS.md`, `docs/TEST_PLAN.md`, `integration/alvr/README.md`);
имя пользователя осталось только в `src\StickForge.App\Package.appxmanifest`
(`Publisher="CN=someb"`, `PublisherDisplayName`), потому что оно входит в идентичность пакета
(от неё зависит семейство пакета и путь данных приложения).

Лицензия и CI (28.12.2026): добавлены `LICENSE` (MIT, © 2026 someb) и
`.github/workflows/ci.yml` (GitHub Actions, `windows-latest`: `setup-dotnet` 10.0.x →
`dotnet build StickForge.slnx -c Debug -p:Platform=x64 -v:m --nologo` →
`dotnet test tests\StickForge.Core.Tests\StickForge.Core.Tests.csproj -c Debug --no-build -v:q`);
в README добавлены разделы «License» / «Лицензия» и строки о CI в «Status». Проверено локально
ровно теми же командами: Debug — 0 ошибок / 0 предупреждений, 361/361; Release — 0 ошибок,
6 предупреждений `IL2026` (анализатор тримминга в `StickForge.App` на `JsonSerializer` в
`AppDataStore.cs`), тесты в Release — 361/361; поэтому README и CI остаются на Debug. Workflow на
GitHub ещё не запускался (репозиторий не залит).

Перевод в unpackaged (28.12.2026): `StickForge.App` больше не packaged-приложение —
`src\StickForge.App\StickForge.App.csproj`: добавлены `WindowsPackageType=None` и
`WindowsAppSDKSelfContained=true`, убраны `EnableMsixTooling=true` (и зависящие от него блоки
`Msix` ProjectCapability / `HasPackageAndPublishMenu`), `PublishTrimmed` выключен для всех
конфигураций (для WinUI 3 тримминг не поддерживается — заодно исчезли 6 предупреждений `IL2026`).
`launchSettings.json`: оставлен один профиль `StickForge` (`commandName: Project`).
`StickForge.slnx`: `Release|x64` собирал `StickForge.App` как x86 (в
`<Platform Solution="Release|x64" Project="x86" />`) — исправлено на x64, убран
`<Deploy Solution="*|x64" />` (он был нужен только MSIX-развёртыванию). Каталоги
`src\StickForge.App\bin`, `obj` очищены перед пересборкой; `Package.appxmanifest` оставлен в
проекте, но сборкой больше не используется (на случай возврата к MSIX).

Проверено сборкой (запуск приложения не выполнялся — ограничение сессии): Debug x64 — 0 ошибок /
0 предупреждений, тесты Debug 361/361; Release x64 — 0 ошибок / 0 предупреждений, тесты Release
361/361. В `bin\x64\{Debug,Release}\net10.0-windows10.0.26100.0\win-x64` теперь 439/438 файлов,
рядом с `StickForge.App.exe` лежат `Microsoft.WindowsAppRuntime.dll`, `Microsoft.ui.xaml.dll`,
`CoreMessagingXP.dll`, `Microsoft.WindowsAppRuntime.pri`, `Microsoft.WinUI.dll` и др.;
`AppxManifest.xml` и папки `AppX` больше нет (в packaged-режиме в папке было 495 файлов). Из
`StickForge.App.exe` через `mt.exe` извлечён встроенный манифест (~140 КБ, 2062 `activatableClass`,
в т.ч. `Microsoft.UI.Xaml.dll` и `Microsoft.WindowsAppRuntime.dll`) — self-contained WinRT-активация
настроена. Код приложения не использует `Package.Current` / `ApplicationData.Current` (только
`AppDataStore` на обычной файловой системе), пикеры файлов инициализируются через
`InitializeWithWindow` — от идентичности пакета ничего не зависит. `settings.json` и `profiles\`
скопированы из `%LOCALAPPDATA%\Packages\4a72aa5b-54b3-4dc0-92bc-3ee39157a7b3_m4zktvcx1w1xm\LocalCache\Local\StickForge`
в `%LOCALAPPDATA%\StickForge` (рядом уже лежал `steamvr\driver`). Документация обновлена: README.md
(запуск, путь данных, статус — EN/RU), `docs\ARCHITECTURE.md` (раздел «Хранилище»),
`docs\TEST_PLAN.md` (строки о Release и о запуске), этот файл. Дополнительно: `dotnet publish`
(Debug, x64) проверен — в `src\StickForge.App\bin\Debug\net10.0-windows10.0.26100.0\win-x64\publish\`
433 файла (234 МБ), есть `StickForge.App.exe` и runtime-файлы Windows App SDK (папка после проверки
удалена); из корня репозитория удалён случайный дубликат `Square150x150Logo.scale-200.png`
(байт-в-байт совпадал с `src\StickForge.App\Assets\Square150x150Logo.scale-200.png`), в коммит
попадает 118 файлов.

Уменьшение релизной сборки (28.12.2026): цель — «очень мало файлов» в Release (было 362 файла /
233,9 МБ в loose-сборке). 1) `src\StickForge.App\StickForge.App.csproj`: `PackageReference`
`Microsoft.WindowsAppSDK` → `Microsoft.WindowsAppSDK.WinUI` (2.7.2). Метапакет тянул Widgets, AI, ML
и Search — ушли `onnxruntime.dll` (23 МБ), `DirectML.dll` (18,3 МБ), `Microsoft.Windows.Search.dll`,
`Microsoft.Asg.*`, `Microsoft.Windows.AI.*`; остались Base, Foundation, InteractiveExperiences, WinUI
и WebView2. 2) Target `_StickForgeKeepOnlyEnglishAndRussianWinUIResources`
(`BeforeTargets=AddMicrosoftWindowsAppSDKPayloadFilesFromComponents`) заполняет
`MicrosoftWindowsAppSDKFilesExcluded` всеми `*.mui` из `runtimes-framework\win-<arch>\native\<lang>\`,
кроме `en-us` и `ru-RU` (было 84 языка × 2 файла = 168 `.mui` и 80+ языковых папок;
`SatelliteResourceLanguages` на native `.mui` не влиял). 3) В Release (Condition `'$(Configuration)' != 'Debug'`)
включены `PublishSingleFile`, `EnableCompressionInSingleFile`, `IncludeAllContentForSelfExtract`,
`EnableMsixTooling`, `DebugType=none`, `DebugSymbols=false`,
`AllowedReferenceRelatedFileExtensions=none` и `NoWarn=$(NoWarn);NETSDK1244` (WinAppSDK требует
`IncludeAllContentForSelfExtract`, из-за чего .NET SDK пишет NETSDK1244). `EnableMsixTooling=true`
нужен WinAppSDK для встроенного `resources.pri` в single-file; MSIX при этом не включается
(`WindowsPackageType=None`). Убран бесполезный `SatelliteResourceLanguages`. 4) В
`Properties\PublishProfiles\win-x64.pubxml` удалена строка `<PublishSingleFile>False</PublishSingleFile>` —
профиль импортируется после тела csproj и перекрывал `true` из csproj (из-за этого первый
`dotnet publish -c Release -p:Platform=x64` дал 283 loose-файла вместо одного exe); на её месте
комментарий. 5) Добавлен `scripts\publish-release.ps1` (публикация + вывод размера; проверяет, что
в Release ровно один файл; если запущен `StickForge.App.exe`, скрипт не убивает его, а просит
закрыть — работающий exe блокирует `bin\x64\Release\...\win-x64` и сборка падает с MSB3026/
MSB3027); в `.github\workflows\ci.yml` добавлен шаг публикации через этот скрипт.

Результат: loose-сборка Release (`bin\x64\Release\net10.0-windows10.0.26100.0\win-x64`) — 300
файлов / 170,3 МБ (`.dll` 243, `.winmd` 25, `.png` 9, `.xbf` 8, `.mui` 4, `.pri` 4, `.exe` 3, `.json` 2,
`.html` 1, `.ico` 1; папки `Assets`, `en-us`, `Microsoft.UI.Xaml`, `ru-RU`, `Views`), `.pdb` больше
нет. `dotnet publish src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64` — 0
предупреждений / 0 ошибок, в `src\StickForge.App\bin\Release\net10.0-windows10.0.26100.0\win-x64\publish\`
ровно один файл `StickForge.App.exe` 88,7 МБ (84,6 МиБ), без `.pdb`. Проверено: Debug x64 — 0
ошибок / 0 предупреждений, тесты Debug 361/361; тесты Release 361/361; Release x64 — 0 ошибок / 0
предупреждений; `dotnet msbuild -getProperty` — в Debug `PublishSingleFile` пуст (обычная сборка),
в Release `true`. Запуск опубликованного single-file exe не выполнялся (ограничение сессии: не
запускать приложение); при первом запуске он распаковывается в `%TEMP%\.net\StickForge.App`.
Во время проверки пользователь запускал `StickForge.App.exe` из `bin\x64\Release\...\win-x64`
(процесс держал `StickForge.Core.dll` — сборка в эту папку падала с MSB3026/MSB3027, пришлось
публиковать с `-p:OutputPath=...` во временную папку) — то есть распакованный Release-exe
запускается напрямую. Документация: README.md (разделы «Release (one file)» / «Release (один
файл)», структура `scripts/`, статус), `docs\ARCHITECTURE.md` (раздел «Сборка и публикация»),
`docs\TEST_PLAN.md` (строка о публикации), этот файл.
То же исправление сделано в остальных профилях публикации `Properties\PublishProfiles\win-x86.pubxml` и
`win-arm64.pubxml` (там тоже стояло `<PublishSingleFile>False</PublishSingleFile>`); проверено
`dotnet msbuild -p:Configuration=Release -p:Platform=ARM64|x86 -getProperty:PublishSingleFile` → `true`
(Release), в Debug — пусто. Ссылка на логотип в `README.md` (строка 3) исправлена:
`src/StickForge.App/Assets/Square150x150Logo.scale-200.png` (файла в корне нет после чистки
репозитория); в `docs\screenshots\README.md` добавлено, что для съёмки подойдёт и опубликованный
однофайловый exe. Повторный сухой прогон `.gitignore` (`_research\gitignore_check.py`): в коммит
попадает 119 файлов / 2 435 360 байт (добавился `scripts\publish-release.ps1`; `bin\Release\...\publish\StickForge.App.exe`
(88,7 МБ) игнорируется).
Сравнение ReadyToRun (28.12.2026): `dotnet publish ... -p:PublishReadyToRun=false` (во временную
`PublishDir`) → `StickForge.App.exe` 69 546 117 байт (66,3 МиБ) вместо 88,7 МБ с ReadyToRun
(R2R раздувает `Microsoft.Windows.SDK.NET.dll` с ~26 до 57,8 МБ). В csproj оставлен
`PublishReadyToRun=true` (быстрее старт); вариант без R2R описан в README и ARCHITECTURE как
опция. Временные папки после сравнения удалены; штатный `publish\StickForge.App.exe` не
затронут (88 723 106 байт).
Удалена ненужная зависимость сборки (28.12.2026): из `src\StickForge.App\StickForge.App.csproj`
убран `PackageReference Microsoft.Windows.SDK.BuildTools.WinApp` (0.9.0) — он ставит свои MSBuild-
targets только для `dotnet run` *упакованных* приложений (регистрация loose-layout MSIX через
`winapp.exe`), а в этом unpackaged-проекте они неактивны: `dotnet msbuild -getProperty:_WinAppRunSupportActive`
→ `false` и в Debug, и в Release. Пакет содержал только build-time инструменты (`tools\win-x64\winapp.exe`
53 МБ, `WinApp.DevTools.*`, `libSkiaSharp.dll`, `libHarfbuzzSharp.dll`; архив nupkg 63,7 МБ) и в
вывод сборки/публикации не попадал — на состав и размер файлов удаление не влияет, сокращается
только восстановление (`project.assets.json` теперь без `Microsoft.Windows.SDK.BuildTools.WinApp`,
остались `Microsoft.Windows.SDK.BuildTools` 10.0.28000.3231 + `...BuildTools.MSIX` 1.7.251221100,
`Microsoft.WindowsAppSDK.{Base,Foundation,InteractiveExperiences,WinUI}` 2.7.2, `Microsoft.Web.WebView2`).
Перепроверено после правки: Debug x64 — 0 ошибок / 0 предупреждений, Release x64 — 0 ошибок /
0 предупреждений, тесты 361/361 в Debug и в Release, `scripts\publish-release.ps1` → `Files: 1, total
84,6 MB` (`StickForge.App.exe` 88 723 390 байт), снова 0 предупреждений. Замер loose-сборки Release
(`bin\x64\Release\...\win-x64`): 300 файлов / 170,3 МБ (`.dll` 243, `.winmd` 25, `.png` 9, `.xbf` 8,
`.pri` 4, `.mui` 4, `.exe` 3, `.json` 2, `.html` 1, `.ico` 1) — уточнённое значение, в документации
ранее стояло 178,6 МБ. Запуск приложения не выполнялся (ограничение сессии).

Публикация на GitHub (28.12.2026): разобрано, что именно уходит пользователям. Loose-каталог
`bin\x64\Release\...\win-x64` (300 файлов / 170,3 МБ) — это промежуточный вывод сборки, он в
`.gitignore` (`bin/`), как и `obj/`, и `publish/`; в репозиторий попадают только исходники.
Отдаётся ровно один файл — `src\StickForge.App\bin\Release\net10.0-windows10.0.26100.0\win-x64\publish\StickForge.App.exe`
(88 723 390 байт). Разбор single-file бандла (`_research\bundle_walk.py`): в манифесте в конце
файла 291 запись (230 `.dll`, 25 `.winmd`, 9 `.png`, 8 `.xaml`, 4 `.mui`, 4 `.pri`, 3 `.pubxml`,
3 `.json`, 1 `.exe`, 1 `.ico`, 1 `.appxmanifest`, 1 `.manifest`, 1 `.html`), суммарно 219,4 МБ
несжатого содержимого (74,5 МБ в сжатом виде); крупнейшие — `StickForge.App.r2r.dll` (103,2 МБ →
36,4), `Microsoft.Windows.SDK.NET.dll` (26,1 → 6,4), `Microsoft.ui.xaml.dll` (14,5 → 5,4),
`Microsoft.UI.Xaml.Controls.dll`, `Microsoft.WinUI.dll`, `System.Private.CoreLib.dll`. Нативные
библиотеки рантайма (`coreclr.dll`, `clrjit.dll`, `clrgc.dll`, `clretwrc.dll`, `hostfxr.dll`,
`hostpolicy.dll`, `msquic.dll`, `mscordaccore*`, `mscordbi.dll`, `mscorrc.dll`,
`System.IO.Compression.Native.dll`, `Microsoft.DiaSymReader.Native.amd64.dll`, `createdump.exe`)
не лежат отдельными записями — они статически слинкованы в `singlefilehost`: PE-заголовок
самого exe занимает 10 492 416 байт (9 секций, включая `.CLR_UEF`, `.rsrc` 1,86 МБ с
activatableClass-манифестом и `.reloc`, конец данных ровно на смещении первого entry бандла),
а имён `coreclr.dll`/`hostpolicy.dll` в файле нет. Скомпилированные `.xbf` в бандле заменены
исходными `.xaml` — их встраивает в `.pri` включённый `EnableMsixTooling=true` (причина, по
которой он нужен для single-file). Добавлено: `.github\workflows\release.yml` (push тега `v*` →
сборка, тесты, публикация, SHA-256, GitHub Release через `gh release create --draft` →
`gh release upload` → `gh release edit --draft=false`), в `ci.yml` — шаг
`actions/upload-artifact@v4` с `StickForge.App.exe` (артефакт `StickForge-win-x64`), в README
(EN/RU) — блоки «Download» / «Скачать» со ссылкой на `../../releases/latest` и `../../actions`
(Windows 10 1809+ x64, распаковка в `%TEMP%\.net\StickForge.App` при первом запуске,
предупреждение SmartScreen, ~220 МБ кэша) и строки про оба workflow в структуре репозитория.
Проверено: оба YAML парсятся PyYAML, многострочные `run:`-блоки проходят парсер PowerShell.
Локально инициализирован git-репозиторий (`git init -b main`) и сделан первый коммит; remote
ещё не добавлен — репозиторий на GitHub создаёт пользователь.

Кросс-проверка комплектности бандла (`_research\deps_vs_bundle.py`, 28.12.2026): из бандла извлечён
встроенный `StickForge.App.deps.json` (смещение 88 669 994, размер 36 723 байта), взят активный
таргет `.NETCoreApp,Version=v10.0/win-x64` (9 библиотек: `Microsoft.Web.WebView2` 1.0.3719.77,
`Microsoft.Web.WebView2.Core.Projection`, `Microsoft.WindowsAppSDK.{Foundation,InteractiveExperiences,WinUI}`
2.7.2, `StickForge.App/1.0.0`, `StickForge.Core/1.0.0`, `runtimepack.Microsoft.NETCore.App.Runtime.win-x64/10.0.16`,
`runtimepack.Microsoft.Windows.SDK.NET.Ref/10.0.26100.87`); в нём 201 runtime-ассет (198 `runtime` +
3 `native`: `WebView2Loader.dll`, `Microsoft.WindowsAppRuntime.Bootstrap.dll`,
`Microsoft.Windows.ApplicationModel.Background.UniversalBGTask.dll`). В бандле записи лежат
плоско (по имени файла), поэтому сравнение по basename: **0 ассетов из `deps.json` отсутствуют в
бандле** — все 201 на месте. Остальные 90 записей бандла `deps.json` не упоминает: это payload
Windows App SDK (нативные `.dll`, 25 `.winmd`, `.pri`, `.mui` en-us/ru-RU, `.xaml`), файлы
приложения (`Assets\*`, `Views\*.xaml`, `App.xaml`, `MainWindow.xaml`, `app.manifest`,
`Package.appxmanifest`, 3 `.pubxml`, `launchSettings.json`), сам `StickForge.App.deps.json`,
`StickForge.App.runtimeconfig.json` и `StickForge.App.r2r.dll` (ReadyToRun-образ сборки, 103,2 МБ).
Итог: ни одного «потерянного» файла — единственный exe самодостаточен.

Вывод релиза вынесен в `dist\` (29.12.2026): пользователь после обычной сборки Release видел
~300 файлов в `src\StickForge.App\bin\x64\Release\net10.0-windows10.0.26100.0\win-x64\` и
принимал их за релиз (папка `bin\Release\...\publish\` к тому моменту вообще отсутствовала).
Изменено: `PublishDir` для Release (в `StickForge.App.csproj` и во всех трёх
`Properties\PublishProfiles\win-*.pubxml`) → `$(MSBuildProjectDirectory)\..\..\dist\`, то есть
`dist\StickForge.App.exe` в корне репозитория; Debug остаётся `bin\Debug\...\publish\`.
`scripts\publish-release.ps1` после успешной публикации удаляет промежуточный вывод сборки
(`OutDir`, 300 файлов; `-KeepLooseOutput` — оставить); добавлен `publish.cmd` — двойной клик в
корне репозитория (вызывает тот же скрипт, печатает `Done: ...\dist\StickForge.App.exe`).
`dist/` добавлен в `.gitignore`; пути обновлены в `ci.yml` (артефакт `dist/StickForge.App.exe`),
`release.yml` (оба `$exe = 'dist\StickForge.App.exe'`), README (EN/RU: блоки Release + врезка
«Что за ~300 файлов в bin\x64\Release\...» + `publish.cmd` в структуре), ARCHITECTURE и
TEST_PLAN. Проверено: XML csproj/pubxml, YAML обоих workflow, парсер PowerShell — OK;
`dotnet msbuild -getProperty:PublishDir` → Release `...\src\StickForge.App\..\..\dist\`,
Debug `bin\Debug\...\publish\`; `scripts\publish-release.ps1` → `Publish folder: ...\dist\`,
`Files: 1, total 84,6 MB`, `Removed intermediate build output (300 files)`, после чего
`bin\x64\Release\net10.0-windows10.0.26100.0\win-x64` отсутствует; `publish.cmd` прогнан с
`echo.|` до конца; `dist\StickForge.App.exe` (88 723 961 байт) — валидный бандл: 291 запись,
`deps.json` 201/201; Debug-сборка 0 ошибок / 0 предупреждений, тесты 361/361. Запуск exe не
выполнялся (ограничение сессии). В README (EN и RU) добавлен раздел «Publish to GitHub / Выкладка на GitHub»: `git remote add origin ...`, `git push -u origin main`, `git tag v0.1.0`, `git push origin v0.1.0` (тег запускает `release.yml`) и подсказка про `403` → *Settings → Actions → General → Workflow permissions → Read and write*. Коммит `cd1cc70` (13 файлов, +150/−28); следом — коммит с разделом GitHub в README; рабочее дерево чистое, remote не задан. Чтобы обычная сборка Release больше не выглядела как релиз, в csproj добавлен target `_StickForgeReleaseBuildHint` (`AfterTargets="Build"`): он выводит одну строку — файлы в `bin\x64\Release\...\win-x64` — промежуточный вывод, релиз — `publish.cmd`. Условие `'$(Configuration)' != 'Debug' and '$(_IsPublishing)' != 'true'` (первая версия с `PublishSingleFile` молчала: в Release это свойство всегда `true`). Проверено: `dotnet build src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64` → 0 ошибок / 0 предупреждений, 300 файлов в `bin\x64\Release\...\win-x64`, напоминание выведено; после `scripts\publish-release.ps1` — напоминания нет, `Files: 1, total 84,6 MB`, `Removed intermediate build output (300 files)`, бандл 291 запись, deps.json 201/201 (0 отсутствующих). Изменения — отдельный коммит. Далее (тот же день): версии NuGet-пакетов приложения закреплены вместо `Version="*"`: `Microsoft.WindowsAppSDK.WinUI` 2.7.2, `Microsoft.Windows.SDK.BuildTools` 10.0.28000.3231 — это те же версии, что разрешались и раньше (`project.assets.json`: BuildTools 10.0.28000.3231, BuildTools.MSIX 1.7.251221100, WindowsAppSDK.Base/Foundation/InteractiveExperiences/WinUI 2.7.2, WebView2 1.0.3719.77). Заодно исправлена устаревшая ссылка на `bin\Release\...\publish\StickForge.App.exe` в `docs\screenshots\README.md` (теперь `dist\StickForge.App.exe`). Проверено: `dotnet restore` → те же четыре пакета; `scripts\publish-release.ps1` → `Files: 1, total 84,6 MB`, `Removed intermediate build output (300 files)`, бандл 291 запись (230 066 694 байт без сжатия), `deps.json` 201/201, exe 88 723 939 байт.

Сборка Release теперь сама даёт один exe (29.12.2026, 13:45): пользователь потребовал, чтобы
сама сборка Release (`dotnet build` / *Build Solution* в Visual Studio, Release|x64) давала один
исполняемый файл и не оставляла ~300 файлов в `bin\x64\Release\...\win-x64` — напоминания
`_StickForgeReleaseBuildHint` ему не хватило. В конец `StickForge.App.csproj` добавлены два target'а:
`_StickForgeBundleOnReleaseBuild` (`AfterTargets="Build"`, условие `'$(Configuration)' != 'Debug' and
'$(_IsPublishing)' != 'true' and '$(StickForgeBundleOnBuild)' != 'false'`) вызывает `MSBuild` task на
тот же проект с `Targets="Publish"`,
`Properties="Configuration=...;Platform=...;RuntimeIdentifier=...;NoBuild=true;_IsPublishing=true"`,
и `_StickForgeRemoveLooseReleaseOutput` (`AfterTargets="_StickForgeBundleOnReleaseBuild"`) удаляет
`$(OutDir)**\*` и сам `$(OutDir)` (если существует и `GetFullPath(OutDir) != GetFullPath(PublishDir)`),
печатая число удаляемых файлов (счётчик — в свойстве `_StickForgeLooseOutputCount`: item-функция
`Count()` внутри составного текста `Message` давала MSB4184). Прежний target
`_StickForgeReleaseBuildHint` оставлен только для `-p:StickForgeBundleOnBuild=false`; `-p:StickForgeKeepLooseOutput=true`
собирает бандл и оставляет loose-файлы. Проверено прогонами:
(1) `dotnet build src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64` → 0 ошибок / 0
предупреждений, выведено «removed the intermediate build output (300 files …)», папка
`bin\x64\Release\...\win-x64` отсутствует, в `dist\` 1 файл `StickForge.App.exe` (88 723 950 байт);
(2) `dotnet build StickForge.slnx -c Release -p:Platform=x64` → 0/0, то же самое (88 723 951 байт, ~1:29);
(3) `-p:StickForgeKeepLooseOutput=true` → бандл собран, loose остались (279 файлов в корне);
(4) `-p:StickForgeBundleOnBuild=false` → упаковки нет, напечатано напоминание;
(5) `dotnet publish ... -c Release` → target'ы пропущены (`_IsPublishing=true`), loose остаются;
(6) `scripts\publish-release.ps1` → `Files: 1, total 84,6 MB`, `Removed intermediate build output (300 files)`,
бандл 291 запись / 230 066 694 байт, `deps.json` 201/201, 0 отсутствующих;
(7) `dotnet build StickForge.slnx -c Debug -p:Platform=x64` → 0/0, упаковки нет (Debug остаётся loose),
тесты 361/361. Побочный эффект: после Release-сборки `bin\...\win-x64` удалён, поэтому F5 /
`dotnet run -c Release` могут не найти exe (Debug не затронут). Документация обновлена: README (EN/RU),
`docs\ARCHITECTURE.md`, `docs\TEST_PLAN.md`. Удаление loose-вывода в `scripts\publish-release.ps1` оставлено —
для `dotnet publish` оно по-прежнему нужно.
Коммит `b641497` (код + README/документация), следом — коммит `6c4d929` (только
комментарии в csproj / `publish.cmd` / `scripts\publish-release.ps1` под новую механику). После них
повторно прогнаны: `scripts\publish-release.ps1` → `Files: 1, total 84,6 MB`, `Removed intermediate build output (300 files)`,
`dotnet build src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64` → 0/0, 1:52, «removed … (300 files …)»,
`dist\StickForge.App.exe` 88 723 979 байт, бандл 291 запись / 230 066 694 байт, `deps.json` 201/201, 0 отсутствующих.

Исследование «StickForge на Meta Quest 3 standalone» (29.12.2026, 16:55): новых требований к коду нет,
только вопрос — можно ли сделать то же самое как APK на самом шлеме. Добавлен документ
`docs\QUEST_STANDALONE.md` (исследование + план прототипа OpenXR API layer), ссылка на него — в обоих
списках документации `README.md`. Выводы: обычный APK глобально перехватывать стики не может (VR-ввод
получает только активное VR-приложение в своём процессе, фоновых VR-приложений нет, accessibility и
`adb shell input` стиков не видят); рабочие пути — OpenXR API layer в `assets` пересобранного APK
(по спецификации Khronos loader §4.2.2, по-игрово, без root), системный слой в `/product/etc/openxr/...`
(только с root; загружает ли квестовый загрузчик Meta сторонние системные слои — не проверено),
root-хук (эксплойты 2026 года, привязка к прошивке), штатная калибровка мёртвой зоны Meta и PCVR через
ALVR/VD/Link (StickForge на ПК уже работает). В документе — таблица перехватываемых функций OpenXR
(`xrCreateInstance`, `xrGetInstanceProcAddr`, `xrCreateAction`, `xrSuggestInteractionProfileBindings`,
`xrSyncActions`, `xrGetActionStateVector2f`, `xrGetActionStateFloat`), манифест слоя, вопросы порта
алгоритма на C++ и конфига в чужом процессе, проверка через `logcat` и дорожная карта этапов 0–4.
Это только исследование и проектный документ: код StickForge не менялся, сборка/тесты не перезапускались,
на устройстве ничего не проверялось.

### StickForge Mobile: прототип данных по ADB (29.12.2026, 19:35)

- Ответ на идею пользователя о втором приложении: StickForge Mobile — это Windows-компаньон
  (ADB есть только на хосте), а не APK на шлеме; код не копируется, а переиспользует
  StickForge.Core. План — docs/QUEST_MOBILE.md.
- StickForge.Core: новый Devices/QuestInspector — чтение шлема по ADB (имя, серийник,
  модель, Android, заряд, свободное место), список VR-приложений
  (com.oculus.intent.category.VR), версия/путь/размер APK, скачивание APK
  (adb exec-out cat) и чтение label/версии/иконки через aapt2. Парсеры чистые,
  протестированы на реальных вырезках с живого Quest 3.
- Иконки: растр PNG/WebP напрямую; adaptive-icon → foreground (максимальная плотность);
  векторные VectorDrawable конвертируются в SVG (группы/transform, fill/stroke,
  градиенты стартовым цветом — ALVR); для вектора с запасным растром предпочитается
  mipmap/ic_launcher (Theater Elsewhere).
- tools/StickForge.Quest: консольный прототип (--serial/--icons/--all/--max-mb).
  Прогон на живом Quest 3 (2G0YC5ZH0104SS): шлем/заряд/место/серийник, 194 пакета,
  22 сторонних, 17 VR; у всех 5 пользовательских VR-приложений извлечены название,
  версия и иконка (4 растра + ALVR SVG). versionName «2.0.143 : vr_only» у Theater
  Elsewhere — реальное значение из APK, не баг парсинга.
- Тесты: 24 новых (QuestInspectorTests), всего 385/385 зелёные. Код: коммит 0706f65.
- Не проверялось: установка OpenXR-слоя в чужой APK и его работа на устройстве —
  только план (docs/QUEST_MOBILE.md, этапы 2–4).

### StickForge.App.Mobile: каркас WinUI-компаньона (29.12.2026, 21:20)

- Новый проект src/StickForge.App.Mobile (WinUI 3, unpackaged, net10.0-windows):
  страница «Шлем» (имя, серийник, модель, Android, заряд, свободное место — через
  QuestInspector) и страница «Приложения» (список VR-приложений: иконка, название,
  версия, размер APK; сторонние сначала, системные по переключателю).
- Services/QuestService: FirstSerial/ReadStatus/LoadApps + кэш APK и иконок в
  %LOCALAPPDATA%\StickForge\Mobile (растровые иконки через BitmapImage, SVG — через
  SvgImageSource); label запоминается в meta.txt рядом с кэшированным APK.
- Release публикуется одним файлом в dist-mobile\StickForge.Mobile.exe (те же проверенные
  пины Windows App SDK, что и у StickForge.App; dist\ десктопа не затрагивается).
- Проверено: сборка решения 0/0, тесты 385/385, приложение запускается и живёт
  (смоук-тест 12+ с подключённым Quest 3), затем закрыто. Иконки/список в UI на
  устройстве до конца не прогонялись визуально — проверка за пользователем.
- Коммит 923ce69; slnx обновлён (Mobile добавлен после Quest).

### Mobile UI по обратной связи + ядро ApkPatcher (29.12.2026, 22:30)

- По итогам первого живого теста StickForge.Mobile: добавлена иконка приложения (exe +
  заголовок окна), на странице «Шлем» — векторная картинка подключённого шлема (тема/акцент),
  иконки приложений загружаются автоматически при открытии страницы; неудачная иконка
  показывается белым «?» на сером квадрате, загрузка остальных продолжается.
- Зафиксирован принцип продукта в docs/QUEST_MOBILE.md: поведение настраивается ТОЛЬКО
  через приложение на ПК; шлем после установки слоя просто хранит поведение стика.
- Этап 2 (ядро): ApkPatcher в Core — BuildLayerManifest + PatchApk (вставка
  assets/openxr/1/api_layers/implicit.d/StickForgeLayer.json и lib/arm64-v8a/libstickforge_layer.so
  в копию APK без перекодирования существующих записей; .so несжатый, выровненный на 4096
  байт через extra field локального заголовка) + SignApk (apksigner). Проверено на реальном
  APK ALVR: aapt2 читает пропатченный файл, записи на месте, смещение данных .so кратно 4096.
- Баг, найденный тестами: срез byte[] по Range (rec[4..]) компилируется в КОПИЮ, поэтому
  поля заголовков центрального каталога молча не записывались — заменено на rec.AsSpan(off).
- Тесты: 6 новых ApkPatcherTests, всего 391/391 зелёные. Коммит 09de226.
- Не проверялось: реальная установка пропатченного APK на шлем (нужен настоящий
  libstickforge_layer.so из C++/NDK и ключ подписи) — следующий шаг этапа 2.

### Mobile: порт настроек и мониторинга, кнопка «Установить» (29.12.2026, 23:59)

- По обратной связи: иконка приложения откачена (exe и заголовок окна без иконки).
- «Настройки»: настоящий порт настроек коррекции — те же профили
  ControllerProfile/StickTuning из %LOCALAPPDATA%\StickForge\profiles (общие с десктопным
  StickForge через AppDataStore): выбор профиля, левый/правый стик, ползунки (мёртвая зона,
  сглаживание, шум, компенсация дрифта, чувствительность, кривая отклика, радиус сброса
  удержания) и переключатели (адаптивный центр, «мёртвая зона 2.0»).
- «Мониторинг»: опрос слоя в запущенной игре через adb forward tcp:39533; Core-класс
  LayerTelemetryClient переиспользует бинарные кадры SFQ1/SFR1 из PROTOCOL.md; без запущенной
  игры честно пишет «слой не отвечает». Опрос запускается/останавливается кнопкой.
- «Приложения»: на каждом приложении кнопка «Установить» — кэш APK → PatchApk (манифест +
  libstickforge_layer.so) → подпись локальным keystore (генерируется keytool'ом автоматически)
  → adb install -r (ЗАМЕНА на месте, без удаления пакета — как просил пользователь). Если
  библиотека слоя не положена в %LOCALAPPDATA%\StickForge\Mobile\layer\, кнопка честно
  сообщает об этом; при отказе Android из-за смены подписи выводится объяснение (adb install -r
  сохраняет данные только при совпадении подписи).
- Core: LayerTelemetry.cs (LayerTelemetryClient, порт 39533), ApkPatcher.FindApksigner().
- adb install в автоматике НИКОГДА не запускается — только по нажатию кнопки пользователем.
- Проверено: сборка решения 0/0, тесты 391/391, смоук-тест приложения (запуск + 9 с работы).
  Реальная установка на шлем не выполнялась (нет нативного слоя) — следующий шаг.
- Коммит 080a9be.
