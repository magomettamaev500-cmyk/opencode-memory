# Lastdance HUD Builder — конструктор HUD → самодостаточный .asi

- Путь: `C:\Users\rodio\OneDrive\Рабочий стол\подгруз ии` (папка «подгруз ии» — Output, референса там не было).
- Референсы: `мой подгруз\src\rh_*.cpp` (D3D9 vtable-хук, SA-MP AddCommand, лог), `source` (CEF/JS-сборщик), `сборки\подгроуз\Создание` (HUD BUILDER, ассеты).
- Доп. референсы от пользователя (2026-12-02): `C:\Users\rodio\OneDrive\Рабочий стол\эпелепсия сурс` (CEF/JS builder, PNG→base64 `window.konfigHud`, `window.podklyuchitKomanduChata`); `C:\Users\rodio\OneDrive\Рабочий стол\подгруз аси` (лучший подгруз; `ASI BUILDER\ASICPP.exe` Nuitka→.asi с вшитым JS + `HUDBUILDER\HUD BUILDER.exe`); `C:\Users\rodio\OneDrive\Рабочий стол\ScriptLoader` (`asi\ScriptLoader.asi` + `ScriptLoaderData1/2.exe`, `.slpkg`, `ScriptLoader.data`; hud_image_0000.js + hud_image_0000.asi).
- ВАЖНО (архитектурный вывод): RADMIR HUD = CEF-оверлей + JS-загрузчик, не чистый D3D9-оверлей. Наша текущая реализация = самодостаточный D3D9-overlay ASI с вшитыми PNG; она НЕ протестирована в игре. Настоящий рабочий путь для Radmir — loader-compatible ASI/JS (`window.podklyuchitKomanduChata`, `__configfunCommands`, `window.konfigHud`) или ASICPP-пакованный ASI. Требует решения пользователя/проверки в игре.
- Стек: Python 3.13 + tkinter + PyInstaller → `RADMIR_HUD_BUILDER.exe`; движок — C++ i686 MinGW (`C:\Users\rodio\SendyTools\vendor\mingw32\bin`).

## Решение по архитектуре (важно)

- Сам ASI не компилируется при каждом Build: есть один `engine/hud_template.asi` (полноценный HUD-движок), а Builder дописывает к нему payload и фикер. Так GetModuleFileName + footer дают самодостаточный .asi без внешних PNG/JSON. Разные HUD = разные копии шаблона с разным payload.
- Формат: `RHP1 + version + config_len + count + JSON + [name/data]*`, footer 16-byte magic `RADMIR-HUDv1\0\0\0\0` + `off,size,crc32,version` = 32 байта. C++ и Python CRC32 обязаны совпадать.
- Важно: count в заголовке payload читается ДО config (иначе парсер спотыкается).
- MinGW-сборка обязательно с `-static`, иначе .asi/exe требуют `libwinpthread-1.dll` → 0xC000007B при запуске.

## Проверенные адреса GTA SA 1.0 US (источник: DK22Pac/plugin-sdk master)

- `CWorld::Players` 0xB7CD98; PlayerInfo +0x0 ped, +0xB8 money, +0xB0 vehicle.
- CPed: health +0x540, armour +0x548, weapons +0x5A0 (CWeapon 0x1C), slot +0x718, PlayerData +0x480; CWanted level +0x2C.
- CPhysical::m_vecMoveSpeed +0x44 (speed km/h). HWND 0xC97C1C, пауза 0xB7CB49 — из previous ASI.
- SA-MP RVA/сигнатуры — из `мой подгруз\src\rh_samp.cpp` (0.3.7-R1/R2/R3/R5, 0.3.DL).

## Состояние на 2026-12-03: переход на Lastdance / ASICPP

- Текущий результат: `C:\Users\rodio\OneDrive\Рабочий стол\подгруз ии` — `Lastdance.asi`, `LastdanceBuilder.exe`, `assets\`, `output\`, `README.md`, `lastdance_builder\`.
- `Lastdance.asi`: 10 149 376 байт, PE32-i386. SHA256 `033C2B266A8FD6EE5B32CF546448D72F89D693905F768AD926ADD8794DECC234`. В игре не проверялся.
- Важный фикс: `DIALOG_MAINCSS_NEW/OLD` и `DIALOG_DEFAULT` в `original.js` — JS-плейсхолдеры внутри object literal. Их обязательно заменять даже при выключенных кастомных диалогах, иначе `SyntaxError` и HUD не грузится. `core.py` теперь делает это всегда + проверяет отсутствие маркеров; перед ASICPP опционально запускается `node --check`.
- Установка: пользователь кидает только `.asi` в корень клиента, без `install_hud.bat`. Фактически HUD грузится как `fix_hud.asi` (наблюдалось 2026-12-04, 10 091 008 байт — его собственная сборка), а не только `hud.asi`. Вариант `modloader\hud_loader` не грузится: `std-asi` → `errcode: 0x45A`. В корне не должно быть двух HUD-`.asi` одновременно.
- RADMIR Launcher при запуске игры может восстановить штатный `hud.asi` (наблюдалось 2026-12-03: наш файл заменён на 6 391 808 байт). `fix_hud.asi` лаунчер не трогает. Обход: закрыть игру и лаунчер, положить `.asi` в корень, запускать `samp.exe` напрямую.
- Шрифты: 10 GothamPro TTF лежат в `bundle\fonts`. `core.embed_fonts()` по-прежнему подставляет `data:font/ttf;base64` как fallback, но основной источник — HTTPS-ссылки `raw.githubusercontent.com/Fonts-Limit/Fonts/refs/heads/main/gothampro_*.ttf` (ровно как в рабочем `подгруз аси`). Причина: data-only в сборке 2026-12-04 в игре не применился (похоже на CSP/старый CEF), а HTTPS-вариант референса работает. В `@font-face` добавлен алиас `GothamPro` → `gothampro.ttf` (в исходнике не было семейства с таким именем, а CSS использовал `font-family: GothamPro`).
- `LastdanceBuilder.exe`: 25 042 508 байт (SHA256 `93F12A1F6D7FF2661A2BDB2163D35F205386B70E57CB60CA47F439D3D1E8AA13`), tkinter + PyInstaller, собран через `lastdance_builder\build_exe.bat`; внутри архива проверены `bundle\fonts\*`; `--selftest` проходит.
- Фризы (2026-12-04): причина — `MutationObserver` на `#app` в модуле `/logo` вызывал `applyLogoSize()` на каждое изменение DOM (скорость, деньги, чат). `applyLogoSize` каждый раз удалял/создавал `<style>` и делал `querySelectorAll` по логотипам → постоянный пересчёт стилей всего документа. Убраны observer, `startObserver` и inline-цикл; `applyLogoSize` идемпотентен (пересоздаёт `<style>` только при смене размера), CSS-правило применяется к будущим `<img>`. В рабочем референсе `подгруз аси` этого observer нет — баг был только в Lastdance. Дополнительно: safe-zone observer получил debounce и marker `__lastdanceSafeZone`, `scheduleHudScaleFix` больше не крутит 60 пустых тиков.
- Диалоги: модуль `/dialog` переписан 2026-12-04. `applyDialogStyle` теперь всегда удаляет прежний `<style id="lastdance-dialog-style">` до проверки `if (!css) return`, выбор пишется в `localStorage` (`lastdance.dialogStyle`), а `addDialogInQueue` оборачивается и переприменяет стиль после открытия диалога. Это чинит «Старые → Новые не применяется». В GUI «Кастомные диалоги» теперь включены по умолчанию; `--selftest` тоже собирает с `use_custom_dialogs=True`.
- Исходники: `lastdance_builder\core.py` (PNG → JS → ASICPP), `builder.py` (GUI), `bundle\original.js`, `bundle\speedometers.js`, `assets\icons|logo|weapon|auth`, `tools\ASICPP.exe`.
- Сборка: ASICPP CLI `ASICPP.exe --output out.asi script.js`; при кириллических путях вызывать напрямую через PowerShell `&`, не через `Start-Process -ArgumentList`.
- Команды в JS: `/logo`, `/radar`, `/lastdance`, `/dialog`, `/interface`, `/speedometr`; регистрация через `window.podklyuchitKomanduChata`.
- Защита: ASICPP-шаблон (VM/anti-debug) + JS-guard Lastdance (F12, Ctrl+Shift+I/J/C, Ctrl+U, контекстное меню на изображениях, маркер `__LASTDANCE_BUILD__`).
- Брендинг: все `Epilepsia`/`epilepsia` заменяются на `Lastdance`/`lastdance` на этапе сборки; help-команда по умолчанию `/lastdance`.
- Старый D3D9-вариант (`RADMIR_HUD_BUILDER.exe`, `engine/`, `builder/`, `examples/`, `projects/`, `tests/`) удалён вместе с `legacy_d3d9\` при финальной очистке; в корне остались только Lastdance-файлы.
- Итоговый `.asi` самодостаточен: в игру копируется только он; `hud.json`, `textures/`, `logo.png`, `hud_image_0000.js`, `ScriptLoader.data` не нужны.

## Историческое: D3D9-вариант (2026-12-02)

- Готово: Builder (визуальный редактор, слои, 15 типов, dynamic vars, preview resolutions, hotkeys, Build ASI), C++ движок (D3D9 Present-хук, текстуры из памяти, /logo, /radar), демо-проект, README, smoke-тесты.
- Проверено: сборка, PE32-i386, C++-парсер payload, CRC, `--selftest` в packaged exe. В игре не тестировалось.
- `{ping}` = 0 (нет надёжного источника), `Fuel` — только визуальный тип; радар — свой overlay/рамка поверх CEF-радара Radmir.
- Вывод: D3D9-путь заменён на CEF/JS + ASICPP; старые адреса GTA SA ниже сохранены только как справка.

## 2026-12-05: переход на Loader.asi + uiresources/hud

- Текущий клиент: официальный HUD-загрузчик `radmir-hudloader.asi`
  (6 142 992 байт) + `uiresources/` (index.html, assets, images). Файлов
  `hud.asi` и `oss_hud.asi` в корне нет. `modloader\hud_loader` не используется.
- Рабочий референс «чужого подгруза»:
  `C:\Users\rodio\Downloads\викенд офентер\викенд офентер` — `Loader.asi`
  (1 041 408 байт) + `uiresources/hud/{script.js,image.js,loader.js,radar.js,mods.js}`.
  `Loader.asi` инжектит пять JS в существующий UI; `mods.js` грузится последним.
- `Loader.asi` импортирует `WININET` и файловые API, но URL-строк в бинарнике
  нет; строки путей — локальные `uiresources/hud/*.js`. Совместимость с
  `radmir-hudloader.asi` 2026-09 не подтверждена.
- Новый пакет Lastdance: `lastdance_builder/bundle/inject/` (`Loader.asi`,
  `loader.js`, `script.js`, `image.js`, `radar.js`); сборка —
  `core.build_inject_pack`, CLI `LastdanceBuilder.exe --pack`, GUI-кнопка
  «СОБРАТЬ HUD-ПАКЕТ (Loader.asi)». Результат: `output/inject/`.
- `install_hud.bat` теперь: бэкап → удаление `hud.asi`/`Lastdance.asi`/
  `modloader\hud_loader\Lastdance.asi` → копирование `Loader.asi` и
  `uiresources/hud`; `radmir-hudloader.asi` не трогает. Откат —
  `uninstall_hud.bat`.
- `oldInfoCard` отключён (`LASTDANCE_ENABLE_OLD_INFO_CARD = false`): он
  подменял `App.$refs`/`openInterface` для Business/Appartament и ломал
  скины/гардероб. Safe-zone `MutationObserver` на `document.body` заменён
  polling раз в 1 с; внешний `ScriptLoader-hud/interface/style.css` убран.
- `assemble_js` при `getLoaderHudApi()` использует
  `loaderModule.addNewInterfaces.addNewHud/addNewSpeedometer`; для спидометра
  className `speedometr`, чтобы контейнер получил CSS-класс.
- Размеры `mods.js`: из исходников (`lastdance_builder/assets`, 6.08 МБ PNG) —
  9 054 992 байт; из frozen EXE (`assets/` рядом с EXE, 4.30 МБ, новее
  2026-12-04) — 6 682 592 байт. `assets_dir()` у EXE предпочитает папку рядом
  с EXE, поэтому GUI/`--pack` берут актуальные пользовательские ассеты.
- Browser-мок-тест обоих пакетов: HUD и спидометр смонтированы, stock HUD
  скрыт, money `123.456`, health `100`, speed `228`, console errors пуст.
- В реальном клиенте не проверено: краш через 1–2 мин, скины, `/logo`,
  `/radar`, выживание `Loader.asi` после RADMIR Launcher.

## 2026-12-05: откат Loader-пака -> один Lastdance.asi (актуально)

- Решение от 2026-12-05 про `Loader.asi + uiresources/hud` ОТМЕНЕНО по требованию пользователя: HUD должен быть одним `.asi` в корне игры, без полного лоадера.
- Удалены из игры `Loader.asi` и `uiresources/hud`; `radmir-hudloader.asi` не трогался.
- Собран single ASI: `output/Lastdance.asi` (7 778 304 байт), JS 6 682 862 байт, из корневых `assets/` (новее, меньше payload чем 9 MB старой сборки).
- Фиксы в `lastdance_builder/bundle/original.js`: safe-zone `MutationObserver` на body заменён на polling 1с; `oldInfoCard` выключен по умолчанию; убран внешний Font Awesome; исправлен двойной `hookInterface` в standalone-пути (guard `hooked`); безопасный `String(args[5] ?? '')`; защита от повторной установки logo-хука; команды чата матчятся по префиксу (`/logo 20 6`); убрана внешняя postimg-зависимость safe-zone.
- `install_hud.bat`/`uninstall_hud.bat`/`README.md` переписаны под установку одного `Lastdance.asi`; не трогают другие `.asi`.
- GUI/CLI Builder: кнопка/`--pack` HUD-пакета скрыты; основной путь — `--build` / "Собрать ASI".
- Не проверено в игре: краш 1-2 мин, скины, `/logo`, `/radar`, поведение защиты на реальном клиенте. Если крашит — тест с `protection=False` и бисект модулей.
