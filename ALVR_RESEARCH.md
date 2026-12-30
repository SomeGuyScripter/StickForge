# Исследование пути ввода ALVR → SteamVR и выбор точки перехвата

Исследование выполнено по исходникам ALVR, лежащим в `_research/ALVR/alvr` (установленный на
машине сервер — ALVR 20.14.1). Все ссылки на файлы и строки ниже относятся именно к этому срезу.

## Цепочка аналогового ввода стиков

```
Meta Quest 3 (OpenXR)
  └─ client_openxr/src/interaction.rs :: update_buttons()        (шлёт только изменившиеся значения)
       └─ stream.rs → ClientControlPacket::Buttons(Vec<ButtonEntry>)
            └─ server_core/src/connection.rs:1330  match packet { ClientControlPacket::Buttons(entries) => … }
                 ├─ (опционально) логирование нажатий
                 └─ controller_button_mapping_manager.map_button(entry)   (input_mapping.rs:645)
                      └─ ServerCoreEvent::Buttons(Vec<ButtonEntry>)
                           └─ server_openvr/src/lib.rs:474-490  SetButton(path_id, value)
                                └─ server_openvr/cpp/alvr_server/alvr_server.cpp:485  SetButton(...)
                                     └─ Controller.cpp:142  Controller::SetButton
                                          └─ vr::VRDriverInput()->UpdateScalarComponent(...)  (X/Y — scalar)
                                               └─ SteamVR → игра
```

Идентификаторы осей: `alvr_common::LEFT_THUMBSTICK_X_ID`, `LEFT_THUMBSTICK_Y_ID`,
`RIGHT_THUMBSTICK_X_ID`, `RIGHT_THUMBSTICK_Y_ID` (макрос `controller_inputs!` в
`common/src/inputs.rs`, пути `/user/hand/{left,right}/input/thumbstick/{x,y}`); touch/click —
`*_THUMBSTICK_TOUCH_ID`, `*_THUMBSTICK_CLICK_ID`. Значения — `ButtonValue::Scalar(f32)` или
`ButtonValue::Binary(bool)` (`packets/src/lib.rs:178-187`).

Клиент присылает только изменившиеся входы (`changed_since_last_sync` в `update_buttons`), поэтому
в одном пакете может быть только одна ось одного стика — мост обязан кэшировать состояние.

## Подтверждённая точка перехвата

`server_core/src/connection.rs`, ветка `ClientControlPacket::Buttons(entries)` (строка 1330) — до
логирования и до `map_button`:

```rust
ClientControlPacket::Buttons(entries) => {
    // StickForge: substitute corrected thumbstick X/Y before ALVR logs or maps them (fail-open).
    let entries = crate::stickforge_bridge::intercept_buttons(entries);
    { /* логирование нажатий */ }
    if let Some(manager) = &mut controller_button_mapping_manager { … manager.map_button(entry) … }
}
```

Почему именно здесь:

* **Единственный путь**, которым аналоговые оси стиков попадают в SteamVR: других источников
  `LEFT/RIGHT_THUMBSTICK_X/Y` в `server_core` нет (кроме синтеза жестов рук, который идёт по
  трекингу, а не по стику).
* **До `map_button`**: скорректированные значения проходят штатный маппинг (включая пороги
  `HysteresisThreshold`, если пользователь назначил действие на стик как на кнопку) и дальше в
  `SetButton` → `UpdateScalarComponent` → SteamVR.
* **Одно место, минимальный патч**: один вызов в Rust-модуле `server_core`, без изменения C++,
  OpenVR-драйвера, прошивки и HID.
* **Полный контроль над тем, что уйдёт дальше**: `intercept_buttons` возвращает тот самый
  `Vec<ButtonEntry>`, который уходит в маппинг; можно либо заменить X/Y, либо вернуть исходные
  записи, но не то и другое одновременно.
* **Остальные входы не затрагиваются**: кнопки, триггеры, хват (squeeze), touch, click, трекинг
  головы/контроллеров, вибрация идут другими пакетами/ветками и не меняются.

Точка перехвата подтверждена чтением исходников и сопоставлением с реально установленным ALVR
(драйвер `alvr_server` в SteamVR, `vrserver.txt`: `Active HMD set to alvr_server.<serial>`).
**Патч собран и запущен**: `apply_patch.ps1` применён к исходникам ALVR v20.14.1,
`cargo build --release --features gpl` в `alvr\server_openvr` завершился с `EXIT_CODE=0`,
полученный `alvr_server_openvr.dll` (~14,9 МБ) установлен как
`%USERPROFILE%\Desktop\ALVRS\bin\win64\driver_alvr_server.dll` (оригинал — в
`win64_original_20.14.1`). SteamVR загружает его (`vrserver.txt` 27.12.2026 14:47:44: «Loaded
server driver alvr_server (IServerTrackedDeviceProvider_004) from
…\ALVRS\bin\win64\driver_alvr_server.dll»), а сервер ALVR поднимается внутри `vrserver.exe`
(слушает UDP 9943 и веб-порт 7756). Живой шлем при проверке подключён не был (`adb devices`
пуст), поэтому реальные `Buttons` от клиента не проверялись; мост проверен отдельным крейтом
`_research\bridge_probe`, который компилирует настоящий `stickforge_bridge.rs` и вызывает
`intercept_buttons` — при запущенном StickForge (Active Correction) мост получает по IPC
скорректированные X/Y и подставляет их в `entries` (см. `integration/alvr/README.md`).

## Рассмотренные альтернативы

| Вариант | Оценка |
|---|---|
| **Патч `server_core` (выбран)** | Минимальный Rust-модуль + loopback IPC, fail-open, все входы кроме X/Y стика не трогаются. Требует пересборки ALVR (`cargo xtask build-streamer`), то есть применим только к ALVR-пользователям; для определения шлема и авто-профилей ALVR **не** используется (см. `HEADSET_DETECTION.md`). |
| Свой OpenVR-драйвер (аналог `driver_vrinputemulator`) | Вмешивается в `IVRDriverInput`/`IVRSystem`, требует C++/OpenVR SDK, подписи/регистрации драйвера, отдельного процесса и «прозрачного» проброса всех остальных компонентов; для аналоговых осей драйвер-посредник должен перехватывать `UpdateScalarComponent` от драйвера шлема, что OpenVR штатно не позволяет (несколько драйверов не могут писать одни и те же компоненты). Не проверялось; существенно больше кода и рисков. |
| OpenVR API из C# (P/Invoke `openvr_api.dll`) | Отвергнут: в установленном `openvr_api.dll` нет экспорта `VR_GetTrackedDeviceString`, заголовков `openvr.h` на машине нет; пробник `VR_InitInternal` + `FnTable:IVRSystem_026` упал с `0xC0000005` на вызове по предполагаемому индексу таблицы (раскладка FnTable не подтверждена). Кроме того, `VR_Init` может сам запускать SteamVR. Для детекции шлема достаточно файлов SteamVR. |
| Глобальный перехват HID / фильтр драйверов Windows | Не обосновано: стики Quest 3 идут не как отдельное HID-устройство, а внутри потока ALVR/OpenXR; перехват HID ломал бы другие устройства и требовал бы подписи драйвера. Не используется. |
| Перехват виртуального устройства SteamVR (hidapi/vJoy) | Не даёт доступа к аналоговым осям VR-контроллеров в SteamVR. |

## Что даёт патч на практике

* `StickForge` слушает `127.0.0.1:39531`; мост ALVR (как и драйвер ввода SteamVR,
  `integration/steamvr`) подключается как TCP-клиент.
* На каждый пакет с X/Y стика мост отправляет 36-байтный запрос и получает 32-байтный ответ
  (см. `PROTOCOL.md`); в `entries` заменяются только X/Y, для которых в ответе стоит `*_Applied`.
* Если StickForge не запущен, выключен, не отвечает за 15 мс (60 мс на первый обмен нового
  соединения) или ответ неверен — мост
  возвращает исходные записи: ввод идёт напрямую, как без патча.
* В режимах Passthrough / Correction Preview / Emergency Bypass сервер возвращает сырые значения,
  поэтому замена является no-op — игра получает исходный ввод.
* В Active Correction возвращаются скорректированные значения; сырые в SteamVR не уходят.

## Ограничения и честный статус

* Rust-мост скомпилирован и установлен (см. выше): `stickforge_bridge.rs` собирается в составе
  `alvr_server_openvr` 20.14.1 без изменений, а связка «Rust-мост → IPC → пайплайн → ответ →
  подмена X/Y в `entries`» проверена крейтом `_research\bridge_probe`. Дополнительно логика и
  протокол покрыты юнит-тестами C# (`IpcTests`, `PipelineTests`, `StickProcessorTests`) и
  имитатором `tools/StickForge.Probe`.
* Патч `apply_patch.ps1` проверен на копии `server_core/src` (применение, идемпотентность, откат —
  исходные файлы восстанавливаются байт-в-байт) и на рабочем клоне ALVR v20.14.1 (из него собран
  установленный драйвер).
* End-to-end «Quest 3 → ALVR → StickForge → SteamVR → игра» с живым шлемом не проверялся: на
  момент проверки шлем не был подключён (`adb devices` пуст). Проверены загрузка драйвера
  SteamVR, запуск сервера ALVR в `vrserver.exe`, Rust-мост ↔ StickForge по IPC и протокол
  (`_research\ipc_probe.py`). Инструкция для живой проверки — в `TEST_PLAN.md`.
* Read-only наблюдение OpenVR требует активного HMD в SteamVR: без подключённого шлема
  `VR_Init` возвращает 108 (`HmdNotFound`), и приложение показывает «Наблюдение OpenVR
  недоступно: OpenVR не инициализирован (код 108)». С ALVR HMD активируется только после
  подключения клиента, поэтому наблюдение с реальными контроллерами зависит от живой сессии
  шлема; коррекция идёт через мост ALVR (`integration/alvr`) или драйвер ввода SteamVR
  (`integration/steamvr`) — независимо от того, какой путь ввода у шлема.
* Для пользователей **не-ALVR** шлемов (Virtual Desktop, Link, нативные SteamVR-шлемы) путь ввода
  другой, но перехват реализован отдельным драйвером ввода SteamVR (`integration/steamvr`,
  `driver_stickforge.dll`: MinHook-хуки на `IVRDriverInput_001..005` в `vrserver`, подмена X/Y в
  `UpdateScalarComponent`) — ALVR для него не нужен. Определение шлема, авто-профили, интерфейс и
  алгоритм коррекции работают в обоих случаях. Если не подключён ни один мост ввода, приложение
  честно показывает «мост не подключён» и не имитирует данные.
