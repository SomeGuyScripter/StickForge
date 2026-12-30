# План и статус проверки StickForge

Обозначения: **Проверено** — реально выполнено на этой машине; **Только тесты** — подтверждено
автотестами с синтетическими данными; **Не проверено** — нет возможности проверить здесь.

## 1. Что реально выполнено

| Проверка | Результат |
|---|---|
| Сборка `src\StickForge.App` (WinUI 3, x64, Debug) | Успешно, 0 ошибок / 0 предупреждений. |
| Сборка решения `StickForge.slnx` (Core + App + Tests + Probe, Debug|x64) | Успешно, 0 ошибок / 0 предупреждений. |
| `dotnet test tests\StickForge.Core.Tests` | 361 из 361 пройдено (xUnit). |
| Сборка решения в конфигурации Release (x64) | 0 ошибок / 0 предупреждений, тесты в Release: 361/361. Проверено после перевода `StickForge.App` в unpackaged и отключения `PublishTrimmed` (до этого было 6 предупреждений `IL2026` — анализатор тримминга на `JsonSerializer` в `StickForge.Core\Storage\AppDataStore.cs`). Попутно исправлено отображение платформы в `StickForge.slnx`: `Release|x64` собирал `StickForge.App` как **x86** — теперь x64 (`bin\x64\Release\...\win-x64`). |
| Сборка/публикация Release в один файл (`dotnet build src\StickForge.App\StickForge.App.csproj -c Release -p:Platform=x64`, `dotnet build StickForge.slnx -c Release -p:Platform=x64`, `dotnet publish ...`, `scripts\publish-release.ps1`, `publish.cmd`) | 0 ошибок / 0 предупреждений; в `dist\` в корне репозитория ровно **1 файл** — `StickForge.App.exe` (88,7 МБ). Сборка Release сама упаковывает приложение (`_StickForgeBundleOnReleaseBuild`) и удаляет промежуточный вывод (`_StickForgeRemoveLooseReleaseOutput`): `bin\x64\Release\...\win-x64` (300 файлов) после сборки отсутствует; `scripts\publish-release.ps1` делает то же через `dotnet publish`, для двойного клика есть `publish.cmd`; отключение — `-p:StickForgeBundleOnBuild=false`, сохранение loose — `-p:StickForgeKeepLooseOutput=true`. Loose-сборка Release (`bin\x64\Release\...\win-x64`) — 300 файлов / 170,3 МБ (было 362 файла / 233,9 МБ): ушли Widgets/AI/ML/Search из метапакета Windows App SDK (`onnxruntime.dll`, `DirectML.dll`, `Microsoft.Windows.Search.dll`, …) и 168 `.mui` 84 языков (остались только `en-us` и `ru-RU`). Запуск опубликованного exe в этой сессии не выполнялся. Комплектность бандла проверена статически: встроенный `StickForge.App.deps.json` (таргет `.NETCoreApp,Version=v10.0/win-x64`, 9 библиотек) ссылается на 201 runtime-ассет — все 201 найдены среди 291 записи бандла (сравнение по имени файла, 0 отсутствующих); остальные 90 записей — payload Windows App SDK, файлы приложения, `.xaml`, `.pri`, `.mui` (en-us, ru-RU), `deps.json`/`runtimeconfig.json` и `StickForge.App.r2r.dll`. |
| GitHub Actions (`.github/workflows/ci.yml`, `release.yml`) | На GitHub ещё не запускались — репозиторий не залит. Локально проверено: YAML обоих файлов парсится PyYAML, многострочные `run:`-блоки проходят разбор парсером PowerShell, команды шагов (`dotnet build StickForge.slnx -c Debug -p:Platform=x64`, `dotnet test … --no-build`, `scripts\publish-release.ps1`) прогнаны локально: 0 ошибок / 0 предупреждений, 361/361, выход публикации — 1 файл. `ci.yml`: сборка + тесты + публикация + артефакт `StickForge-win-x64` (`actions/upload-artifact@v4`). `release.yml`: на push тега `v*` — сборка, тесты, публикация, SHA-256 и GitHub Release с `StickForge.App.exe` + `StickForge.App.exe.sha256` (`gh release create/upload`, `permissions: contents: write`). |
| Локализация RU/EN (`AppSettings.Language`, `Services/L10n.cs`, `Services/L10nStrings.cs`) | Словарь `En` (600 записей) и правила `Composite` (434 регулярных и фразовых); тест `AppSettings_Language_DefaultsRu_CloneNormalizeAndRoundTrip`; сборка 0 ошибок / 0 предупреждений. Переключение языка в живом UI («Русский» / «English», `LanguageCombo`) не проверялось вживую — только сборка и симуляция перевода строк Core. |
| Запуск приложения (unpackaged: `StickForge.App.exe` напрямую, без Visual Studio и без регистрации пакета) | В этой сессии запуск не выполнялся (ограничение: не запускать приложение). Проверено по сборке: `StickForge.App.csproj` — `WindowsPackageType=None`, `WindowsAppSDKSelfContained=true`; в `bin\x64\{Debug,Release}\net10.0-windows10.0.26100.0\win-x64` рядом с `StickForge.App.exe` лежат `Microsoft.WindowsAppRuntime.dll`, `Microsoft.ui.xaml.dll`, `CoreMessagingXP.dll`, `Microsoft.WindowsAppRuntime.pri`; `AppxManifest.xml` и папки `AppX` больше нет; встроенный в exe манифест (извлечён `mt.exe`, ~140 КБ) содержит 2062 `activatableClass`, включая `Microsoft.UI.Xaml.dll` и `Microsoft.WindowsAppRuntime.dll`. Прежний packaged-запуск через WinApp CLI работал; до перевода прямой запуск exe падал (`0xe0434352` / `0xc000027b`). В этой сессии `StickForge.App.exe` из `bin\x64\Release\...\win-x64` работал (процесс держал `StickForge.Core.dll` — сборка из-за блокировки падала с MSB3026/MSB3027), т.е. распакованный exe запускается напрямую. |
| Авто-профиль по реальным файлам SteamVR (`vrserver.txt`: `Active HMD set to alvr_server.230YC0XXXX00XX`; `steamvr.vrsettings` `LastKnown`: `Oculus`/`Meta Quest Pro`) | Профиль создан автоматически, назван «Meta Quest Pro», активен; `settings.json.lastAutoDeviceKey = steamvr:alvr_server:230YC0XXXX00XX`; журнал: «Шлем SteamVR: «Meta Quest Pro» · драйвер alvr_server …» |
| Переименование авто-профиля при уточнении имени от SteamVR | Ранее созданный «Meta Quest 3» при следующем запуске переименован в «Meta Quest Pro» (`profiles\*.json`: `name`, `deviceName`), бейдж «шлем» и «активный» сохранены. |
| Страница «Профили» (UI Automation) | Показаны «Meta Quest Pro», «SteamVR: шлем активен», «Драйвер alvr_server · серийный номер 230YC0XXXX00XX · модель Meta Quest Pro», «Источник: SteamVR (активный шлем) · проверено в …»; упоминаний ALVR-клиента нет. |
| Переключатель «Автоматические профили по шлему» (UI Automation) | Выключение → `autoHeadsetProfiles=false`; включение → `true`; журнал пишет оба события. |
| Страница «Диагностика» (UI Automation) | Строка «Шлем (ADB / SteamVR)»: «Meta Quest Pro · драйвер alvr_server · серийный 230YC0XXXX00XX · SteamVR (активный шлем)» (до добавления ADB); после добавления ADB видны строки «Источник ADB» и «Источник SteamVR», а также «Наблюдение OpenVR» и «Контроллеры OpenVR». |
| Детекция шлема по ADB (реальный прогон, `_research\adb_probe` и приложение) | При подключённом по USB Meta Quest 3: `adb devices -l` → `2G0YC5ZH0104SS device product:eureka model:Quest_3 device:eureka`, `getprop` → `Quest 3` / `Oculus` / `eureka`; результат `DisplayName = «Meta Quest 3»`, `Key = adb:2G0YC5ZH0104SS`. |
| Приоритет ADB над SteamVR (реальный прогон) | При одновременно известном SteamVR-шлеме («Meta Quest Pro», `steamvr:alvr_server:230YC0XXXX00XX`) выбран результат ADB: «Meta Quest 3» / `adb:2G0YC5ZH0104SS`. |
| Наблюдение OpenVR на живом SteamVR (приложение) | SteamVR запущен без шлема: `VR_InitInternal(Background)` вернул ошибку 108 (`HmdNotFound`); в «Диагностике» — «Наблюдение OpenVR недоступно: OpenVR не инициализирован (код 108) · openvr_api.dll: …\SteamVR\bin\win64\openvr_api.dll», в журнале — одна запись WRN (без спама), повторные попытки идут. |
| Проба OpenVR на живом SteamVR со шлемом (`_research\openvr_probe`) | `VR_InitInternal(3)` → token=1, err=0; `VR_GetGenericInterface("FnTable:IVRSystem_026")` → указатель; устройства: HMD «Meta Quest Pro» (class 1), «Meta Quest 3 (Left/Right Controller)» (class 2, serial `…_Controller_Left/Right`), `VRControllerState_t` = 64 байта. `GetTrackedDeviceIndexForControllerRole` вернул Invalid (сессия ALVR не активна), `IsTrackedDeviceConnected = False`. |
| Кадры наблюдения OpenVR в конвейере (автотесты) | `ProcessObservedTests` (8 тестов): Active/Preview/Passthrough/Emergency в режиме наблюдения — сырьё не меняется, `CorrectionApplied` не ставится, анализ/запись/адаптация/автокалибровка работают; `Observation` в снимке; приоритет моста (кадр моста → `Observation = false`). |
| Применение/идемпотентность/откат `integration\alvr\apply_patch.ps1` | Проверено на копии `server_core\src` из `_research\ALVR`: патч вставляет вызов и `mod`, повторный запуск ничего не дублирует, откат восстанавливает файлы байт-в-байт. Применён к рабочему клону ALVR v20.14.1 (`_research\ALVR-20.14.1`). |
| Сборка Rust-моста ALVR (`stickforge_bridge.rs`) | `cargo build --release --features gpl` в `alvr\server_openvr` (rustc 1.101.0, FFmpeg n7.1 gpl-shared в `deps\windows\ffmpeg`, libclang из pip) → `EXIT_CODE=0` (≈9,5 мин), `alvr_server_openvr.dll` ~14,9 МБ. Установлен в `%USERPROFILE%\Desktop\ALVRS\bin\win64\driver_alvr_server.dll` (оригинал в `win64_original_20.14.1`). |
| Загрузка пропатченного драйвера SteamVR + сервер ALVR в `vrserver.exe` | `Steam\logs\vrserver.txt` 27.12.2026 14:47:44: «Loaded server driver alvr_server (IServerTrackedDeviceProvider_004) from %USERPROFILE%\Desktop\ALVRS\bin\win64\driver_alvr_server.dll»; у `vrserver.exe` открыты UDP 9943 и TCP 7756. Шлем не подключён — `VR_Init` даёт 108 (`HmdNotFound`), в приложении «Наблюдение OpenVR недоступно: OpenVR не инициализирован (код 108)». |
| Rust-мост ↔ StickForge по IPC (крейт `_research\bridge_probe` с настоящим `stickforge_bridge.rs`) | При запущенном StickForge (Active Correction) `intercept_buttons` возвращает X/Y, полученные от StickForge (не сырые): push `(0.45, 0.30)` → `L.x=+0.0499` (фильтр/адаптация в этом состоянии), `repeat` → `+0.0531`, …; в журнале — «Мост ввода подключился к StickForge» / «Мост ввода отключился от StickForge (ввод идёт напрямую)» (после переименования «Мост ALVR» → «Мост ввода»; рантайм-прогон с этим сообщением — см. ниже). |
| Протокол IPC «как есть» (`_research\ipc_probe.py`) | 32-байтные ответы, magic `SFR1`, `ver=1`, `mode=2` (Active Correction), `status=0x09` (`LeftApplied|CorrectionApplied`), `seq` 1..8, обработка 17–63 мкс. |
| Детектор ALVR-файлов не использует | Тест `AlvrSessionOnly_NoSteamVrData_IsIgnored`: при наличии только `session.json` ALVR шлем не обнаруживается. |
| Размер и позиция окна (Win32 `GetWindowRect`, 1920×1140 рабочая область, DPI 120) | Окно 1600×1050 физ. px (1280×840 DIP), центрировано: (160,45), целиком в рабочей области. При первой активации окна размер/позиция применяются повторно (в конструкторе `GetDpiForWindow` ещё возвращал 96 DPI — окно получалось 1280×840 физ. = 1024×672 DIP). |
| Минимальный размер окна | Попытка `SetWindowPos(1000×600)` → окно осталось 1250×775 (1000×620 DIP); `PreferredMinimumWidth/Height` работает. |
| Все 6 страниц на переполнение/обрезку (UI Automation, размер по умолчанию и минимальный) | `CLIPPED=0` на «Панель управления», «Мониторинг», «Калибровка», «Настройки коррекции», «Профили», «Диагностика» при 1600×1050 и при 1250×775; тулбар помещается (статус виден и обрезается многоточием). |
| Прокрутка длинных страниц | `ScrollPattern` на «Диагностике»: 0 % → 100 %; содержимое ниже сгиба доступно. |
| Страница «Профили» рисует содержимое | Причина прежнего «пустого» экрана: колонка `Auto` в карточке шлема с длинным `TextBlock` с переносом сжимала колонку `*` до 0 px, карточка вырастала до 6345 px и уводила остальное за пределы страницы. Колонка стала фиксированной (320 DIP); UIA: карточка шлема, список (2 профиля), «ДЕЙСТВИЯ» и все кнопки — с конечными координатами; по пикселям содержимое отрисовано. |
| Показ «Мост ввода» только при видимом ALVR или подключённом клиенте IPC | Проверено (до переименования, тексты теперь «Мост ввода»/«МОСТ ВВОДА»): ALVR не запущен — колонка скрыта, в «Диагностике» — «IPC-СЕРВЕР», «0 (мост ввода не подключён)»; запущен `ALVR Dashboard.exe` — статус «Мост ввода: ожидание на 127.0.0.1:39531», колонка «МОСТ ВВОДА (IPC)» и «IPC-СЕРВЕР (МОСТ ВВОДА)»; после закрытия ALVR всё вернулось. Условие показа: `AlvrVisible` (ALVR виден на машине) или `IpcServer.IsClientConnected` (подключён любой мост ввода — драйвер SteamVR или мост ALVR). |
| «Мёртвая зона 2.0» в интерфейсе (UI Automation, «Настройки коррекции») | Есть карточка «ЗОНЫ 1 И 2 — РАДИУСЫ И УДЕРЖАНИЕ ПОЗИЦИИ» сразу под предпросмотром: «Радиус жёлтой зоны — мёртвая зона (зона 1)» (`DeadzoneSlider`, 0..1) и «Радиус отбоя — розовая граница зоны 2» (`HoldSwitch`, `HoldCenterSlider` 0..1, `HoldCenterValue`, `HoldHintText`), строка «Удержание» в превью стика (`PreviewLeftHoldText`/`PreviewRightHoldText`) и в плавающей панели (`PanelHoldSwitch`, `PanelHoldCenterSlider`, `PanelHoldCenterValue`, `PanelHoldText`). Подсказка корректно различает состояния: «неактивно: радиус возврата (0,050) не меньше мёртвой зоны (0,020)…» при дефолтной мёртвой зоне и «активно: выход за мёртвую зону (0,300) фиксирует позицию…» при мёртвой зоне 0.3. |
| Сохранение настроек удержания | Слайдер `HoldCenterSlider` → 0.08: записано в `profiles\d32b4e8c-….json` (`leftTuning.holdCenterRadius = 0.08`, правое — без изменений 0.05). Перезапуск приложения, активация профиля «Meta Quest 3» → UI показывает `0,070` (значение 0.07, выставленное перед перезапуском) и подсказку «…возврат ближе 0,070…»; возвращено на 0.05. Переключатель `PanelHoldSwitch` синхронно меняет `HoldSwitch` и текст подсказки («Удержание выключено…» ↔ «Удержание активно…»). |
| Плавающая панель коррекции (overlay поверх ScrollHost) | Закреплена (`correctionPanelPinned = true`), позиция сохраняется в `settings.json`; при закреплении не прокручивается вместе с содержимым, при откреплении перетаскивается; переключатель `PanelPinToggle` и индикатор меняют текст/иконку. (Ручное перетаскивание мышью проверял пользователь — работает.) |
| Переключение режимов без нового кадра (исправление) | `CorrectionPipeline.SetMode` сразу публикует копию `PipelineSnapshot` с новым `Mode` (раньше снимок ждал нового кадра, и подписи «в игру» не менялись, пока стики в покое); тест `SetMode_PublishesSnapshotMode_WithoutNewFrame`. В UI проверено на «Панели управления», «Мониторинге», «Настройках коррекции»: Preview → «Передано в игру (прогноз)» / «В игру (прогноз)», Active → «Передано в игру» / «В игру», переключение мгновенное. |
| Предпросмотр (Correction Preview) vs активная коррекция | Preview считает всё так же (фильтры, зоны 1/2, удержание) и показывает прогноз, но в игру уходит сырьё; линия «Передано в игру (прогноз)» в Preview — это прогноз, в Active — фактически переданное значение. Проверено в рантайме (3 страницы). |
| Визуализация зон 1 и 2 на графике стика | Весь график строится относительно нейтрали (калиброванного центра): центр графика = нейтраль, векторы — `raw − neutral`, `filtered − neutral` (плюс `corrected`, `applied`/прогноз), поэтому границы зон (полигоны по 96 точкам) всегда по центру и концентричны ободу: зона 1 — `Deadzone` (янтарная заливка + пунктирная граница), зона 2 — `EffectiveHoldCenterRadius` (розовая пунктирная граница); радиус по направлению θ — `R · BoundaryAt(SectorRadii, θ) / Sensitivity`, точки обрезаны по единичному диску; малые зоны не увеличиваются искусственно (`MinZoneExtentPixels = 6 px`, из-за которого зона не росла при `Deadzone < 0.0625`, удалён), подписи радиусов в углу графика; слайдеры «Радиус жёлтой зоны — мёртвая зона (зона 1)» (`DeadzoneSlider`) и «Радиус отбоя — розовая граница зоны 2» (`HoldCenterSlider`) в карточке «Зоны 1 и 2» сразу под предпросмотром, дубли в плавающей панели («Радиус жёлтой зоны (зона 1, мёртвая зона)», «Радиус отбоя (розовая зона 2)»), вторая (розовая пунктирная) вертикаль на графике кривой отклика, пояснение удержания с текущими радиусами. |
| Фоновый режим (системный трей) | `runInTray` (по умолчанию true): закрытие окна (`WM_CLOSE`) сворачивает приложение в трей (процесс жив, окно скрыто), IPC-сервер при скрытом окне отвечает (`_research\ipc_probe.py` — 8 ответов, 32 байта, `mode=2`, `status=0x09`), клик по иконке/пункт «Открыть StickForge» возвращает окно, «Выход» завершает процесс. При `runInTray = false` закрытие окна завершает процесс. Проверено в рантайме. |
| Guard двойной коррекции в мосте ALVR | `integration/alvr/stickforge_bridge.rs`: если в процессе загружен `driver_stickforge.dll` (`GetModuleHandleW`), мост возвращает исходные записи; крейт `_research\bridge_probe` собирается и вызывает реальный мост (EXIT=0); ALVR пересобран с guard'ом (EXIT_CODE=0) и установлен. |
| Драйвер ввода SteamVR `driver_stickforge.dll` | `integration\steamvr\build.ps1` → BUILD OK (249 344 байта), установлен в `%LOCALAPPDATA%\StickForge\steamvr\driver\bin\win64\`, прописан внешним драйвером в `openvrpaths.vrpath` (рядом с ALVR). Сквозная проверка с живым vrserver/игрой не проводилась (см. раздел 5). |
| Переименование «Мост ALVR» → «Мост ввода» | Строки UI и журнала: «Мост ввода подключён · 127.0.0.1:39531», «Мост ввода: ожидание на …», «мост ввода не подключён», «Мост ввода подключился к StickForge», «Мост ввода отключился от StickForge (ввод идёт напрямую)», «МОСТ ВВОДА (IPC)», «IPC-СЕРВЕР (МОСТ ВВОДА)»; тесты обновлены (320/320); в журнале рантайм-прогона — «Мост ввода подключился к StickForge». |

## 2. Сценарии коррекции (автотесты Core, 361 шт.)

| Требование | Тесты | Статус |
|---|---|---|
| Исправный стик проходит без искажений | `PerfectCenteredStick_PassesThroughUnchanged`, `WithoutCalibration_NoCenterCorrectionIsApplied` | Только тесты |
| Постоянное смещение → нейтраль | `ConstantOffset_AtRestBecomesExactNeutral`, `ConstantOffset_FullDeflectionShiftedByOffset_IsRestored` | Только тесты |
| Случайный шум покоя подавляется | `GaussianNoise_IsStronglyAttenuatedAtRest`, `GaussianNoise_MostSamplesInsideDeadzoneBecomeExactZero`, `OneEuroFilter_ReducesJitterAtRest` | Только тесты |
| Выбросы (спайки) отбрасываются | `SingleLargeSpike_IsRejectedByMedianStage`, `MedianBuffer_*` | Только тесты |
| Постепенный дрифт отслеживается | `SlowlyChangingDrift_IsTrackedWhileStickIsReleased`, `ActiveMode_AdaptsCentre_ButPreviewDoesNot` | Только тесты |
| Любые направления и диагонали | `ConstantOffset_DiagonalOffset_AllDirectionsCorrected`, `EightDirections_IncludingDiagonals_PreserveAngleAndMagnitude`, `ThirtySixDirections_KeepAngleAndMonotonicMagnitude` | Только тесты |
| Нелинейный отклик / мёртвая зона / кривая | `ResponseExponent_AppliesNonlinearCurve`, `Deadzone_SoftRadialRescaleAndAnglePreserved`, `Sensitivity_ScalesAndClampsToUnitDisc` | Только тесты |
| Диапазон и разная реакция по направлениям сохраняются | `DirectionalRangeMap_*`, `NormalizeByBoundary_ScalesAlongDirectionOnly`, `BuildSectorRadii_*`, `RangeSweep_FullCircle_BuildsDirectionalMap` | Только тесты |
| Возврат в нейтраль без залипания | `ReleaseToNeutral_ReturnsToZeroWithoutStuckResidual`, `ReleaseToNeutral_DecaysMonotonically` | Только тесты |
| Намеренное движение не обучает адаптацию | `AdaptiveCenter_IntentionalMovement_IsNotLearned`, `AdaptiveCenter_OutsideGate_IsIgnored`, `AdaptiveCenter_IsNotUpdatedWhileStickIsTouched`, `AutoCalibration_DoesNotTriggerWhileUserMovesOrHoldsStickAway` | Только тесты |
| Адаптация ограничена и безопасна | `AdaptiveCenter_NeverMovesFartherThanMaxAdaptiveOffset`, `AdaptiveCenter_IsDisabledWhenAllowAdaptiveIsFalse`, `AdaptiveCenter_IsDisabledWhenTuningOptionIsOff` | Только тесты |
| Два контроллера одновременно | `TwoControllers_AreCorrectedIndependently`, `ActiveMode_CorrectsRightStickAndBothSticksIndependently` | Только тесты |
| Нет ложных перемещений и задержки | `StepResponse_DefaultSmoothing_ReachesNinetyPercentQuickly`, `SmoothingZero_IsPassThroughForFilteredValue`, `Throughput_2000Frames_AreProcessedInOrderWithLowLatency` | Только тесты |
| Режимы Passthrough / Preview / Active / Emergency | `IpcTests` (все режимы через реальный TCP), `PipelineTests` (все режимы), `PreviewMode_ComputesCorrectionButForwardsRaw`, `EmergencyBypass_ReturnsRawImmediately_*` | Только тесты (loopback TCP на реальной машине) |

### 2а. «Мёртвая зона 2.0» — удержание последней позиции за мёртвой зоной

| Требование | Тесты (`StickProcessorTests`, `PipelineTests`) | Статус |
|---|---|---|
| Выход за мёртвую зону фиксирует позицию; дрейф внутрь зоны, но не в центр — удерживается последняя позиция за зоной | `Hold_ExitDeadzoneCommitsPosition_ThenHoldsWhileDriftRemainsInsideButOffCentre`, `Hold_PreservesHeldDirection_AndIgnoresInsideMovement` | Только тесты |
| Дёрганье внутри зоны после отпускания ничего не передаёт (0), новое движение — только после нового выхода | `Hold_JerkingInsideDeadzoneAfterRelease_ProducesNoSignal`, `Hold_DoesNotEngageWhenStickNeverLeftDeadzone` | Только тесты |
| Отбой (0) при возврате в центр или снятии пальца, даже если стик не отцентрирован | `Hold_ReleaseOnFingerLift_EvenWhenNotCentred`, `Hold_ReleaseRadius_ControlsWhenPositionIsDropped`, `Hold_WithSmoothing_ReportsLastOutsidePositionOnAbruptDriftJump`, `Hold_WithMedianFilter_SingleOutlierOutsideDoesNotBreakHold` | Только тесты |
| Отбой срабатывает в том же кадре по сырому отсчёту (не ждёт медианы 5 отсчётов и One Euro): резкое отпускание из максимума в центр зоны 2 даёт 0 с первого же центрированного отсчёта, старая позиция не возвращается через фильтры | `Hold_SnapReleaseToCentre_StopsOutputInTheSameFrame`, `Hold_SpringReleaseThroughRing_StopsOutputAsSoonAsStickEntersZone2`, `Hold_ReleaseDetectedOnRawSample_EvenWhileMedianStillShowsOldPosition` | Только тесты |
| Удержание включается/выключается настройкой, сбрасывается при выключении и при сбросе анализа; при мёртвой зоне меньше радиуса возврата неактивно (поведение как у обычной мягкой зоны) | `Hold_DisabledBehavesLikePlainSoftDeadzone`, `Hold_ClearedWhenHoldIsSwitchedOffInTuning`, `Hold_InactiveOnDefaultDeadzone_BecauseReleaseRadiusEqualsDeadzone`, `Hold_EffectiveRadiusIsCappedByDeadzone_ButStoredValueIsNotClamped`, `Hold_ResetAnalysisClearsLatchedPosition` | Только тесты |
| Настройки удержания (Clone/Normalize), независимость левого/правого стика, передача через конвейер и IPC-ответ | `HoldTuning_CloneAndNormalize_KeepHoldSettings`, `HoldInDeadzone_IsIndependentPerStick_AndForwardedThroughPipeline` | Только тесты |

## 3. Калибровка

| Требование | Тесты | Статус |
|---|---|---|
| Автоматическая калибровка центра | `AutoCalibration_*`, `ActiveMode_AutoCalibratesRestingStick_WhenNoCentreIsKnown` | Только тесты |
| Ручная калибровка: центр + обводка 360° | `CalibrationSessionTests` (17 тестов: покой, ошибки, покрытие, радиус, отмена, авто-завершение, снапшоты) | Только тесты |
| Отдельно левый/правый | `PipelineTests` (`SetTuning_UpdatesOnlyRequestedSide`, `ResetCalibration_RaisesEventAndClearsData`, `ResetAllCalibrations_ResetsBothSides`) | Только тесты |
| Сохранение/сброс/импорт | `StorageTests` (`Profile_RoundTrip_PreservesCalibrationAndTuning`, `ExportImport_AssignsFreshId_AndPreservesData`, …) | Только тесты |
| Авто-применение профиля | `PipelineTests.ApplyProfile_*`, UI-проверка авто-профиля шлема | Только тесты / UI |

## 4. Надёжность и производительность

| Требование | Тесты | Статус |
|---|---|---|
| Переподключение и обрывы IPC | `Reconnect_AfterClientClose_IsAcceptedAndServesRequests`, `MalformedFrame_*`, `PartialFrame_FollowedByEof_IsCountedAsMalformed`, `FrameSplitAcrossTwoWrites_IsReassembledByServer` | Только тесты |
| Потокобезопасность | `ConcurrentProcessing_IsThreadSafe`, `TwoClients_AreServedConcurrently`, `History_RingBufferKeepsNewestSamplesInOrder` | Только тесты |
| Настройки переживают перезапуск/повреждение | `StorageTests` (битый JSON, комментарии, trailing commas, атомарная запись без временных файлов) | Только тесты |
| Emergency Bypass не сохраняется как стартовый режим | `SaveSettings_NeverPersistsEmergencyBypassAsStartupMode`, `LoadSettings_WithEmergencyInFile_NormalizesToPreviousMode` | Только тесты |
| Отсутствие фиктивных данных при неподключённом мосте | Проверено в UI: «мост ввода не подключён», «Источник ввода: нет данных», значения «—», 0 кадров | Проверено |
| Определение шлема: ADB + SteamVR, приоритет ADB | `AdbHeadsetDetectorTests`, `HeadsetDetectorTests` (оба источника → ADB; только SteamVR; только ADB; ничего), `HeadsetProfilesTests` | ADB — проверено на реальном шлеме; SteamVR и приоритет — реальный прогон + тесты |
| Один шлем — один авто-профиль (алиасы ключей) | `HeadsetDetectorTests`: `ApplyDevice_AdbAndStreamingSteamVr_RemembersSteamVrKeyAsAlias`, `ApplyDevice_DirectPcSteamVrHeadset_IsNotAliasedToAdbProfile`, `FindForDevice_SteamVrOnlyDetection_FindsAdbProfileThroughAlias`, `FindAllForDevice_LegacyDuplicates_ReturnsAdbProfileFirstThenSteamVrProfile`, `FindAllForDevice_AlreadyUnified_ReturnsSingleProfile`, `FindAllForDevice_DifferentAdbHeadset_IsNotPulledInBySharedStreamingKey`, `AbsorbIdentity_SteamVrDuplicate_BecomesAliasOfAdbProfile`, `AbsorbIdentity_AdbDuplicate_RebindsSteamVrProfileAndThenRefreshRenamesIt`, `AbsorbIdentity_AdbDuplicate_RebindKeepsUserRenamedProfileName`, `RefreshDevice_SteamVrOnlyDetection_DoesNotOverwriteAdbIdentity`, `RefreshDevice_SteamVrOnlyDetection_AddsMissingSteamVrAlias`, `RefreshDevice_AdbDetection_RebindsSteamVrProfileToAdbIdentity`, `RefreshDevice_AdbNameCollision_AppendsSuffixOnRebind`, `NeedsAdbRebind_OnlyWhenDetectionHasAdbIdentityAndProfileIsSteamVrKeyed`, `SteamSessionPart_ReturnsSteamVrPartOrMarkerItself`, `SameSessionMarker_ComparesSteamVrSessionAcrossSourceFlapping`, `ShouldAutoApply_SourceFlappingBetweenAdbAndSteamVr_IsNotANewSession`, `ControllerProfile_DeviceAliases_AreClonedNormalizedAndPersisted`, `HasDeviceAlias_And_AddAlias_RespectPrimaryAndCap`, `HasCustomTuning_FalseForFactoryProfile_TrueAfterUserTuning`, `PickMergeSurvivor_PrefersTunedProfileOverUntunedActive`, `PickMergeSurvivor_BothUntuned_KeepsActiveProfileOrFirst`, `PickMergeSurvivor_BothTuned_KeepsActiveProfile`, `PickMergeSurvivor_EmptyReturnsNull_SingleReturnsThatProfile`, `LegacyDuplicateMerge_KeepsUserTuning_AndLeavesOneProfileFindableFromBothSources`; `AdbHeadsetDetectorTests`: `Combine_RecordsSteamVrKey_AndSameStateComparesIt`, `Combine_AdbAndStreamingSteamVr_SteamVrKeyBecomesAliasOfAdbProfile` | Только тесты + dry-run на копии реальных профилей (слияние легаси-дублей на диске выполнится при первом применении профиля новым кодом; выживает профиль с пользовательским тюнингом — `PickMergeSurvivor`) |
| Наблюдение OpenVR: трекер, статус, наблюдатель, поиск DLL | `OpenVrObserverTests` (32 теста: размер структур, роль → fallback по serial, кадры/оси/биты/NaN, статусы, поток наблюдателя с подменённым источником, переподключение, остановка SteamVR, исключение в обработчике, поиск `openvr_api.dll`) | Только тесты + проба на живом SteamVR |
| `ProcessObserved` (кадры наблюдения) | `ProcessObservedTests` (8 тестов) | Только тесты |
| Fail-open моста ALVR | Настоящий `stickforge_bridge.rs` в крейте `_research\bridge_probe`: при выключенном StickForge (`STICKFORGE_DISABLE`/недоступный порт) `intercept_buttons` возвращает исходные `entries` без задержки; при работающем — подставляет X/Y из ответа. На C# — `tools/StickForge.Probe`, `IpcTests` | Проверено (Rust-мост, без шлема) |

## 5. Что НЕ проверено (честно)

1. **Реальные пакеты `Buttons` от ALVR-клиента (живой шлем)**: Quest 3 → ALVR (пропатченный) →
   StickForge → SteamVR → игра не запускался — на момент проверки шлем не был подключён
   (`adb devices` пуст). Собраны и проверены по отдельности: Rust-мост (`_research\bridge_probe`,
   настоящий `stickforge_bridge.rs` + `intercept_buttons`), IPC-протокол (`_research\ipc_probe.py`),
   загрузка пропатченного драйвера SteamVR и работа сервера ALVR в `vrserver.exe`. Компиляция
   `stickforge_bridge.rs` в составе `alvr_server_openvr` 20.14.1 — **проверена** (EXIT_CODE=0).
   Перехват без ALVR реализован драйвером ввода SteamVR (`integration/steamvr`): собрана DLL, проверена загрузка и guard двойной коррекции в мосте ALVR; сквозной поток с живым `vrserver` и игрой не проверялся (см. п. 7).
2. **Живой дрифт физического стика** — не наблюдался; алгоритм проверен на синтетических данных.
3. **Другие шлемы** (HTC VIVE Pro, Valve Index, Virtual Desktop и т.п.) — только модульные тесты
   с синтетическими файлами SteamVR.
4. **Сценарий «SteamVR не запущен» на реальной машине** — проверен (диагностика показывает
   «SteamVR: последний известный (SteamVR не запущен)»).
5. **Визуальный вид интерфейса** — проверялся через UI Automation (дерево элементов и тексты);
   скриншоты не просматривались.
6. **Наблюдение OpenVR с реально подключёнными контроллерами** — поток `GetControllerState` в
   приложении с живыми контроллерами ещё не работает: в живой сессии SteamVR (шлем ALVR
   `alvr_server`) контроллеры находятся по serial (`…_Controller_Left/Right`, `connected = True`),
   но `GetControllerState` возвращает `False` (SteamVR считает приложение legacy и ждёт ввода через
   `IVRInput`, а `IVRInput` в пробе `_research/openvr_probe` даёт `bActive = False`: default-биндинги
   манифеста не применились). Причина не найдена; требуется доработка (IVRInput или иной источник).
   Без подключённого шлема наблюдение вообще не инициализируется: `VR_Init` возвращает 108
   (`HmdNotFound`), т.к. ALVR активирует HMD только после подключения клиента (проверено
   27.12.2026 на SteamVR с пропатченным драйвером).
7. **Применение коррекции без ALVR (драйвер ввода SteamVR)** — реализовано в `integration/steamvr`
   (`driver_stickforge.dll`: MinHook-хуки на `IVRDriverInput_001..005` в `vrserver`, подмена X/Y в
   `UpdateScalarComponent`). Проверены только сборка (`build.ps1` → BUILD OK), установка и guard
   двойной коррекции в мосте ALVR; сквозной поток «живой vrserver с драйвером → скорректированный
   стик в игре» не проверялся. Когда не подключён ни один мост ввода, StickForge работает в режиме
   наблюдения OpenVR (только чтение), честно показывает «только чтение» и предупреждает, что Active
   Correction в SteamVR не передаётся.
8. **Изменение мёртвой зоны в самом шлеме / установка на шлем (APK, системный патч)** — не
   реализовано и не планируется в текущей архитектуре: StickForge — Windows-приложение,
   перехватывающее ввод на ПК (драйвер ввода SteamVR или мост ALVR / IPC 127.0.0.1:39531). Штатная мёртвая зона шлема и
   ALVR не изменяется; виртуальная мёртвая зона и удержание позиции задаются в StickForge.
9. **Удержание позиции на живом дрифте физического стика** — проверено автоматами на синтетике и
   через живой IPC-сервер приложения (`_research\ipc_probe.py`); живой дрифт физического стика
   требует подключённого шлема.

## 6. Как провести реальный end-to-end тест (с живым шлемом Quest 3)

Уже сделано (27.12.2026):

1. Rust установлен (rustup stable 1.101.0 в `%USERPROFILE%\.cargo\bin`; в `PATH` не прописан).
2. Патч применён к клону ALVR v20.14.1: `powershell -NoProfile -ExecutionPolicy Bypass -File integration\alvr\apply_patch.ps1 -AlvrPath _research\ALVR-20.14.1\alvr`.
3. Драйвер собран: `cargo build --release --features gpl` в `_research\ALVR-20.14.1\alvr\server_openvr`
   (FFmpeg n7.1 gpl-shared — в `deps\windows\ffmpeg`, libclang — `pip install --user libclang`,
   `LIBCLANG_PATH`; скрипт `_research\build_alvr_server_openvr.ps1`, лог `_research\alvr_build.log`),
   установлен в `%USERPROFILE%\Desktop\ALVRS\bin\win64\driver_alvr_server.dll` (+ `.pdb`);
   оригиналы — в `%USERPROFILE%\Desktop\ALVRS\bin\win64_original_20.14.1\`.

Осталось (нужен шлем):

4. Запустить StickForge (профиль «Meta Quest 3», режим Active Correction), затем `ALVR Dashboard.exe`
   и SteamVR. Убедиться в `Steam\logs\vrserver.txt`: «Loaded server driver alvr_server … from
   …\ALVRS\bin\win64\driver_alvr_server.dll».
5. Подключить шлем по USB (ADB) или по Wi-Fi и запустить трансляцию ALVR. В приложении должно
   появиться «Мост ввода подключён · 127.0.0.1:39531», а счётчики кадров — расти при движении
   стиками; в журнале — «Мост ввода подключился к StickForge».
6. Проверить в игре:
   * стик в покое — нет дрифта; полный наклон достигает края;
   * кнопки, триггеры, хват, touch, вибрация работают;
   * переключение режимов на лету (Preview → Active → Emergency Bypass) сразу меняет поведение;
   * закрыть StickForge при активной коррекции — ввод продолжает работать (fail-open), в
     заголовке ALVR нет ошибок.
   * «мёртвая зона 2.0»: в «Настройках коррекции» включить «Удерживать последнюю позицию за
     мёртвой зоной», поставить мягкую мёртвую зону 0.15–0.30 и радиус возврата 0.05; наклонить
     стик вперёд (персонаж идёт), ослабить нажатие, чтобы стик дрейфовал внутрь зоны, но не
     встал в центр — персонаж должен продолжать идти в ту же сторону; вернуть стик в центр или
     снять палец — персонаж останавливается (отбой); дёргать стик внутри зоны — движения нет.
7. Зафиксировать результаты в этом файле (заменить «Не проверено» на фактические данные).
