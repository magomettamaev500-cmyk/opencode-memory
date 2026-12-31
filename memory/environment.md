# Окружение

## Система

- ОС: Windows 10 Pro, версия `10.0.19045`, x64.
- Shell: PowerShell `5.1.19041.6456`.
- Локаль: `ru-RU`.
- Кодовая страница консоли по умолчанию — **866**. Кириллица в выводе
  команд ломается. Лечится: `chcp 65001` или
  `[Console]::OutputEncoding = [Text.Encoding]::UTF8`.
- User profile: `C:\Users\rodio`, домашняя директория в git — `~/`.

## Инструменты

| Инструмент      | Версия                | Путь                                        |
| --------------- | --------------------- | ------------------------------------------- |
| node            | v24.21.0              | `C:\Program Files\nodejs\node.exe`          |
| git             | 2.55.0.windows.5      | `C:\Program Files\Git\cmd\git.exe`          |
| gh (GitHub CLI) | 2.102.1               | `C:\Program Files\GitHub CLI\gh.exe`        |
| winget          | —                     | `%LOCALAPPDATA%\Microsoft\WindowsApps\winget.exe` |
| MinGW-w64 i686  | WinLibs GCC 16.2.0    | `C:\Users\rodio\SendyTools\vendor\mingw32\bin\g++.exe` |

- **MSVC / VS Build Tools 2022 не установлены и не ставятся**: 3 попытки
  (winget и bootstrapper) — обрывы сети до `download.visualstudio.microsoft.com`
  (код 1 / 1602). Не пытаться снова без запроса пользователя. Для x86-сборок
  использовать MinGW i686 из `vendor\mingw32\` (не путать с x86_64-алиасом
  winget в PATH).

- `git` и `gh` **не были** установлены в системе изначально — поставлены
  2026-10-21 через `winget`.
- Авторизация GitHub: `gh auth login --web`, токен в системном хранилище
  (keyring), scope `repo`. Учётка — `magomettamaev500-cmyk`.
- `~/.gitconfig` создан через `gh auth setup-git` — git пушит через
  credential helper, токен в открытом виде не хранится.
- `chcp 65001` в PowerShell: без этого кириллица из внешних команд
  выводится как мусор.

## Речевые голоса (TTS)

- Синтез речи в системе: `Microsoft Irina` (ru-RU, жен.), `Microsoft Zira`
  (en-US, жен.).
- **Румынского/молдовского голоса нет** — ни в SAPI, ни в `Speech_OneCore`.
- Установка (нужны права администратора):
  `dism /online /add-capability /capabilityname:Language.Speech~~~ro-RO~`
- В браузере доступен Web Speech API; Google Chrome несёт облачные
  румынские голоса. `SpeechRecognition` работает только в Chrome/Edge на ПК.

## PowerShell 5.1 — важные особенности

- Кодовая страница консоли 866. Для читаемого русского вывода:
  `[Console]::OutputEncoding = [Text.Encoding]::UTF8` в начале скрипта.
- **`.ps1` с кириллицей обязан быть в UTF-8 с BOM** — без BOM PowerShell 5.1
  читает файл как ANSI, и битые кавычки роняют разбор скрипта.
- `Get-Content -Raw -Encoding UTF8` читает UTF-8 без BOM корректно.
- Chrome в системе не установлен.
- Tkinter 8.6.15 (Python 3.13) на этой машине: при русской раскладке Ctrl+S приходит
  с `keysym='??'`, `keycode=83`, `state & 0x4`; биндинг `<Control-s>` и
  `event_generate('<Control-s>')` не срабатывают. Ловить по `keycode == 83` + Ctrl
  в `<KeyPress>`. Обычный ввод буквы даёт `keysym='??'` и char='ф' и т.п.

## Браузерная проверка (инструменты агента)

- Встроенный Chromium сообщает `prefers-reduced-motion: reduce` — CSS-анимации
  отключаются. Для проверки 3D-эффектов нужен статичный запасной ракурс.
- `browser.tabs.open` не принимает `file://` — поднимать локальный HTTP-сервер.
- `browser.screenshot` падает с «needs a visible tab», если окно не в фокусе —
  сначала `browser.tabs.focus`, при неудаче открыть вкладку заново.
- `location.hash = ...` из скрипта вызывает `hashchange` асинхронно: правки DOM,
  сделанные сразу после, могут быть затёрты перерисовкой. Вызывать `App.route()`
  явно.

## Рендер картинок без генератора

- В системе **нет Chrome**, но есть Edge:
  `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe` (156.x).
- Headless-скриншот страницы ровно в пикселях:
  `msedge --headless=new --disable-gpu --hide-scrollbars --window-size=1080,1080 --virtual-time-budget=5000 --screenshot=out.png URL`
  (без `--virtual-time-budget` JS-анимации/шрифты могут не успеть).
- Повторные запуски лучше с отдельным `--user-data-dir`, иначе бывает, что
  файл не перезаписывается.
- `PIL`/Pillow установлены (проверено 2026-12-09; `python -c "import PIL"`).
- Для ресайза/размеров PNG без Pillow — `Add-Type -AssemblyName System.Drawing`
  (пути в `FromFile`/`Save` только абсолютные, иначе `FileNotFoundException`).
- Шрифты Google Fonts качаются без ключа:
  CSS `https://fonts.googleapis.com/css2?family=<Name>` → из него `.ttf`-ссылка,
  если отдать User-Agent старый/IE — придёт TTF вместо woff2.

## OpenCode

- Глобальный конфиг: `C:\Users\rodio\.config\opencode\opencode.jsonc`.
- Данные: `C:\Users\rodio\.local\share\opencode`
  - `opencode.db` — SQLite-база сессий, не редактировать.
  - `log/opencode.log` — логи.
  - `repos/` — кэш клонированных `references` с Git-репозиториев.
  - `shell/` — состояние shell-сессий.
- Пароль сервиса: `C:\Users\rodio\.config\opencode\service.json`.
- Сервер: `http://127.0.0.1:<порт>`, порт меняется при старте — брать из
  `opencode-cli.exe api get /api/info`.
- Модель по умолчанию меняется (`opencode/big-pickle` на 2026-10-23); смотреть
  в системном промпте или `opencode models`.
- Приложение: OpenCode Desktop (`%LOCALAPPDATA%\Programs\@opencodedesktop`),
  CLI в PATH нет — бинарник
  `%APPDATA%\ai.opencode.desktop\cli\<версия>-x64\opencode-cli.exe`.
- Версия на 2026-10-23: `2.1.2`.

### Плагины и API

- Глобальные плагины автозагружаются из `~/.config/opencode/plugins/*.ts`,
  без записи в `plugins` конфига; правка файла перезагружает плагин на лету,
  рестарт сервиса не нужен.
- Память между сессиями: плагин `plugins/memory-link.ts`.
  - Журнал: `~/.local/share/opencode/memory-link/sessions/*.json`,
    отладка — `debug.log` рядом.
  - Дайджест последних сессий добавляется в системный промпт на первом
    запросе сессии.
- `ctx.session.context` отдаёт сообщения с полем `type` =
  `user | assistant | idle` и текстом в `content[].text`.
- HTTP API: `opencode-cli.exe api <method> <path> -d '<json>'`.
  Аутентификация — Basic `opencode:<пароль из service.json>`.
  `POST /api/session` создаёт сессию, `POST /api/session/{id}/prompt`
  с `"resume": false` принимает сообщение без запуска модели (удобно для
  проверок без расхода токенов).

## Директории

- Документы синхронизируются с OneDrive:
  `C:\Users\rodio\OneDrive\Документы` — **не годится для git-репозиториев**
  (конфликты синхронизации). Рабочие клоны держать в `C:\Users\rodio\<имя>`.
- Рабочий каталог текущей сессии:
  `C:\Users\rodio\OneDrive\Документы\Проект по умолчанию` — статичный сайт
  (`index.html`, `css/`, `js/`, `tools/`, `dev-server.js`).

### Игровой клиент Radmir

- Клиент: `C:\Program Files (x86)\RADMIR Games\RADMIR CRMP` (рядом с
  `gta_sa.exe`). Загрузчик CEF-худа — `hud_image_0000.asi`; он читает
  **обычный JS** `hud_image_0000.js` в корне клиента. `ScriptLoader.data`
  относится к другому загрузчику (ScriptLoader) и этим ASI не используется.
- Рабочий пример пары ASI + JS: `Рабочий стол\сборк\осс спиринг`
  (`hud_image_0000.asi` и `hud_image_0000.js`; ASI побайтово равен файлу в
  клиенте).
- Лаунчер RADMIR при старте удаляет неизвестные `.asi` из корня клиента
  (проверено 2026-11-29: `hud_image_0000.asi` исчез после рестарта, остальные
  не-ASI файлы остались). Рабочий обход — класть ASI в
  `modloader\<папка>\`, JS — в корень; загрузку делает `std-asi` из modloader.
- Сборщик HUD: `C:\Users\rodio\OneDrive\Рабочий стол\source`
  (`builder.exe` → `jspath\*.js` → `ScriptLoaderData1.exe` → `.slpkg` →
  `ScriptLoaderData2.exe` → `ScriptLoader.data`). Полная рабочая копия с
  картинками — `Рабочий стол\эпелепсия сурс`.
- Актуальный Lastdance-сборщик: `Рабочий стол\подгруз ии\lastdance_builder`
  (`core.py`, `builder.py`, `bundle\`, `assets\`, `tools\ASICPP.exe`).
  ASICPP CLI: `ASICPP.exe --output out.asi script.js`; результат — один `.asi`
  с JS в RCDATA 101.

### Известные директории в профиле

| Директория               | Назначение (предположительное) |
| ------------------------ | ------------------------------ |
| `ansel`                  | проект                           |
| `meta_hack`              | проект                           |
| `meta_hack_extracted`    | распакованный `meta_hack`       |
| `minecraft-telegram-bot` | проект                           |
| `radmir-logging-system`  | проект                           |
| `opencode-memory`        | память агента (этот репозиторий) |

## Git

- `core.autocrlf` в клоне памяти выставлен в `false` — переносы строк не
  искажаются.
- Коммиты в памяти: `memory: <что записано>`.
