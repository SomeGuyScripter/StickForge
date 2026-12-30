# StickForge Mobile — компаньон для Meta Quest по ADB

> Статус: проектный документ + рабочий прототип слоя данных (29.12.2026).
> Родственные документы: [QUEST_STANDALONE.md](QUEST_STANDALONE.md) (можно ли запустить
> StickForge на самом шлеме), [ARCHITECTURE.md](ARCHITECTURE.md), [PROTOCOL.md](PROTOCOL.md).

## Короткий ответ

Да, «второе приложение StickForge Mobile» реально — но с двумя важными поправками к исходной идее:

1. **StickForge Mobile — это Windows-приложение-компаньон, а не APK на шлеме.**
   ADB — протокол хоста: на самом шлеме `adb` нет, чужое APK не может перечислять установленные
   пакеты (`pm list packages`), читать их метаданные или устанавливать/переустанавливать APK без
   root. Всё, что описано ниже (детект подключения, список приложений, иконки, установка библиотеки
   в игры), делается **с ПК, подключённого к шлему по USB**. См. [QUEST_STANDALONE.md](QUEST_STANDALONE.md)
   — там разобрано, почему APK на шлеме не может перехватывать стики других приложений.

Принцип продукта: **вся настройка поведения — только через приложение на ПК**. Шлем
«съедает» нужные библиотеки (наш OpenXR-слой внутри APK игры) и просто хранит поведение
стика — как оно должно себя вести. Ни на шлеме, ни в игре ничего не настраивается:
дальнейшая настройка всегда совершается через программу на ПК (профили, параметры
коррекции, телеметрия — через `adb forward tcp:39533`, см. PROTOCOL.md).

2. **Код не копируется — StickForge Mobile ссылается на `StickForge.Core`.**
   `StickProcessor`, `CorrectionPipeline`, `Filters`, калибровка и профили уже живут в Core
   (net10.0, без зависимостей от UI). StickForge.App (WinUI 3), StickForge.Probe и новый
   StickForge.Quest уже так делают. Mobile получит весь фикс «бесплатно», а правки алгоритма
   не придётся тащить в двух местах.

Что уже работает на живом Quest 3 (серийный 2G0YC5ZH0104SS, Android 14):

- шлем на «главной странице»: **Meta Quest 3**, серийник, модель/производитель/кодовое имя,
  Android 14 (SDK 34), заряд («73% · заряжается»), свободное место (`/data`: 354.9 ГБ из 448.4 ГБ);
- список VR-приложений: 194 пакета всего, 22 сторонних, 17 с VR-активностью;
- по каждому стороннему VR-приложению: **название, версия, версияCode, размер APK, путь, ABI**
  и **иконка** — у всех 5 установленных пользователем VR-приложений иконка извлечена
  (4 растра PNG/WebP + ALVR как SVG, см. ниже).

## Проверенные факты (живой Quest 3, adb.exe из platform-tools)

| Что | Команда | Результат |
| --- | --- | --- |
| Детект шлема | `adb devices -l` | `device product:eureka model:Quest_3 device:eureka` |
| Идентичность | `adb shell getprop` | `ro.product.model=Quest 3`, `ro.product.manufacturer=Oculus`, `ro.serialno=2G0YC5ZH0104SS`, SDK 34 |
| Заряд | `adb shell dumpsys battery` | `level`, `status`, `USB powered` (45→73% за вечер, зарядка по USB) |
| Место | `adb shell df -k /data` | 448.4 ГБ всего / 354.9 ГБ свободно |
| Все пакеты | `adb shell pm list packages [-3]` | 194 всего / 22 сторонних |
| VR-приложения | `adb shell cmd package query-activities --brief -a android.intent.action.MAIN -c com.oculus.intent.category.VR` | 17 VR-активностей |
| Версия/ABI | `adb shell dumpsys package <pkg>` | `versionName=20.14.1`, `versionCode=18091521`, `primaryCpuAbi=arm64-v8a` |
| Путь APK | `adb shell pm path <pkg>` | `/data/app/~~.../base.apk` |
| Размер | `adb shell stat -c %s <path>` | байты |
| Скачивание APK | `adb -s S exec-out cat <path>` | работает без root (проверено на APK 2–169 МБ) |
| Метаданные APK | `aapt2 dump badging <apk>` (build-tools) | label, versionName/Code, `application-icon-*`, native-code |
| Иконка | `aapt2 dump xmltree --file <res>` + `aapt2 dump resources <apk>` | см. «Иконки» |

Всё это реализовано в `src/StickForge.Core/Devices/QuestInspector.cs` (только adb/aapt2, без UI;
парсеры — чистые статические методы, покрыты тестами) и видно в работе через
`tools/StickForge.Quest`:

```text
Шлем: Meta Quest 3
  Серийный номер (ADB): 2G0YC5ZH0104SS
  Модель: Quest 3 · производитель: Oculus · кодовое имя: eureka
  Android: 14 (SDK 34)
  Заряд: 73% · заряжается
  Память /data: свободно 354.9 ГБ из 448.4 ГБ

VR-приложения (установленные пользователем):
  * ALVR (alvr.client.stable)      версия 20.14.1 · APK 20.0 МБ · arm64-v8a · иконка SVG
  * Theater Elsewhere (...)        версия 2.0.143 : vr_only · APK 25.6 МБ · PNG-иконка
  * H3VR 2 / Godot 4 / handseducationmodule — PNG/WebP-иконки
```

Заметка: `versionName` «2.0.143 : vr_only» — не баг парсинга: такая строка реально записана в
APK (aapt2 показывает то же самое).

## Иконки приложений («аватарки»)

Иконку берём из APK приложения (cover art из магазина Meta локально недоступен). В APK она
бывает трёх видов, все разобраны:

| Вид | Пример | Как достаём |
| --- | --- | --- |
| Растр (PNG/WebP) | H3VR 2 (`res/mipmap-xxxhdpi/app_icon.png`), Godot 4 (WebP) | напрямую из ZIP, максимальная плотность из `application-icon-*` |
| adaptive-icon → растр | Quest Apk Installer (foreground → `res/5c.webp` 640dpi) | `xmltree` → id ресурса → `dump resources` → файл |
| adaptive-icon → вектор | ALVR (foreground → `res/drawable/ic_launcher_foreground.xml`, раствора-растра в APK нет вообще) | VectorDrawable → **SVG** (группы/transform, fill/stroke, градиенты — стартовым цветом) |
| вектор + запасной растр | Theater Elsewhere (`res/BJ.xml` — вектор, но есть `mipmap/ic_launcher` → `res/RJ.png`) | предпочитаем растровый mipmap с именем `ic_launcher` |

Для Windows-приложения SVG тоже годится: WinUI 3 умеет `SvgImageSource`. Итог — «аватарка»
есть у всех проверенных приложений; деградация (серый силуэт) возможна только для экзотики
(theme-цвета `?attr/...`, clip-path пока не конвертируются).

## Архитектура StickForge.App.Mobile

```text
StickForge.App.Mobile (WinUI 3, net10.0-windows)   ← новый проект
  ├── StickForge.Core            ← тот же Core: StickProcessor, CorrectionPipeline, профили
  │     └── Devices/
  │           ├── AdbHeadsetDetector   ← уже есть (adb devices -l, поиск adb.exe)
  │           ├── QuestInspector       ← уже есть (статус шлема, пакеты, иконки)
  │           └── (план) ApkPatcher    ← pull APK → вставить слой → apksigner
  ├── (план) OpenXrLayerAssets   ← libstickforge_layer.so + манифест слоя
  └── adb.exe / aapt2.exe        ← внешние утилиты (platform-tools / build-tools)
```

Страницы:

- **Главная (шлем)**: имя, серийный номер, заряд (обновлять раз в 30–60 с), свободное место,
  Android-версия, индикатор «подключено/нет». Данные — `QuestInspector.ReadStatus(serial)`.
- **Приложения**: сетка карточек — иконка + название + версия + размер APK + стороннее/системное.
  Кэшировать скачанные APK и иконки в `%LOCALAPPDATA%\StickForge\apps\<package>\`, чтобы не
  тянуть 100+ МБ повторно (`--max-mb`-подобный лимит, прогресс скачивания).
- **Установка фикса** (этап 2, см. ниже): на карточке игры кнопка «Установить StickForge-слой».

## Установка OpenXR-библиотеки в игру (этап 2)

Механизм тот же, что описан в [QUEST_STANDALONE.md](QUEST_STANDALONE.md) (план прототипа слоя),
но ставит его компаньон с ПК:

1. `QuestInspector.PullFile` — скачать `base.apk` игры (плюс split-APK, если `pm path` вернёт несколько).
2. Вставить в APK: `assets/openxr/1/api_layers/implicit.d/StickForgeLayer.json` (манифест из
   QUEST_STANDALONE.md) и `libstickforge_layer.so` (lib/arm64-v8a). Нюанс: `.so` в существующих
   APK хранятся выровненными (STORED) — при пересборке ZIP это надо сохранить (иначе
   `adb install` отклонит APK).
3. Переподписать `apksigner` (свой ключ, в комплекте или сгенерированный).
4. `adb uninstall <pkg>` + `adb install <new.apk>` — **подпись меняется, поэтому данные игры
   стираются** (сохранения в облаке Meta/игры могут частично спасти).
5. Слой перехватывает OpenXR-функции (`xrSyncActions`, `xrGetActionStateVector2f`, …) в процессе
   игры и применяет фикс из Core-алгоритма (порт в C++/NDK).

## «Смотреть наш фикс»

Слой поднимает TCP-сервер в процессе игры на `127.0.0.1:39533` (порт — из PROTOCOL.md):

- компаньон делает `adb forward tcp:39533 tcp:39533` и подключается;
- шлёт конфиг JSON (как в StickForge на ПК) и получает телеметрию «сырое → исправленное»;
- плюс `adb logcat -s StickForge` — лог слоя.

## Риски и ограничения

| Риск | Что это значит | Смягчение |
| --- | --- | --- |
| Подпись/данные | переустановка стирает данные игры | предупреждение в UI; бэкап `adb backup`/`pm path` не гарантирован |
| Store-игры | защита Meta, обновление магазина перезапишет пропатченный APK | работает как QuestPatcher (для некоторых игр доказано); после обновления — перепатчить |
| Античит | в онлайн-играх модифицированный APK может банить | предупреждать; список «безопасных» игр вести вручную |
| Слой не грузится | квестовый OpenXR-загрузчик может не следовать discovery-спецификации Khronos (см. QUEST_STANDALONE.md) | это эксперимент; фолбэк — PCVR (SteamVR/ALVR), где StickForge уже работает |
| ADB-разрешения | нужны «Отладка по USB» в настройках разработчика шлема | подсказка в UI, детект через `adb devices -l` |
| `.so` в APK | выравнивание (zipalign) при пересборке | zipalign.exe из build-tools + проверка apksigner |

**Честно не проверено**: слой в чужой APK ещё не ставился и на устройстве не запускался; всё,
что выше про шаги 2–5 — план, проверенный только до чтения данных (шаг 1 и весь слой данных
проверены на живом Quest 3).

## Дорожная карта

- **0 (сделано)**: QuestInspector + 24 теста + `tools/StickForge.Quest` — чтение шлема,
  приложений, версий, иконок (этот документ, коммиты 5dbf1e4/0706f65).
- **1 (готов)**: `StickForge.App.Mobile` (WinUI 3) — страницы «Шлем» (имя/серийник/Android/заряд/
  место), «Приложения» (список VR-приложений с иконками, версиями и размерами; кэш APK/иконок в
  `%LOCALAPPDATA%\StickForge\Mobile`; автозагрузка иконок с заглушкой «?» для неудачных),
  «Настройки» (ПОРТ настроек коррекции: те же профили ControllerProfile/StickTuning из
  `%LOCALAPPDATA%\StickForge\profiles`, что и у StickForge на ПК — общие туда и обратно) и
  «Мониторинг» (порт live-мониторинга: опрос слоя через `adb forward tcp:39533`, кадры
  SFQ1/SFR1 из PROTOCOL.md, Core-класс LayerTelemetryClient). По решению пользователя иконка
  приложения не делается.
- **2 (pipeline готов, ждёт нативный слой)**: `ApkPatcher` в Core — BuildLayerManifest,
  PatchApk (вставка манифеста + .so в копию APK без перекодирования существующих записей;
  .so хранится несжатым и выровненным на 4096 байт), SignApk (обёртка apksigner) — проверено
  на реальном APK ALVR (aapt2 читает пропатченный файл). В Mobile на каждом приложении есть
  кнопка **«Установить»**: кэш APK → PatchApk → подпись локальным ключом (keystore
  `%LOCALAPPDATA%\StickForge\Mobile\stickforge.keystore`, генерируется keytool автоматически)
  → **`adb install -r`** — замена APK на месте, БЕЗ удаления пакета.
  Честное ограничение (воспроизводится Android'ом, не нами): `adb install -r` сохраняет данные
  только при СОВПАДЕНИИ подписи. У пропатченного APK подпись StickForge, у магазинного — Meta:
  первая установка слоя почти наверняка получит INSTALL_FAILED_UPDATE_INCOMPATIBLE, и для неё
  потребуется одно удаление (данные игры стираются). Все ПОСЛЕДУЮЩИЕ обновления слоя проходят
  через `adb install -r` без потери данных (подпись уже StickForge).
  Кнопка требует файл `%LOCALAPPDATA%\StickForge\Mobile\layer\libstickforge_layer.so` —
  нативный слой C++/NDK ещё не написан, без него кнопка объясняет, что собирать.
- **3**: телеметрия и живой фикс через `adb forward tcp:39533`; UI настройки как в StickForge.App.
- **4**: паблик-релиз (осторожно: юридические оговорки про модификацию store-игр).
