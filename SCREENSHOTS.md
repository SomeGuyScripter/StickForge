# Скриншоты интерфейса

В этом каталоге лежат скриншоты приложения StickForge, на которые ссылается
[README.md](../../README.md):

| Файл | Страница |
|---|---|
| `01-dashboard.png` | Панель управления (Dashboard) |
| `02-monitoring.png` | Мониторинг (Live Monitoring) |
| `03-calibration.png` | Калибровка (Calibration) |
| `04-correction-settings.png` | Настройки коррекции (Correction Settings) |
| `05-profiles.png` | Профили (Profiles) |
| `06-diagnostics.png` | Диагностика (Diagnostics) |

## Как снять скриншоты

Скриншоты не входят в репозиторий автоматически — их нужно снять на машине, где
приложение запущено (лучше с подключённым шлемом/SteamVR, чтобы на графиках были
живые значения). Recommended window size: около 1600×1050.

### Вариант 1. Скрипт (рекомендуется)

1. Запустите StickForge (`src\StickForge.App\bin\x64\Debug\net10.0-windows10.0.26100.0\win-x64\StickForge.App.exe`
   двойным кликом, либо `dotnet run --project src\StickForge.App\StickForge.App.csproj -c Debug -p:Platform=x64 --no-build`;
   подойдёт и опубликованный однофайловый Release `dist\StickForge.App.exe`).
2. В PowerShell из корня репозитория:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File scripts\capture-screenshots.ps1
   ```

3. Скрипт по очереди попросит открыть нужную страницу в приложении и нажать Enter.
   Снимок окна делается через `PrintWindow` с `PW_RENDERFULLCONTENT` (окно не
   поднимается и не переключается), файлы сохраняются в `docs/screenshots/` с
   именами из таблицы выше.

   Если хочется снять всё подряд без вопросов (страницы переключаются вручную,
   с задержкой 3 секунды между снимками):

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File scripts\capture-screenshots.ps1 -NoPrompt
   ```

### Вариант 2. Вручную

Откройте нужную страницу и нажмите `Win + Shift + S` → «Окно» (или `Alt + PrtScn`),
затем сохраните снимок в этот каталог под именем из таблицы. Можно также обрезать
только окно приложения.

## Примечание

Скриншоты — иллюстрация; всё поведение описано в [README.md](../../README.md) и
[docs/ARCHITECTURE.md](../ARCHITECTURE.md). Если какой-то страницы нет в каталоге,
соответствующая ячейка в README просто останется пустой — это не влияет на работу
программы.
