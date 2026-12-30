# Драйвер перехвата ввода StickForge для SteamVR

`driver_stickforge.dll` — обычный внешний server-драйвер SteamVR. Он **не регистрирует
ни HMD, ни контроллеров** (кроме синтетического тестового контроллера при
`STICKFORGE_TEST_CONTROLLER=1`) и не зависит от ALVR: перехват работает для любой
игры и любого драйвера контроллеров (нативные драйверы SteamVR, Oculus/Index/Vive/WMR,
Virtual Desktop, ALVR, gamepad).

## Что делает драйвер

1. В `Init()` драйвер запрашивает у `vrserver.exe` интерфейсы `IVRDriverInput_001` …
   `IVRDriverInput_005` (одинаковые vtable, индексы `Create/Update` 0..3) и ставит на их
   методы inline-хуки через MinHook.
2. Хуки `Create*Component` запоминают, какой `VRInputComponentHandle_t` соответствует
   какому пути компонента (`/input/joystick/x`, `/input/thumbstick/y`, …) и стороне
   контроллера (токен пути или `Prop_ControllerRoleHint_Int32`).
3. Каждый `UpdateScalarComponent` для оси X/Y стика уходит в приложение StickForge по
   тому же loopback-TCP протоколу, что использует мост ALVR
   ([docs/PROTOCOL.md](../../docs/PROTOCOL.md)), и в SteamVR записывается
   возвращённое скорректированное значение. Кнопки, триггеры, хват, touch/click, позиция,
   ориентация и вибрация проходят без изменений.
4. Fail-open: если StickForge не запущен, не отвечает дольше таймаута (15 мс; первый обмен
   на новом соединении — 60 мс) или прислал некорректный ответ, в SteamVR уходит исходное
   сырое значение. Одиночный таймаут не рвёт соединение: запоздавший ответ отбрасывается
   по `seq` в следующем обмене, а сокет переоткрывается только после 4 таймаутов подряд
   (переподключение — не чаще раза в 500 мс).
5. Цепочка интерфейсов `IVRDriverInput_001..005` — форвардинг: вызов в версию N попадает
   в N-1 и т.д. Хук стоит на всех версиях, поэтому детур выполняется N раз; `DetourDepthGuard`
   гарантирует, что коррекция применяется только во внешнем (самом первом) вызове,
   вложенные просто пробрасывают уже скорректированное значение.
6. Страховка на неизвестные версии интерфейса: хук на `IVRDriverContext::GetGenericInterface`
   ставит хуки на любой `IVRDriverInput_*`, запрошенный позже (идемпотентно).

## Файлы

| Файл | Назначение |
|---|---|
| `src\stickforge_driver.cpp` | Исходник драйвера (EAPI-экспорты + `ServerDriverStickForge` + хуки). |
| `third_party\minhook`, `third_party\openvr` | MinHook и `openvr_driver.h` (только эталонные заголовки). |
| `build.ps1` | Сборка `build\driver_stickforge.dll` (MSVC x64, `vcvars64.bat` ищется автоматически или `-Vcvars`). |
| `driver\` | Готовый пакет драйвера: `driver.vrdrivermanifest`, `resources\settings\default.vrsettings`, `bin\win64\driver_stickforge.dll`. |
| `install.ps1` | Копирует `driver\` в `%LOCALAPPDATA%\StickForge\steamvr\driver` и добавляет путь в `external_drivers` в `%LOCALAPPDATA%\openvr\openvrpaths.vrpath` (бэкап `openvrpaths.vrpath.stickforge-backup`). `-NoCopy` — зарегистрировать папку на месте. |
| `uninstall.ps1` | Убирает наш путь из `external_drivers`; `-RemoveFiles` удаляет `%LOCALAPPDATA%\StickForge\steamvr`. |

## Установка

В репозитории уже лежит собранный `driver\bin\win64\driver_stickforge.dll` (совпадает с
текущим `src\stickforge_driver.cpp`), поэтому шаг 1 нужен только после правки исходника.

```powershell
# 1. собрать DLL (нужен MSVC с C++ toolset и Windows SDK)
powershell -NoProfile -ExecutionPolicy Bypass -File integration\steamvr\build.ps1

# 2. зарегистрировать драйвер в SteamVR (права администратора не нужны)
powershell -NoProfile -ExecutionPolicy Bypass -File integration\steamvr\install.ps1

# 3. запустить StickForge и SteamVR; драйвер подхватывается при следующем старте SteamVR
# проверка журнала: %LOCALAPPDATA%\StickForge\steamvr\driver\bin\win64\driver_stickforge.log
```

Откат: `powershell -NoProfile -ExecutionPolicy Bypass -File integration\steamvr\uninstall.ps1`.

## Переменные окружения

| Переменная | Действие |
|---|---|
| `STICKFORGE_DISABLE=1` или `STICKFORGE_IPC_ADDR=off` | драйвер загружается, но ничего не перехватывает |
| `STICKFORGE_IPC_ADDR=host:port` | переопределить адрес IPC-сервера (по умолчанию `127.0.0.1:39531`) |
| `STICKFORGE_TEST_CONTROLLER=1` | зарегистрировать два синтетических контроллера `oculus_touch` (Left/Right), которые генерируют движение стика — для проверки без шлема |

## Взаимодействие с мостом ALVR (защита от двойной коррекции)

Если в системе используется и драйвер StickForge, и пропатченный ALVR
([../alvr/README.md](../alvr/README.md)), оба перехвата не должны сработать подряд.
В `stickforge_bridge.rs` перед каждым перехватом проверяется
`GetModuleHandleW(L"driver_stickforge.dll")`: `vrserver.exe` загружает ALVR-драйвер и
`driver_stickforge.dll` в один процесс, поэтому при наличии нашего драйвера мост ALVR
ничего не делает и возвращает пакет стиков как есть — коррекцию применяет только драйвер
SteamVR. Без драйвера StickForge мост ALVR работает как раньше.

## Ограничения и известные особенности

- Перехватываются только оси стика (`/input/*/x`, `/input/*/y`, нормализованные скаляры).
  Если путь компонента не распознан при создании (`UpdateScalar for unknown handle …` в
  логе), значение не корректируется — это видно по счётчику `unknownScalar`.
- Если сторона контроллера (лево/право) не определяется ни по пути, ни по
  `Prop_ControllerRoleHint_Int32`, коррекция для этого стика не выполняется (сырое
  значение), чтобы не перепутать стики.
- Хуки ставятся на версии `IVRDriverInput_001..005`; более новые версии подхватываются
  хуком `GetGenericInterface`.
- Драйвер один на процесс `vrserver.exe`; при перезапуске SteamVR хуки ставятся заново.
- Активная коррекция работает, только пока приложение StickForge запущено (в том числе
  скрытым в системном трее — переключатель «Оставаться в системном трее после закрытия
  окна»). В режиме предпросмотра и при остановленном приложении в SteamVR идёт сырой ввод.
- Наблюдение OpenVR (когда IPC-мост не подключён) — только чтение; значения в SteamVR
  оно не записывает.

## Проверка

- `driver_stickforge.log` в `bin\win64\` рядом с DLL: `hooks installed: N trampolines`,
  счётчики запросов/таймаутов/ошибок, `connected=1`, `replaced≈stick` при активной работе.
- Приложение StickForge: индикатор «Мост ввода подключён · 127.0.0.1:39531», вкладка
  «Диагностика» — счётчики IPC-сервера и журнал драйвера.
- Тестовый контроллер (`STICKFORGE_TEST_CONTROLLER=1`) + `tools\StickForge.Probe` /
  вкладка «Живой мониторинг» — видно, что скорректированные значения доходят до SteamVR.
