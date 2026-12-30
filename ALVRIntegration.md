# Мост StickForge для ALVR

Этот каталог содержит интеграцию StickForge в путь ввода ALVR — на случай, если шлем
подключён через ALVR. **Определение шлема и профили от ALVR не зависят**: StickForge
определяет шлем по ADB и SteamVR (см. [docs/HEADSET_DETECTION.md](../docs/HEADSET_DETECTION.md)).
Если шлем работает не через ALVR (Virtual Desktop, Link, нативные драйверы SteamVR),
патч ALVR не нужен: коррекцию в этом случае выполняет драйвер ввода SteamVR
([integration/steamvr](../steamvr/README.md)), а приложение и детекция работают так же.

## Что делает мост

ALVR-клиент присылает серверу только *изменившиеся* кнопки/оси (`changed_since_last_sync`).
Мост перехватывает пакет `ClientControlPacket::Buttons` в `server_core` **до** того, как
ALVR залогирует и смаппит кнопки, отправляет X/Y обоих стиков в StickForge по loopback-TCP
и заменяет только X/Y (и только для тех стиков, по которым пришёл ответ с флагом
`*_Applied`). Кнопки, триггеры, хват, touch/click, позиция, ориентация и вибрация идут
через ALVR без изменений.

Протокол: [docs/PROTOCOL.md](../docs/PROTOCOL.md). Цепочка ввода и обоснование точки
перехвата: [docs/ALVR_RESEARCH.md](../docs/ALVR_RESEARCH.md).

## Файлы

| Файл | Назначение |
|---|---|
| `stickforge_bridge.rs` | Модуль для `alvr\server_core\src\stickforge_bridge.rs` (только `std` + `alvr_common` + `alvr_packets`). |
| `apply_patch.ps1` | Применение/откат минимальной правки к исходникам ALVR. |

## Как применить

Нужны исходники ALVR (точка перехвата сверена с деревом `_research\ALVR\alvr`).

```powershell
# применить: скопирует мост и вставит вызов в connection.rs + mod в lib.rs
powershell -NoProfile -ExecutionPolicy Bypass -File integration\alvr\apply_patch.ps1 -AlvrPath "C:\path\to\alvr"

# повторный запуск безопасен: уже применённое пропускается (SKIPPED)

# откатить: убрать вставленные строки и файл моста
powershell -NoProfile -ExecutionPolicy Bypass -File integration\alvr\apply_patch.ps1 -AlvrPath "C:\path\to\alvr" -Revert
```

Скрипт правит ровно два места:

* `server_core\src\lib.rs` — добавляет `mod stickforge_bridge;`
* `server_core\src\connection.rs` — в ветке `ClientControlPacket::Buttons(entries) => {`
  добавляет `let entries = crate::stickforge_bridge::intercept_buttons(entries);`

Применение, идемпотентность и откат скрипта проверены на копии `server_core\src` из
`_research\ALVR` (файлы после отката совпадают байт-в-байт).

## Сборка (проверено на ALVR v20.14.1)

На Windows у ALVR нет отдельного exe сервера: драйвер SteamVR — это DLL
`alvr_server_openvr.dll`, который ALVR ставит как `bin\win64\driver_alvr_server.dll`
(а `ALVR Dashboard.exe` — это отдельное GUI `alvr_dashboard.exe`). Собирать нужно только
этот драйвер.

Что понадобилось на машине разработки (Windows 11 x64):

* Rust (rustup, stable; проверено на rustc 1.101.0), `cargo` в `PATH`;
* исходники ALVR **v20.14.1** с подмодулем `openvr`;
* FFmpeg **n7.1 gpl-shared** в `deps\windows\ffmpeg` (`include\`, `lib\*.lib`, `bin\`) —
  `alvr\server_openvr\build.rs` при фиче `gpl` линкует `avutil`/`avfilter`/`avcodec`/`swscale`
  и компилирует C++ против его заголовков (готовый архив можно взять из релизов BtbN/FFmpeg-Builds;
  `cargo xtask prepare-deps` требует UAC/choco, поэтому зависимости можно положить вручную);
* libclang для bindgen: `pip install --user libclang`, затем
  `$env:LIBCLANG_PATH = "<...>\site-packages\clang\native"`.

Порядок сборки:

```powershell
# 1. применить патч к исходникам ALVR
powershell -NoProfile -ExecutionPolicy Bypass -File integration\alvr\apply_patch.ps1 -AlvrPath "C:\path\to\alvr"

# 2. собрать драйвер сервера с фичей gpl (FFmpeg)
$env:PATH = "$env:USERPROFILE\.cargo\bin;" + $env:PATH
$env:LIBCLANG_PATH = "C:\path\to\site-packages\clang\native"
cd "C:\path\to\alvr\server_openvr"
cargo build --release --features gpl

# 3. установить: заменить driver_alvr_server.dll в установленном ALVR (оригинал сохранить!)
#    target\release\alvr_server_openvr.dll  ->  <ALVR>\bin\win64\driver_alvr_server.dll
#    target\release\alvr_server_openvr.pdb  ->  <ALVR>\bin\win64\alvr_server_openvr.pdb
```

Проверено на этой машине: `cargo build --release --features gpl` завершился с `EXIT_CODE=0`
(≈9,5 мин), `stickforge_bridge.rs` скомпилировался без изменений; `alvr_server_openvr.dll`
получился ~14,9 МБ (импорты совпадают с оригиналом 20.14.1). Установлено в
`%USERPROFILE%\Desktop\ALVRS\bin\win64\driver_alvr_server.dll`, оригиналы сохранены в
`%USERPROFILE%\Desktop\ALVRS\bin\win64_original_20.14.1\`. Скрипт
`_research\build_alvr_server_openvr.ps1` автоматизирует шаг 2 (пишет лог в `_research\alvr_build.log`).

Для отката достаточно вернуть оригинальный `driver_alvr_server.dll` из `win64_original_20.14.1`.

## Переменные окружения

| Переменная | Действие |
|---|---|
| `STICKFORGE_IPC_ADDR` | Адрес StickForge (`host:port`), по умолчанию `127.0.0.1:39531`. Значения `off`, `none`, `disabled` выключают мост. |
| `STICKFORGE_DISABLE` | `1` / `true` / `yes` — мост выключен, ALVR работает как обычно. |

## Поведение при сбоях

* StickForge не запущен/закрыт, порт недоступен, ответ не пришёл за 15 мс (первый обмен на
  новом соединении — 60 мс) — мост возвращает исходные `entries` (fail-open): ввод
  работает как без StickForge, задержки нет.
* Одиночный таймаут не рвёт соединение: запоздавший ответ отбрасывается в следующем обмене
  по `seq` (читатель пропускает до 6 устаревших ответов подряд). Соединение закрывается
  только после 4 таймаутов подряд, при ошибке ввода-вывода или некорректном ответе.
* Соединение устанавливается с таймаутом 100 мс; переподключение — не чаще раза в 500 мс.
* Мост ничего не отправляет, если в пакете нет X/Y стиков (кэш обновляется по
  накопительному состоянию ALVR-клиента).
* Заменяются только X/Y и только при установленном флаге `*_Applied` в ответе.

## Как проверить

1. Запустите StickForge (см. корневой [README.md](../README.md)).
2. Запустите SteamVR с пропатченным ALVR: драйвер `alvr_server` загружается из
   `<ALVR>\bin\win64\driver_alvr_server.dll` — это видно в `Steam\logs\vrserver.txt`:
   «Loaded server driver alvr_server (IServerTrackedDeviceProvider_004) from
   …\ALVRS\bin\win64\driver_alvr_server.dll». Сервер ALVR поднимается внутри `vrserver.exe`
   (слушает UDP 9943 и веб-порт 7756).
3. Подключите шлем через ALVR. При первом пакете `Buttons` со стиком в журнале StickForge
   появляется «Мост ввода подключился к StickForge», на странице «Диагностика» — «Мост ввода:
   подключён · 127.0.0.1:39531», счётчики кадров растут при движении стиками.
4. Страница «Live Monitoring»: сырой и скорректированный сигнал, режимы
   Passthrough / Correction Preview / Active Correction / Emergency Bypass.

## Что проверено, а что нет

Проверено на этой машине:

* сборка `stickforge_bridge.rs` в составе `alvr_server_openvr` 20.14.1 (EXIT_CODE=0);
* установленный драйвер загружается SteamVR (см. выше, `vrserver.txt` 27.12.2026 14:47:44),
  сервер ALVR работает внутри `vrserver.exe` (UDP 9943, TCP 7756);
* Rust-мост ↔ StickForge по IPC без шлема: отдельный крейт `_research\bridge_probe`
  компилирует настоящий `stickforge_bridge.rs` (через `#[path]`) и вызывает
  `intercept_buttons` с теми же `ButtonEntry`, что приходят из `connection.rs`. При
  запущенном StickForge в режиме Active Correction на выходе — скорректированные X/Y из
  StickForge (а не сырые), в журнале StickForge — «Мост ввода подключился к StickForge» /
  «Мост ввода отключился от StickForge (ввод идёт напрямую)»;
* протокол: `_research\ipc_probe.py` (Python-клиент к 127.0.0.1:39531) — ответы 32 байта,
  magic `SFR1`, `mode=2` (Active Correction), `status=0x09` (`LeftApplied | CorrectionApplied`),
  обработка 17–63 мкс на кадр.

Не проверено: реальные пакеты `Buttons` от ALVR-клиента (Quest 3) и игра — на момент
проверки шлем не был подключён (`adb devices` пуст), поэтому живой путь
Quest 3 → ALVR → StickForge → SteamVR → игра остаётся проверить пользователю
(см. `docs/TEST_PLAN.md`, раздел 6).

## Ограничения

* Мост работает только для шлемов, подключённых через ALVR. Для остальных драйверов вход в
  SteamVR идёт мимо ALVR — в этом случае нужен драйвер ввода SteamVR
  ([integration/steamvr](../steamvr/README.md)); детекция шлема и авто-профили работают в обоих
  случаях (ADB/SteamVR).
* Guard двойной коррекции: если в процессе `vrserver` загружен `driver_stickforge.dll`
  (`GetModuleHandleW`), мост возвращает исходные записи — коррекцию делает драйвер, значения не
  корректируются дважды.
* Мост рассчитан на протокол StickForge версии 1 (см. `docs/PROTOCOL.md`).
