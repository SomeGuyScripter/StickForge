# Определение шлема: ADB и SteamVR

StickForge определяет шлем по двум независимым источникам и сам выбирает, какому из них верить:

| Источник | Что это | Ключ устройства |
|---|---|---|
| **ADB** (`AdbHeadsetDetector`) | шлем, подключённый по USB и видимый `adb` (Android Debug Bridge) | `adb:<серийный номер>` |
| **SteamVR** (`SteamVrHeadsetDetector`) | то, что SteamVR сам пишет на диск, и запущенные процессы SteamVR | `steamvr:<драйвер>:<серийный>` и т.п. |

**Правило приоритета** (`HeadsetDetector.Combine`):

1. Задетектированы **оба** источника → используется результат **ADB** (это физическое устройство,
   которое прямо сейчас подключено по USB; имя — «Meta Quest 3», ключ — `adb:2G0YC5ZH0104SS`).
   Драйвер SteamVR (например `alvr_server`) при этом сохраняется в описании шлема, а ключ
   SteamVR — в `HeadsetInfo.SteamVrKey` (он становится псевдонимом ADB-профиля, см.
   «Автоматические профили»).
2. Задетектирован **только SteamVR** → используется результат SteamVR (как раньше).
3. Задетектирован **только ADB** → используется результат ADB.
4. Ничего не найдено → `Found = false`, но в `HeadsetInfo` остаются **оба** сырых результата
   (`SteamVr*` и `Adb*` поля), поэтому интерфейс честно показывает, что увидел каждый источник.

Привязки к ALVR нет: `alvr_server` — такой же драйвер SteamVR, как `index`, `htc`, `oculus`,
`virtualdesktop` и любой другой. Файл `session.json` ALVR и процессы ALVR для определения шлема
**не используются**.

Код: `src/StickForge.Core/Devices/HeadsetDetector.cs`, `AdbHeadsetDetector.cs`,
`SteamVrHeadsetDetector.cs`, `HeadsetInfo.cs`, `HeadsetProfiles.cs`.

## Источник ADB

### Как ищется `adb.exe`

`AdbHeadsetDetector.FindAdbExecutable`, по порядку:

1. Переменная окружения `STICKFORGE_ADB` (если `off`/`none`/`disabled`/`0` — ADB-детекция
   полностью выключается, а явный путь всё ещё уважается).
2. Явный путь, переданный конструктору (используется тестами и диагностикой).
3. Каталоги из `PATH`.
4. Каталоги из `openvrpaths.vrpath` (`external_drivers` и `runtime`, включая `bin\win64`), а также
   каталог процесса `ALVR Dashboard` (рядом с ним ALVR держит `platform-tools\adb.exe`).
5. `%LOCALAPPDATA%\Android\Sdk\platform-tools` и `%LOCALAPPDATA%\Android\Sdk`.

Если `adb.exe` не найден — это не ошибка: детекция просто сообщает «adb.exe не найден» и работает
только SteamVR-источник.

### Что выполняется

| Команда | Таймаут | Зачем |
|---|---|---|
| `adb devices -l` | 2000 мс | Список устройств; берутся только строки в состоянии `device` (остальные — «подтвердите отладку по USB»). |
| `adb -s <serial> shell getprop` | 2000 мс | `ro.product.model`, `ro.product.manufacturer`, `ro.product.brand`, `ro.product.device`, `ro.serialno` и др. |

* `adb` запускается без окна консоли; любой сбой/таймаут превращается в текст ошибки, исключений
  наружу нет.
* Результат кешируется на `MinIntervalMs` (1,5 с), вывод `getprop` — на 60 с на серийный номер,
  чтобы периодическая детекция не запускала `adb` каждый тик.
* При сбое `adb devices` (таймаут/ошибка) действует пауза 5 с, чтобы не дёргать adb постоянно;
  последний результат при этом остаётся доступным.
* Устройства, не похожие на VR-шлем (телефоны и т.п.), отбрасываются по списку ключевых слов
  (`quest`, `oculus`, `meta`, `pico`, `vive`, `htc`, `valve`, `index`, `focus`, `yvr`, `varjo`,
  `eureka`, `hollywood`, `seacliff`, `panther`, `monterey`, …), проверяемому по
  производителю/бренду/модели/кодовому имени.

### Имя и ключ

* `ComposeAdbName(manufacturer, model, codename, brand)`:
  * `Oculus` + `Quest 3` (brand `oculus`) → **«Meta Quest 3»** (вендор Meta/Oculus → префикс «Meta»);
  * если модель не сообщается — известные кодовые имена: `eureka` → «Meta Quest 3»,
    `panther` → «Meta Quest 3S», `hollywood` → «Meta Quest 2», `seacliff` → «Meta Quest Pro»,
    `monterey` → «Meta Quest»;
  * иначе — `«<производитель> <модель>»` без дублирования производителя.
* `Key = "adb:" + серийный номер` (серийный номер из `adb devices`), например
  `adb:2G0YC5ZH0104SS`.
* При активном steamVR-сеансе к `SessionMarker` добавляется маркер сессии SteamVR
  (`adb:<serial>|<marker>`), чтобы авто-профиль переприменялся при новой сессии SteamVR.

## Источник SteamVR

| Источник | Что читается | Зачем |
|---|---|---|
| Процесс `vrserver` | `Process.GetProcessesByName("vrserver")` | Признак того, что SteamVR сейчас запущен (live-сессия). |
| `%LOCALAPPDATA%\openvr\openvrpaths.vrpath` | JSON-массивы `config`, `log`, `runtime` | Каталоги, куда SteamVR пишет настройки и журналы (если файла нет — берутся пути по умолчанию от `steamvr.vrsettings`). |
| `<Steam>\logs\vrserver.txt` | Хвост файла (512 КБ): строка `vrserver <ver> startup with PID=<pid>` и последняя строка `] - Active HMD set to <driver>.<serial>` | Какой шлем активен **в текущей сессии** SteamVR. Учитывается только пока `vrserver` запущен. |
| `<Steam>\config\steamvr.vrsettings` | Секция `LastKnown`: `HMDModel`, `HMDManufacturer`, `ActualHMDDriver`, `HMDSerialNumber` | Модель/производитель шлема и последний известный шлем, когда SteamVR не запущен. |

Пути к `config`/`log` берутся из `openvrpaths.vrpath`; если файл отсутствует или каталоги не
существуют — используется `<Steam>\config` и соседний `<Steam>\logs` (из `ProgramFiles(x86)\Steam`).

### Правила сведения данных SteamVR

1. `vrserver` запущен и в его журнале после последней строки `startup with PID=` есть
   `Active HMD set to <driver>.<serial>` → шлем **live** (`Source = "steamvr-live"`, `IsLive = true`).
   - `driver` и `serial` — из этой строки.
   - `model`/`manufacturer` берутся из `LastKnown` (`steamvr.vrsettings`) **только если серийный номер
     совпадает** с активным шлемом (или одна из сторон пуста). Если не совпадает — модель не
     подставляется, чтобы не назвать один шлем именем другого.
   - если `LastKnown` нет — имя строится по драйверу (`FriendlyDriverName`).
   - строки `Active HMD set to null` / `none` означают, что активного шлема нет.
2. `vrserver` запущен, но активный шлем в журнале ещё не появился → `Found = false`
   (`SteamVrRunning = true`).
3. `vrserver` **не** запущен, но в `steamvr.vrsettings` есть `LastKnown` → шлем **последний известный**
   (`Source = "steamvr-lastknown"`, `IsLive = false`): драйвер/серийный/модель/производитель из `LastKnown`.
4. Ничего нет → `Found = false`, `Source = "none"`.

Детектор никогда не бросает исключений: ошибки чтения/доступа просто дают меньше данных.

### Отображаемое имя SteamVR (`DisplayName`)

* `ComposeSteamVrName(manufacturer, model)` — если есть модель: например `Oculus` + `Meta Quest Pro`
  → **«Meta Quest Pro»**; `HTC` + `VIVE Pro` → **«HTC VIVE Pro»** (производитель не дублируется,
  если уже входит в модель).
* иначе — `FriendlyDriverName(driver)`: `alvr` → «ALVR», `htc` → «HTC VIVE», `index` → «Valve Index»,
  `lighthouse` → «SteamVR Lighthouse», `oculus` → «Oculus», `pico` → «Pico»,
  `virtualdesktop` → «Virtual Desktop», иначе — само имя драйвера.

### Ключ устройства SteamVR (`Key`)

| Что известно | Ключ |
|---|---|
| драйвер + серийный номер | `steamvr:<driver>:<serial>` |
| драйвер + производитель + модель | `steamvr:<driver>:<manufacturer>:<model>` |
| только имя | `headset:<displayName>` |

### Идентификатор сессии (`SessionMarker`)

Строка `startup with PID=<pid>` из `vrserver.txt` (сбрасывает состояние активного HMD при новом
запуске `vrserver`). Используется, чтобы отличить новую сессию SteamVR от продолжения текущей:
в новой сессии профиль шлема выбирается автоматически заново.

## Автоматические профили

`src/StickForge.Core/Devices/HeadsetProfiles.cs` + `src/StickForge.App/Services/StickForgeService.cs`:

* Настройка `autoHeadsetProfiles` (по умолчанию `true`) — переключатель «Автоматические профили по
  шлему» на странице «Профили».
* `HeadsetDetector` опрашивается при запуске и далее примерно каждые 2 секунды (в таймере сервиса).
* **Один физический шлем — один авто-профиль.** Один и тот же шлем виден и через ADB
  (`adb:2G0YC5ZH0104SS`, «Meta Quest 3»), и через SteamVR/ALVR (`steamvr:alvr_server:230YC0XXXX00XX`,
  «Meta Quest Pro»). Чтобы это не порождало два профиля, профиль хранит псевдонимы ключей
  (`deviceAliases`, до 8 штук, без дублей и без основного ключа).
  * Когда шлем виден одновременно через ADB и через SteamVR с потоковым драйвером
    (`alvr_server`, `virtualdesktop`; см. `HeadsetProfiles.IsStreamingDriver`), ключ SteamVR
    записывается в `deviceAliases` ADB-профиля (ADB-метки — основные).
  * Прямые PC-шлемы (`htc`, `index`, `lighthouse`, …) никогда не привязываются к ADB-устройству:
    для них `HeadsetProfiles.SteamVrDescribesSameHeadset` возвращает `false`.
  * Поиск профиля — `FindAllForDevice(profiles, info)`: сначала по `info.Key` (основной ключ, затем
    псевдонимы), затем (если это тот же потоковый шлем) по `info.SteamVrKey` (основной ключ, затем
    псевдонимы). Общий потоковый ключ ALVR не «притягивает» ADB-профиль *другого* шлема (с другим
    ADB-серийным номером).
  * Если задетектирован только SteamVR, а профиль найден по псевдониму — ADB-идентичность профиля
    не перезаписывается синтетическими метками SteamVR/ALVR (`RefreshDevice` возвращает `false`).
  * Если сначала был создан профиль по SteamVR (например «Meta Quest Pro»), а затем шлем появился
    в ADB — профиль **перепривязывается**: `DeviceKey` становится `adb:<serial>`, старый ключ
    SteamVR уходит в `deviceAliases`, поля устройства обновляются по ADB, а автоматическое имя
    меняется на «Meta Quest 3» (`NeedsAdbRebind` → повторное применение профиля в
    `UpdateHeadsetDetection`). Переименованный пользователем профиль сохраняет имя.
  * Профили-дубли, накопившиеся до появления псевдонимов (два авто-профиля одного шлема),
    **объединяются** при ближайшем применении профиля: выживает профиль с пользовательскими
    настройками (`HasCustomTuning`), иначе — активный (а если активного среди дублей нет — первый
    в списке); выбор делает `HeadsetProfiles.PickMergeSurvivor`. Его псевдонимы дополняются ключами
    дубля (`AbsorbIdentity`), файл дубля удаляется, активным становится выживший профиль, в журнал пишется
    `Дублирующий авто-профиль «…» объединён с профилем шлема «…» и удалён`.
* `ShouldAutoApply(info, lastKey, lastSessionMarker)` (вызывается с каноническим ключом профиля):
  применить профиль, если это новая сессия SteamVR, либо ключ устройства изменился, либо профиль
  для ключа ещё не выбран. Маркеры сессий сравниваются через `SameSessionMarker`: комбинированный
  маркер `adb:<serial>|steamvr:<…>@<session>` и SteamVR-маркер `steamvr:<…>@<session>` с той же
  SteamVR-частью — одна и та же сессия, поэтому «мигание» ADB (кабель, ошибка `adb.exe`) не
  считается новой сессией.
* `ApplyHeadsetProfile`:

  1. `FindAllForDevice(profiles, info)` — ищем профили шлема (по `Key` и, для потокового SteamVR, по
     `SteamVrKey`, с учётом псевдонимов). Если результатов несколько — это дубли, они сливаются в
     один профиль (выживает профиль с пользовательскими настройками, иначе активный — `PickMergeSurvivor`).
  2. Если профиля нет — создаём профиль с именем `DisplayName` (уникализируется `MakeUniqueName`,
     при совпадении добавляется « (2)»), заполняем `DeviceKey`, `DeviceName`, `DeviceDriver`,
     `DeviceManufacturer`, `DeviceModel`, `DeviceSerial`, псевдоним `SteamVrKey` (если шлем виден и
     через потоковый SteamVR), `IsAutoGenerated = true`, сохраняем.
  3. Если профиль есть — `RefreshDevice(profile, info, otherNames)` обновляет device-поля (ADB
     авторитетен; при перепривязке SteamVR-профиля к ADB старый ключ становится псевдонимом) и
     **переименовывает профиль только если он был назван автоматически** (текущее имя совпадает с
     прежним `DeviceName`). Профиль, переименованный пользователем, сохраняет своё имя.
  4. Профиль делается активным; при переключении в журнал пишется
     `Шлем «<имя>» — автоматически выбран профиль «<имя>»`.
* В `settings.json` запоминается `lastAutoDeviceKey` — канонический ключ профиля, для которого
  профиль уже применялся.
* Выключение переключателя останавливает автоматическое создание/выбор профилей (уже созданный
  профиль остаётся). Кнопка «Выбрать профиль шлема» позволяет применить/создать профиль вручную
  для обнаруженного шлема.
* Ручные профили (созданные кнопкой «Создать профиль» или «Дублировать») не имеют `DeviceKey` и
  псевдонимов и авто-логикой не изменяются.

## Что видно в интерфейсе

* **Профили** → карточка «Шлем и автоматические профили»: имя шлема, бейдж источника
  («ADB: шлем подключён по USB», «SteamVR: шлем активен» или «SteamVR не запущен · последние данные»),
  строка деталей, отдельно строки «ADB» и «SteamVR» (`HeadsetProfiles.DescribeAdbSource` /
  `DescribeSteamVrSource`), переключатель авто-профилей, кнопка «Выбрать профиль шлема».
* **Диагностика** → строки «Шлем (ADB / SteamVR)», «Источник ADB» (включая путь к `adb.exe`),
  «Источник SteamVR».

## Что проверено на реальной машине

* **ADB (подтверждено)**: при подключённом по USB Meta Quest 3 `adb devices -l` показал
  `2G0YC5ZH0104SS device product:eureka model:Quest_3 device:eureka transport_id:1`;
  `getprop` дал `ro.product.model='Quest 3'`, `ro.product.manufacturer='Oculus'`,
  `ro.product.brand='oculus'`, `ro.product.device='eureka'`. Итог: `DisplayName = «Meta Quest 3»`,
  `Key = "adb:2G0YC5ZH0104SS"`. При одновременно известном SteamVR-шлеме («Meta Quest Pro»,
  `steamvr:alvr_server:230YC0XXXX00XX`) выбран **ADB** — приоритет подтверждён (`_research/adb_probe`,
  затем в самом приложении).
* **SteamVR (подтверждено ранее)**: `vrserver.txt` с активным HMD `alvr_server.230YC0XXXX00XX`,
  `LastKnown`: `Oculus` / `Meta Quest Pro` → профиль создан автоматически («Meta Quest Pro»).
* Сценарий «SteamVR не запущен» проверен на реальной машине (диагностика: «SteamVR: последний
  известный (SteamVR не запущен)»).
* Другие шлемы (HTC VIVE Pro, Valve Index, Pico и т.п.) — только модульные тесты с синтетическими
  данными по обоим источникам; физических шлемов для проверки нет.

## Ограничения

* Модель шлема SteamVR берётся из `LastKnown` только при совпадении серийного номера с активным
  HMD, иначе имя строится по драйверу (например, «ALVR»). Это сознательный выбор: лучше
  нейтральное имя, чем имя от другого шлема.
* Серийный номер ADB (`2G0YC5ZH0104SS`) и серийный номер шлема в SteamVR/ALVR
  (`230YC0XXXX00XX`) — разные: ADB и SteamVR дают разные ключи (`adb:…` и `steamvr:…`). Они
  связываются псевдонимами (`deviceAliases`), поэтому у одного шлема один авто-профиль. Связка
  работает для потоковых драйверов SteamVR (`alvr_server`, `virtualdesktop`); прямой PC-шлем
  (например `htc`) с ADB-устройством не связывается.
* Связка «ключ SteamVR → ADB-профиль» появляется, когда шлем одновременно виден в обоих источниках
  (или когда ключ уже сохранён псевдонимом). Если шлем ни разу не был виден одновременно с ADB, а
  затем ADB-серийный номер сменился, будет создан новый профиль.
* Если пользователь переименует автоматически созданный профиль, последующее уточнение имени
  шлема профиль не переименует (имя пользователя сохраняется), но device-поля обновятся.
* `steamvr.vrsettings` перезаписывается SteamVR во время сессии; чтение может кратковременно
  получить неполный файл — ошибка игнорируется до следующего опроса.
* ADB-детекция требует включённой отладки по USB на шлеме и подключённого кабеля; если шлем
  виден как `unauthorized`/`offline`, он не используется, а в диагностике показывается причина.
* Определение шлема само по себе не использует OpenVR API; OpenVR используется только для
  read-only наблюдения за контроллерами (см. `ARCHITECTURE.md`, раздел «Наблюдение OpenVR»).
