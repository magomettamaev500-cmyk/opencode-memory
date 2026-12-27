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

## 2026-12-08: polling вместо Proxy, установка как hud.asi

- Фактически клиент грузит `hud.asi` из корня, а не `Lastdance.asi`. Старый
  `hud.asi` в игре был 6 302 720 байт (SHA256 `70549269920245e4…`), это не
  последняя сборка. Новый фикс установлен именно как
  `C:\Program Files (x86)\RADMIR Games\RADMIR CRMP\hud.asi`.
- Текущий `hud.asi`: 6 307 840 байт, SHA256
  `c03669408f26c57efc4a44532e44a4a80febb8f50dd07cbbb1f772a786db9671`.
- Главный фикс краша: убраны подмены `hud.info` / `hud.speedometer` /
  `hud.speedometer.params` на клонированные `Proxy`. Это было не только в
  `original.js`, но и в `bundle/speedometers.js` (`bridgeHud`) — старый мост
  кастомного спидометра. Теперь `original.js` и `speedometers.js` раз в 100 мс
  читают оригинальные объекты игры и кормят HUD через `onChangeInfo`.
- Method-обёртки (`openInfo`, `hideInfo`, `setServer`, `setBonus`,
  `showTachometer`, `hideTachometer`, `setTurnLightStatus`) всегда вызывают
  оригинальный метод. Добавлен кэш неизменившихся значений (`_lastInfo`), чтобы
  не переписывать DOM и не пересоздавать base64 `<img src>` каждый кадр.
- `core.DEFAULT_ASI_NAME = "hud.asi"`; `assets_dir()` в source-режиме берёт
  корневые `assets/`, `default_output_dir()` пишет в корневой `output/`.
  `builder.py --build` теперь реально собирает `output/hud.asi` (раньше флага
  `--build` не было).
- `LastdanceBuilder.exe` пересобран: 23 294 142 байт, SHA256
  `addcc69925e723e4f41c0f7239d529c9e5aa654944fe582cd9c5262385a290b8`.
  PyInstaller теперь вшивает корневые `assets/` (не старые
  `lastdance_builder/assets`).
- Дистрибутив `C:\Users\rodio\OneDrive\Рабочий стол\подгруз` очищен от
  исходников: только `LastdanceBuilder.exe`, `hud.asi`, `install_hud.bat`,
  `uninstall_hud.bat`, `README.md`, `assets/{icons,logo,weapon,auth}`.
  `LastdanceBuilder.exe --build` в этой папке проверен: даёт тот же `hud.asi`.
- `install_hud.bat` ставит `hud.asi`, бэкапит прежний в
  `backup\hud.asi.bak`, удаляет только мои старые `Lastdance.asi`,
  `Loader.asi`, `uiresources/hud`; чужие `.asi` не трогает.
- В игре ещё не проверено: исчез ли краш через 1–2 минуты, скины, `/logo`,
  `/radar`. Crash-логи до фикса: `gta_sa.exe` падал в `nvwgf2um.dll`,
  `drvstore.dll`, `unknown` (`c0000005`, `c0000409`, `c00001a5`);
  `cohtml_default.log` содержал 204 одинаковых assertion
  `Can't use data-bind API when document is not yet created!`.

## 2026-12-10: шифрование PNG и защита ассетов

- В `core.py` добавлена per-build защита изображений: случайный 24-байтный
  мастер-ключ, nonce на картинку, RC4-поток, собственная азбука base64,
  токены `@@LDA:<id>@@` вместо `data:image`.
- `assets/{icons,logo,weapon,auth}` шифруются; встроенные значения
  `window.konfigHud`, иконки уведомлений и auth/dialog-фон тоже.
- Runtime-загрузчик расшифровывает токены в память и отдаёт `<img>` через
  `Blob`/`URL.createObjectURL`; для CSS auth/dialog используются переменные
  `--ld-auth-bg` / `--ld-dialog-bg` с data URI (совместимость с CEF CSS).
  Если Blob не сработал, есть error-fallback на data URI.
- `original.js`: добавлен плейсхолдер `/* ------- PROTECTED_ASSETS ------- */`
  после `window.keshResursovHud`; `core.py` подставляет загрузчик.
- `protection=False` оставлен как диагностический режим без шифрования.
- Итоговый корневой `output/hud.asi`: **5 583 360 байт**, SHA256
  `D21B52FE2DBE7657EAC190ACADA2C4342499A7A62C6E208FAB05BE4C88508643`;
  `build/hud.js` 4 487 864 байт. Установлен в игру вместо прежнего
  5 554 176; бэкапы: `backup/hud.asi.before-protection.asi` и
  `backup/hud.asi.game.before-protection.asi` (5 554 176).
- `HUD_PNG_Extractor` на финальной ASI: категории `icons`, `logo`, `weapon`,
  `auth` пусты; в `other` только 4 встроенных PNG (спидометр/диалоги) и SVG.
- Browser-мок: 20 Blob-изображений, 0 broken, HUD/спидометр/поворотник/деньги/
  HP/патроны работают, JS-ошибок нет; переключение builtin ↔ `speedometr2`
  проверено.
- `LastdanceBuilder.exe` пересобран: **22 752 691 байт**, SHA256
  `9C8D55927E082663840F9B06CEC660E0BCCF8C65FC76FDA61DDC8A71ABE9B4F2`.
  Добавлен `os._exit` для CLI (`--build/--selftest/--pack`), чтобы
  PyInstaller-onefile не оставлял висящие процессы; `--build` проверен,
  ExitCode 0.
- Дистрибутив `C:\Users\rodio\OneDrive\Рабочий стол\подгруз` обновлён из
  **своих** `assets` (они отличаются от корневых): `hud.asi` **6 337 024
  байт**, SHA256 `00C7CAE4BE7869FFAE7D0D4A7F149D269B1B10FEF6348E5E330A0A08C90FFD8C`;
  старый ASI 6 307 840 сохранён в
  `backup/hud.asi.dist.before-protection.asi`. В дистрибутиве только exe,
  `hud.asi`, `assets`, bat-файлы и README; `build/` и `output/` удалены.
- README (корневой и `lastdance_builder/README.md`) обновлены: защита,
  `hud.asi`, запрет раздавать `assets`, ограничения (дамп памяти).
- Не проверено в реальной игре: 1–2 минуты без краша, скины, `/logo 20 6`,
  `/radar`, поддержка Blob/CSP в CEF и поведение RADMIR Launcher (может
  заменить `hud.asi`). Полностью защитить от дампа памяти нельзя.

## 2026-12-12: вкладки Lastdance / SA-MP в одном сборщике

- `builder.py` переделан на `ttk.Notebook`: «Lastdance HUD» (старые
  icons/logo/weapon/auth) и «SA-MP HUD» (icons/logo/weapon/capture/speedometer/
  auth + style.css). Общие: лог, действия, статус; кнопка сборки маршрутизирует
  по активной вкладке.
- SA-MP по умолчанию собирает тоже `hud.asi` (один HUD в корне игры), не
  `hud_samp.asi`. CLI-диагностика: `--build-samp` → `output/hud_samp.asi`.
- Gating через `window.__LASTDANCE_SAMP__`: `buildSampHtml()`, CSS-секция
  `.OLD-RADMIR-hud.samp-hud`, `mountSampRadar()` (радар-диск из
  `konfigHud.icons.radar`). Lastdance-разметка не переписывается.
- Спидометр SA-MP — `speedometr4` (`.sp-samp`), main/secondary SVG из
  `konfigHud.speedometer`; в меню только для SA-MP сборки.
- `captureold.txt` включается для SA-MP; `core.replace_capture_assets()`
  подменяет my/enemyies/timer на выбранные картинки (9 вхождений).
- `assets_dir()` во frozen-режиме досыпает только отсутствующие группы из
  `_MEIPASS/assets` (например `samp`), не перезаписывая пользовательские.
- Дистрибутив: exe 23 210 452 байт SHA256 `442FAF4F…`, hud.asi 5 599 744
  байт SHA256 `5CA2D8C9…`, `assets/samp`, README. Установка в игру не сделана:
  файл был занят запущенной игрой.

## 2026-12-13: SA-MP HUD переделан под референс RADMIR

- Референс пользователя: `%TEMP%\opencode\uploads\8fce9905-...\image.png`
  (1920x1080). Сохранённые замеры: `%TEMP%\opencode\ref_metrics.py`,
  `ref_speedo_px.py`, `ref_colors2.py`, `ref_colors3.py`; кропы `crop_*.png`.
- Верх-право: логотип текстом `RADMIR` + `02` (число обновляет `setServer`),
  картинка `logo/*` скрыта `display:none !important`; подпись `RolePlay`
  оранжевая `#e0834c`, заходит под надпись.
- Кулак = `weapon/0.png` (SAMP weapon id 0), тёмная панель вокруг убрана:
  иконка 12.1x11.7vh с drop-shadow, как в референсе.
- Полосы 15.6x1.1vh, рамка 15.6x1.48vh: сверху оранжевая `#f98231` = armour,
  снизу красная `#ae1e23` = health; иконки/цифры/кружки скрыты.
- Деньги 4.55vh, цвет `#35652b`, чёрная обводка 8 направлений + экструзия;
  `$` добавляет CSS `::before` (в `formatMoney` символа нет), точки остаются.
- hunger/breath/freeze скрыты `!important` (элементы живы для апдейтера),
  звёзды розыска видны только при wanted>0.
- Часы `samp-clock` (GothamPro Black 2.4vh, `#d9d9d9`) в корне HUD:
  left 10.9vh, width 27vh, bottom 2.9vh; тик раз в секунду `mountSampClock()`.
  Док в `#app .hud-radmir-radar` убран — риск `overflow:hidden`.
- Спидометр `.sp-samp` (speedometr4): панель 29.2x9.5vh (bg rgba(16,15,14,.6),
  радиус .8vh, чёрное кольцо + серый блик) + два бокса 3.7vh (одометр ~flex,
  иконки 11.6vh). Скорость BankGothic 4.4vh `#c9c9c9`, `padStart(3,'0')`.
  Топливо/состояние — две полосы в ряд, значения внутри полос, штриховка
  `repeating-linear-gradient` (зелёная/коричневая). 4 SVG-иконки
  (lights/doors/rem/temp) получают `paramsEls` 0..3 и класс
  `speedometr-knopka-vkl` от `setParam`.
- Контракт апдейтера сохранён: `.OLD-RADMIR-dengi span`,
  `.OLD-RADMIR-pokaz.health/.armour/.hunger/.breath` з `.OLD-RADMIR-zapoln`,
  `.OLD-RADMIR-rozysk-ryad img` (6), `.OLD-RADMIR-oruzhie-kart`,
  `.OLD-RADMIR-patrony span` (2), `.OLD-RADMIR-logo > img`,
  `.OLD-RADMIR-bonus`, `.samp-logo-num`.
- Превью без игры: `%TEMP%\opencode\gen_preview.py` — node извлекает
  `buildSampHtml`/`buildHtml` из bundle, CSS из `rawHudCss` + `style.css` +
  `captureold.txt` через `core.replace_capture_assets/embed_fonts`, пишет
  `samp_preview.html`; скриншот в in-app браузере (1000x700), сравнение
  пропорций с референсом (vh-метрики совпадают).
- Сборка: `python builder.py --build-samp` → `output/hud_samp.asi`
  (4 525 056 байт), скопировано в `output/hud.asi` и `подгруз/hud.asi`;
  `node --check build/hud_samp.js` — OK. В игре не проверено: нужен
  `install_hud.bat` при закрытой игре/лаунчере.
- Мелочь: `Set-Content` в PowerShell добавляет BOM в `speedometers.js`;
  после правок байты чистить (BOM в середине ассемблированного JS ломает парс).

- Важно: `bundle/original.js` и `bundle/speedometers.js` вшиваются в EXE
  (`pyinstaller --add-data bundle;bundle`), поэтому после правок bundle
  обязательно пересобирать `build_exe.bat`. GUI-сборка из исходников и EXE
  дают разный результат, пока EXE не пересобран.
- `LastdanceBuilder.exe` пересобран с новым SA-MP HUD: **29 150 690 байт**,
  SHA256 `484A99FCF11CAE647850B7483E619D7B269AD6BCD1B00338E55E0DA9BB448C2A`,
  лежит в корне проекта и в `подгруз\LastdanceBuilder.exe`.
  Проверка: `LastdanceBuilder.exe --build-samp` из корня проекта пересобрал
  `output/hud_samp.asi` (4 525 056 байт), в `build/hud_samp.js` есть
  `samp-logo-name`, `sp-samp-main`, `samp-clock` — значит EXE несёт новый bundle.

## 2026-12-13 (продолжение): Lastdance HUD по референсу «asi подгруз» + фикс оружия

- Референс-скрипт взят из `C:\Users\rodio\OneDrive\Рабочий стол\аси подгруз\HUDBUILDER\HUD BUILDER.exe`
  (фрагмент `initializeMainHudSystem`, очищен в
  `C:\Users\rodio\AppData\Local\Temp\opencode\ref_hud_clean.txt`).
  В нём CSS-классы `.Old-Fixed-*`, но структура родов совпадает с нашими
  `.OLD-RADMIR-*` (HudTop≈verh, Main≈osnova, Weapon≈oruzhie, Params≈pokaz*,
  Ammo≈patroni, HudBottom≈niz).
- Приведены к референсу значения в `bundle/original.js` (Maincss):
  `.OLD-RADMIR-verh`: right 1.4vw, top 3.4vh;
  `.OLD-RADMIR-logo > img`: 20.52vh x 6.2vh;
  `.OLD-RADMIR-osnova`: margin-right 3.46vh;
  `.OLD-RADMIR-oruzhie`: margin-left -0.93vh, margin-right 0.46vh (убран margin-top -2.8vh), display flex/justify-content flex-end;
  `.OLD-RADMIR-oruzhie-fon`: right -1.4vh, top -1.6vh;
  `.OLD-RADMIR-oruzhie-kart`: width 40vh, height 17.6vh (убраны position/right/top);
  `.OLD-RADMIR-patrony`: bottom 5.6vh, right 6vh;
  полосы: width 9.4vh; `.OLD-RADMIR-pokaz.health` margin-left 1.89vh;
  `.OLD-RADMIR-pokaz.hunger` margin-left -0.25vh.
- Фикс «оружие на HUD не прокручивает»: `weapon` исключён из dedupe
  `_lastInfo` в `onInfoChange` (теперь каждый `weapon`-событие обрабатывается),
  а `d.weaponEl.icon.src` выставляется только при реальном изменении
  (проверка `getAttribute('src') !== cfg.weapon[t]`), чтобы не перезагружать
  картинку каждый тик poll (100 мс).
- Пересобрано: `python builder.py --build` → `output/hud.asi` (11 870 208 байт),
  скопировано в `подгруз\hud.asi`.
- `LastdanceBuilder.exe` пересобран (bundle вшивается): **29 151 670 байт**,
  SHA256 `018EBAD10BF0BF0F1BECC93F08ED69FB9729F0F34341EE12F572CE9264A4E610`,
  обновлён в корне проекта и в `подгруз\LastdanceBuilder.exe`.
- Проверено: `node --check build/hud.js` без ошибок.

## 2026-12-13 (продолжение): Lastdance HUD по референсу «asi подгруз» + фикс оружия

- Референс-скрипт взят из `C:\Users\rodio\OneDrive\Рабочий стол\аси подгруз\HUDBUILDER\HUD BUILDER.exe`
  (фрагмент `initializeMainHudSystem`, очищен в
  `C:\Users\rodio\AppData\Local\Temp\opencode\ref_hud_clean.txt`).
  В нём CSS-классы `.Old-Fixed-*`, но структура родов совпадает с нашими
  `.OLD-RADMIR-*` (HudTop≈verh, Main≈osnova, Weapon≈oruzhie, Params≈pokaz*,
  Ammo≈patroni, HudBottom≈niz).
- Приведены к референсу значения в `bundle/original.js` (Maincss):
  `.OLD-RADMIR-verh`: right 1.4vw, top 3.4vh;
  `.OLD-RADMIR-logo > img`: 20.52vh x 6.2vh;
  `.OLD-RADMIR-osnova`: margin-right 3.46vh;
  `.OLD-RADMIR-oruzhie`: margin-left -0.93vh, margin-right 0.46vh (убран margin-top -2.8vh), display flex/justify-content flex-end;
  `.OLD-RADMIR-oruzhie-fon`: right -1.4vh, top -1.6vh;
  `.OLD-RADMIR-oruzhie-kart`: width 40vh, height 17.6vh (убраны position/right/top);
  `.OLD-RADMIR-patrony`: bottom 5.6vh, right 6vh;
  полосы: width 9.4vh; `.OLD-RADMIR-pokaz.health` margin-left 1.89vh;
  `.OLD-RADMIR-pokaz.hunger` margin-left -0.25vh.
- Фикс «оружие на HUD не прокручивает»: `weapon` исключён из dedupe
  `_lastInfo` в `onInfoChange` (теперь каждый `weapon`-событие обрабатывается),
  а `d.weaponEl.icon.src` выставляется только при реальном изменении
  (проверка `getAttribute('src') !== cfg.weapon[t]`), чтобы не перезагружать
  картинку каждый тик poll (100 мс).
- Пересобрано: `python builder.py --build` → `output/hud.asi` (11 870 208 байт),
  скопировано в `подгруз\hud.asi`.
- `LastdanceBuilder.exe` пересобран (bundle вшивается): **29 151 670 байт**,
  SHA256 `018EBAD10BF0BF0F1BECC93F08ED69FB9729F0F34341EE12F572CE9264A4E610`,
  обновлён в корне проекта и в `подгруз\LastdanceBuilder.exe`.
- Проверено: `node --check build/hud.js` без ошибок.

## 2026-12-14: радар — почему пропадал свой маяк/маркер и как починено

- Как рисует клиент: Vue-компонент `HudMap` (scope `data-v-5cdce880`) в
  `uiresources\assets\Hud.js`; структура `.hud-hassle-map` (inline 21x24vh) →
  `.map-mask` (тайлы 256px, карта 6144px) → `.markers-container` (маркеры,
  `.marker-checkpoint`) → `.player-icon` (`/images/gps/player_arrow.png`).
  Позиции маркеров/чекпоинтов клиент считает сам, поэтому любая правка размеров
  контейнера радара их смещает и обрезает.
- Что ломало (обе правки — наследие SA-MP-этапа, но были активны глобально):
  1. статика `#app .hud-radmir-radar__map { 26.3x16.9vh; overflow:hidden;
     border-radius:100% }` и `#app .hud-hassle-map { 32x32vh !important }` —
     карта 32vh клипалась окном ~21.9x20.9, дальние маркеры и свой «маяк»
     уезжали/пропадали;
  2. `initRadarModule()` вызывал `applyRadar()` на старте (`currentType='square'`)
     и подменял размеры `__map` на 21.9x20.9 поверх статики.
- Решение: вся геометрия радара теперь под `html.lastdance-samp`; класс ставится
  в bundle сразу после `window.__LASTDANCE_SAMP__`. Модуль `/radar` и его пункт
  в `/lastdance` живут только в SA-MP сборке (`if (!window.__LASTDANCE_SAMP__)
  return;`). В Lastdance радар полностью штатный.
- Убрано нерабочее `.hud-hassle-map .map-mask { display:none }`: оно всё равно
  проигрывало по специфичности правилу клиента
  `.hud-hassle-map .map-mask[data-v-5cdce880]`.
- Эталон клиента (Hud.css): `.hud-radmir-radar` 25.93vh, left 6.58vh,
  bottom 4.68vh; `__radar` 21.3vh; `__map` без размеров; маркеры и
  `.player-icon` — z-index 99.
- Микро-оптимизации против лагов: poll `interface('Hud')` при скрытом HUD —
  раз в ~500 мс вместо 100 мс; убран `setInterval` из `/set_hud`, который 20 с
  переписывал `<style>` каждую секунду (полный style recalc).
- Оружие: `src` иконки = `cfg.weapon[t]`, если пусто — `/images/hud/<id>.png`
  (штатные иконки клиента), чтобы слот не залипал на прошлом оружии.
- Сборки: `build/hud.js` 4 837 751 (Lastdance), `build/hud_samp.js` 3 439 595;
  `output/hud.asi` 5 933 056, `output/hud_samp.asi` 4 535 296; `node --check` ок.
  `LastdanceBuilder.exe` 24 728 663; `подгруз`: hud.asi 14.12 17:38,
  exe 14.12 17:39.
- Установка в клиент не сделана: `gta_sa.exe` был запущен, в
  `C:\Program Files (x86)\RADMIR Games\RADMIR CRMP\hud.asi` лежала сборка
  5 929 984 (14.12 11:33).

### 2026-12-14 (прод.): «сжимает значки зелёной зоны»

- Симптом: баннер «Безопасная зона / Вы находитесь в безопасной зоне» — слева
  раздавленный в узкую полоску значок, текст дублируется.
- Причина: `.OLD-RADMIR-green-zone__image` в bundle задавал жёстко
  `width:3.6vh; height:4.5vh` (пропорции 0.8), а в сборку идёт
  `! основной подгруз\assets\icons\zone.png` = **301x52** (готовый баннер,
  5.79:1) — картинку плющило по горизонтали ~7x. HTML-текст в разметке
  дублировал то, что уже нарисовано на баннере.
- В эталоне (`эпелепсия сурс\icons\zone.png`, HUDBUILDER `icons\zone.png`) лежит
  маленький щит 43x55 / 35x45 — под него CSS 3.6x4.5vh и был рассчитан.
- Фикс: `width:auto; height:4.5vh` + модуль `initGreenZoneFitModule`:
  по `naturalWidth/naturalHeight` ставит класс `__image_banner` при ratio>2.5,
  а CSS `.OLD-RADMIR-green-zone__image_banner + .OLD-RADMIR-green-zone__text`
  прячет HTML-дубль. Скан вызывается из `bossHud.Hud.mount()`
  (`window.__ldFitGreenZone`) + fallback `podozdat` (10 c) + `load`-событие;
  HUD монтируется после логина, одного podozdat мало.
- Заодно удалён мёртвый custom safe-zone модуль (был с 04.12): он каждую
  секунду перезаписывал `innerHTML` штатного бейджа радара
  `.hud-radmir-radar__safe-zone` и оставлял пустую плашку, плюс подмешивал
  `padding/left/transform` к официальному бейджу. `window.forceSafeZoneUpdate`
  остался no-op. Официальный бейдж (`Hud.js`: `IconSafeZone` + «Вы в
  безопасности») теперь рисуется клиентом как есть.
- Замечено, но не тронуто (нужно решение пользователя): логотип сервера
  `logo/*.png` = 405x165 (2.45), а бокс `.OLD-RADMIR-logo > img` =
  20.52x6.2vh (3.31) — растянут по горизонтали ~35%.
- Сборки: `build/hud.js` 4 836 834, `build/hud_samp.js` 3 438 678,
  `output/hud.asi` 5 932 544 (SHA256 40547965...), `output/hud_samp.asi`
  4 534 272, exe 24 727 357; разложено в `подгруз`.
  В установленном клиенте оставалась сборка 5 933 056 (14.12 17:38).

### 2026-12-14 (прод.): /radar возвращён в Lastdance — безопасная реализация

- Просьба пользователя: «верни команду /radar». Раньше модуль был выключен в
  Lastdance (`if (!window.__LASTDANCE_SAMP__) return;`), т.к. он менял
  `width/height/overflow` у `.hud-radmir-radar__map` и `.hud-hassle-map`, а
  клиент считает маркеры в своей сетке (21x24vh / 6144px) → маркеры уезжали.
- Новая реализация (в обеих сборках): размеры радара НЕ меняются вообще.
  - форма: `#app .hud-hassle-map .map-mask { border-radius }` — id-селектор
    (1,2,0) перебивает штатный `.hud-hassle-map .map-mask[data-v-5cdce880]`
    (0,3,0); меняется только форма клипа тайлов, layout не трогается;
  - «прямоугольный»/«овальный» — `transform: scale()` на `.hud-radmir-radar`
    с `transform-origin: left bottom`: карта, маркеры и стрелка игрока
    масштабируются вместе и остаются выровненными;
  - обводка — `box-shadow: inset 0 0 0 0.60vh <color>` на `.map-mask` (не
    влияет на layout, не режет маркеры).
- Выбор сохраняется в `localStorage['lastdance.radar'] = {type, color}` и
  применяется на старте; по умолчанию `round` (штатный вид).
- `/radar` снова в списке команд `/lastdance` (условный splice убран).

### 2026-12-14 (коррекция): /radar — формы реально меняются

- Предыдущая «безопасная» реализация (только border-radius маски / scale)
  визуально почти не меняла радар — пользователь пожаловался «радары не те
  ставатся». Итоговая рабочая версия меняет именно окно радара
  `#app .hud-radmir-radar__map` (width/height/border-radius/overflow/border),
  как в исходном рабочем HUD.
- ` .hud-hassle-map` (inline 21x24vh, сетка маркеров клиента) НЕ трогаем.
  `.map-mask` ставим в `border-radius:0`, чтобы она не обрезала углы
  прямоугольных режимов (само окно `__map` уже клипает).
- Режимы: Квадратный 21.9x20.9vh r2vh, Круглый 22x22vh 100%, Прямоугольный
  26.3x16.9vh r2vh, Овальный 26.3x16.9vh 100%, Штатный = без геометрии.
  Внутренний `samp` (дефолт для SA-MP при отсутствии сохранённого выбора) =
  тот же овал, но без resize `.hud-hassle-map`.
- По умолчанию: Lastdance → `default` (штатный), SA-MP → `samp` (овал);
  сохранённый выбор пользователя (`localStorage['lastdance.radar']`) приоритетнее.
- Доп. фиксы в том же проходе: логотипу `object-fit: contain` (405x165 в боксе
  20.52x6.2vh растягивался); иконка оружия при weaponId<=0 берёт fallback
  `/images/hud/0.png`, чтобы не залипал прошлый ствол.

### 2026-12-15 (итог): радар — исходный модуль

- Рабочая сборка снова на исходном /radar: currentType='square',
  
adarColor='#F000', геометрия через #app .hud-radmir-radar__map
  (21.9x20.9 / 22x22 / 26.3x16.9 / овал + .hud-hassle-map 32vh),
  base CSS радара глобальный (не samp-скоуп).
- Отменены: safe-реализация (маска+scale), localStorage lastdance.radar,
  object-fit: contain у логотипа, fallbackId иконки оружия.
- Держим в сборке: /set_hud (new/old), фикс зелёной зоны (width:auto +
  __image_banner), hiddenTick.

- 2026-12-17: фикс прокрутки оружия (dedupe + $watch hud.info.weapon + пул img-слоёв с lazy preload), фикс смены шрифта чата при `/mn` (убран body font override из speedometer styles, добавлен lastdance-chat-font lock), `/set_hud` вид 1 позиция `right:0.85vw; top:4.85vh` по референсу 13.12, дефолт радара — тонкая чёрная обводка `0.15vh solid #000000` (цвет из меню = 0.60vh). Сборка CR+SAMP+EXE, дист обновлён в `подгруз`.

- 2026-12-17 (2): pos1 HUD = `right:0.85vw; top:4.9vh` по референсу (HUDBUILDER 1.4/3.4 был от Old-Fixed шаблона); обводка радара внешняя `box-shadow` (не inset).
- 2026-12-18: pos1 HUD: `top:3.95vh`, `.OLD-RADMIR-logo margin-bottom:4.3vh`, лого img `27.5vh x 5.85vh; margin-right:-4.35vh` (из-за прозрачных полей в logo/*.png; initLogoModule defaults 27.5/5.85). Проверено preview: лого 1664..1860 y47..98 (реф 1658..1860 y47..97), статы совпадают. Тонкая чёрная обводка радара — внешний `box-shadow` 0.15vh.
- 2026-12-18 (2): откат растяжки лого: `.OLD-RADMIR-verh top:4.05vh`, `.OLD-RADMIR-logo margin-bottom:1.69vh`, лого img `20.52vh x 8.36vh` (нативный аспект 405:165) `margin-right:0.50vh`, defaults initLogoModule 20.52/8.36. Лого x1680..1859 y47..131, статы 1:1 с референсом. Лимита FPS в HUD нет (180 на скрине — телеметрия ModernCore, MaxFps=300 в ini).
- 2026-12-18 (3): стиль 1 `/set_hud` раскладка как в `hud_image_0000.js` (Old-Fixed): `verh right:1.4vw top:3.4vh`, лого дефолт 20×6 (`initLogoModule` 20/6), CSS `.OLD-RADMIR-logo > img` 20.52×6.20vh margin-right 2vh, `.OLD-RADMIR-logo margin-bottom:3.57vh` (компенсация flex + 20×6), `osnova align-items:center`, `.OLD-RADMIR-oruzhie` margins -.93vh/.46vh без top, `oruzhie-kart height:17.6vh right/top 0`, `oruzhie-fon` natural right -1.4/top -1.6, `patrony` 5.6/6vh gap3.4. Пересобрано и скопировано в `подгруз`.
- 2026-12-26: зелёная зона из `hud_image_0000.js` (safe-zone + `Old-Fixed-ZZ`/хуки `showGreenZoneTab/hideGreenZoneTab`), 4-й стиль в `/set_hud` (`STYLE4_CSS`), `/set_hud` в `/lastdance`; старый `.OLD-RADMIR-green-zone` удалён. Фризы: `MutationObserver` на `document.body` из шаблона заменён на polling 1 с + `safeZoneReady()` (без пересборки при наличии DOM), иконка `zone2.png` вшита base64 вместо `postimg.cc`; оружие не трогали. Сборка 26.12: hud.js 4 505 055 Б, hud.asi 5 600 768 Б, EXE 23 037 506 Б.
- 2026-12-27: runtime-разгрузка HUD (по образцу `prototype.js`): `core.py` выносит тяжёлый `window.konfigHud` (data URI) и `hudCss` в runtime-config (`build/<name>.config.js`), основной `build/<name>.js` (mods) — лёгкий stub + ссылка на `window.__epHudConfig.hudCss/__shablonFonaHud`. `build_inject_pack` кладёт config в `uiresources/hud/image.js`, код в `mods.js` (Loader.asi грузит image.js до mods.js). `build_asi` пакует `*.combined.js` (config+slim). Добавлен `bundle/hud.css` (источник CSS); из `bundle/original.js` убран инлайн `rawHudCss`. Контракт `KONFIG_HUD_PATTERN` сохранён. Проверка: `node --check` original.js (с подстановкой плейсхолдеров), hud.js/config/combined и inject-pack OK; размеры: slim 331 KB, config 8.7 MB, combined 9.0 MB. Оружие/интервалы не менялись.
