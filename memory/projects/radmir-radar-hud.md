# Radar HUD — подгруз миникарты для Radmir RP

- Путь: `C:\Users\rodio\OneDrive\Рабочий стол\подгруз ии`
- Референс: `C:\Users\rodio\OneDrive\Рабочий стол\source` — CEF/JS-сборщик ScriptLoader, не MoonLoader.

## Задачи

- Добавить `/radarcolor` (цвет обводки) и `/radar` (форма) с сохранением настроек, не ломая HUD Radmir.

## Решения

- HUD Radmir — CEF/JS: команды через `podklyuchitKomanduChata`, диалоги `addDialogInQueue` + перехват `sendClientEvent`/`OnDialogResponse`, настройки в `localStorage`.
- Основной вариант — Lua/MoonLoader: `sampRegisterChatCommand`, `sampAddChatMessage`, INI-конфиг, рамка через `renderDrawBox`/`renderDrawLine`; в память не пишет, CSS худа не трогает.
- Опциональный CEF-модуль меняет реальные CSS-селекторы `#app .hud-radmir-radar__map` и перехватывает `/radar` в `window.__configfunCommands`.
- Геометрия рамки повторяет `vh` из `original.js`: round 22×22, square 21.9×20.9, rect 26.3×16.9, oval 26.3×16.9 + `left: 10.3vh`.
- Автор в скриптах — `lastdance`.

## Заметки

- Структура: `moonloader\radar_hud.lua`, модули в `moonloader\lib\radar_hud\`, конфиг `moonloader\config\radar_hud.ini`.
- `podklyuchitKomanduChata` игнорирует повторную регистрацию и передаёт обработчику всю строку команды — CEF-модуль подменяет `handler` в `__configfunCommands` и отрезает команду.
- `getWorkingDirectory()` в MoonLoader — папка `moonloader`; пользовательские модули ищутся в `moonloader\lib`.
- Проверка: `node --check` для JS, `luaparse` для Lua, fengari-тест `config`/`radar`/`util`.

## ASI-версия (2026-11-29)

- Готовый проект: `C:\Users\rodio\OneDrive\Рабочий стол\мой подгруз` (`RadarHUD.asi`, `src\`, `RadarHUD.ini`, `README.md`, `SOURCE.md`, `build.bat`, `test.bat`).
- Референсный ASI `builder\templates\asi\hud_loader.cpp` — только загрузчик CEF-пакета (ChaCha20/SHA-256, HWID); хуков `CHud::Draw`/Render2D/imgui в нём нет, HUD рисуется CEF/JS.
- Поэтому нативный ASI рисует оверлей через vtable-хук `IDirect3DDevice9::Present` (слот 17), `Reset` (16), `EndScene` (42); CEF-худ не трогается.
- Команды — через `CInput::AddCommand` (RVA 0x69000), уведомления — `CChat::AddMessage` (RVA 0x679F0) без SAMPFUNCS. Цвет в `AddMessage` — `0xRRGGBBAA` (внутри `>> 8 | 0xFF000000`).
- SAMPFUNCS `.lib` MSVC-only и не линкуется с MinGW; сборка идёт i686 MinGW из `SendyTools\vendor\mingw32\bin`.
- Локальный `samp.dll` 0.3.7-R3: `RefChat` 0x26E8C8, `RefCInput` 0x26E8CC.
- Проверено: PE32-i386, загрузка 32-битным процессом, smoke-тест кодировок/палитры/INI (`test.bat`). В игре не тестировалось.
