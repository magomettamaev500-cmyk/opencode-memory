# HUD PNG Extractor — PNG из .asi-худов

## Что это

- Программа: `C:\Users\rodio\OneDrive\Рабочий стол\пнг достать из худа`.
- Файлы: `HUD_PNG_Extractor.exe`, `hud_png_extractor.py`, `loader32.exe`, `README.txt`.
- Назначение: доставать PNG-картинки `icons`, `logo`, `weapon`, `auth`, `speedometer` из `.asi`-худов ASICPP, Yorenov HUD и обычных `.js/.txt`.
- GUI на tkinter; exe собран PyInstaller 6.22.3 (onefile, windowed, с `loader32.exe`).
- Поддержан CLI: `--input`, `--output`, `--process`, `--save-js`, `--other`, `--always-subfolder`, `--no-overwrite`, `--no-messagebox`.
- Поддержка TXD (RenderWare texture dictionary): A8R8G8B8, DXT1/3/5, PAL8/PAL4; палитра определяется только флагами `rasterFormat & 0x2000/0x4000`, а не `raster_type == 4` или `depth == 8`.

## Формат ASICPP

- `.asi` — PE-файл, JS лежит в ресурсе `RCDATA 101` (тип 10, имя 101, язык 1033).
- Первые 14 байт ресурса — заголовок; магия: `f6 cb cb 81 a9 8a d3 d1`.
- Остальное XOR-ится повторяющимся 8-байтным ключом `BA BE DE AD BE EF CA FE` (смещение 14).
- Ключ и смещение определяются автоматически по известным началам JS.

## Структуры HUD

- HUD BUILDER / Epilepsia: `hudResourcePaths.imageAssets` (icons), `serverLogos` (logo), `weaponIcons` (weapon).
- Lastdance / Tucha: `window.konfigHud.icons`, `.logo`, `.weapon`.
- Yorenov: `window.yorenovNewHudAssets.weapon/logo/icons/speedometer` (+ возможный `auth`).
- Auth: CSS `#app .authorization { background-image: url(data:image/...); }`.

## Защищённые Yorenov-лоадеры (Themida)

- Пример: `yorenov-sborki — копия (81)_protected.asi` (PE32, Themida/WinLicense, `.themida/.boot`, без `RCDATA 101`).
- Это GTA SA plugin/loader; standalone падает на обращении к адресу GTA SA (`0xC17054`) при инициализации.
- В распакованном образе есть JS HUD и строка с именем внешнего asset-файла `0081_images_yorenov_mods.txt`; также в дампе найден GitHub PAT (значение не сохранять/не использовать).
- PNG лежат не внутри `.asi`, а во внешнем файле `NNNN_images_yorenov_mods.txt` (`window.yorenovNewHudAssets = {...}`, `data:image/png;base64,...`).
- Для таких файлов программа: определяет имя asset-файла по строкам/имени `.asi`, ищет его рядом, при необходимости скачивает публичный `NNNN_images_yorenov_mods.txt` из `https://github.com/chifuyu1337/chifuyu1337`.
- Есть 32-битный helper `loader32.exe` (MinGW i686): патчит `LdrpCallInitRoutine`, возвращает `TRUE`, ловит исключения через VEH, дампит образ ASI. Исходник был в temp (`loader32.cpp`); helper скопирован в папку проекта и включается в exe.

## Извлечение из запущенной игры (RADMIR / MEGA LOW PC GTA)

- HUD многих сборок грузится в `gta_sa.exe` как JS (V8: `v8.dll`, `v8_context_snapshot.bin`), картинки — `data:image/png;base64,...`.
- Вкладка «Из запущенной игры»: процесс (по умолчанию `gta_sa.exe`), «СКАНИРОВАТЬ ПАМЯТЬ», импорт готового JS, вывод в `game_hud`.
- Сканер: `OpenProcess(QUERY_INFORMATION|VM_READ)` + `VirtualQueryEx` + `ReadProcessMemory`; адреса < 4 ГБ (GTA SA — 32-битная); `SeDebugPrivilege` включается автоматически.
- Ищет `data:image/` в ASCII/UTF-8 и UTF-16LE, вырезает base64 до недопустимого символа; дедуп по байтам; сохраняет PNG в `other` (`image_N`).
- Дополнительно сохраняет `game_hud_source.js` (исходный JS из памяти) и `game_hud_images.js` (синтетический JS со всеми картинками).
- Импорт готового JS (`unforget-image.js` из видео) — fallback, если античит блокирует чтение памяти.
- CLI: `--process gta_sa.exe --output ... --other --save-js`.
- В видео `unforget-imag.exe` ждёт `gta_sa.exe` и сохраняет `unforget-image.js`; пользователь затем декодирует его в `image_0.png…`.
- Проверено: сканер на 32-битном тестовом процессе (`test32.exe`) находит PNG и JS; frozen exe `--process test32.exe` сохраняет `other/image_0.png`, `game_hud_images.js`, `game_hud_source.js`.
- Живой тест на реальном `gta_sa.exe` не делался (игра не запущена у агента); неизвестно, блокирует ли античит `OpenProcess`.

## Проверка

- `fix_01.asi` — 79 файлов: 13 icons, 21 logo, 44 weapon, 1 auth.
- `хтм гробы.asi` — 77: 10 icons, 21 logo, 45 weapon, 1 auth.
- `hud_image_0000.asi` — 76: 10 icons, 21 logo, 44 weapon, 1 auth.
- `Lastdance.asi` — 79: 13 icons, 21 logo, 44 weapon, 1 auth.
- `0081_images_yorenov_mods.txt` (прямой asset) — 80 файлов: 12 icons, 21 logo, 44 weapon, 1 auth, 2 speedometer (+8 other).
- `yorenov-sborki — копия (81)_protected.asi` — извлечение через fallback на `0081_images_yorenov_mods.txt`: 80 файлов, OK.
- `MobileHud/mobilescs.txd` (89 МБ, 9 текстур 1920x1080 A8R8G8B8) — извлечено 9 PNG, OK.
- `test32.exe` (статический 32-битный тест с `data:image` в `.rdata`): frozen exe `--process test32.exe` → `other/image_0.png`, `game_hud_images.js`, `game_hud_source.js`.
- OSS GAMEPLAY САКУРА: `models/hud.txd` — 71 PNG (64 icons, 4 weapon, 3 other); `models/txd/hud.txd` — 17 PNG (4 icons, 1 weapon, 12 other); `models/txd/CUSTOM.txd` — 10 PNG (8 logo, sky 2048x2048, pencil); `Прицел из ролика/hud.txd` — 71 PNG (тот же файл, что `models/hud.txd`).
- Итог OSS GAMEPLAY: 172 PNG в папках-источниках, 100 уникальных; результат в `Рабочий стол\пнг достать из худа\OSS GAMEPLAY САКУРА PNG` (+ `ALL_UNIQUE`, `report.txt`, `gallery.html`, `preview_all.png`).

## Решения

- Парсер PE-ресурсов — только stdlib, без `pefile`.
- При одном входном файле папки категорий создаются прямо в выбранной папке; при нескольких — подпапка с именем файла.
- Не-PNG сохраняется с реальным расширением.
- Прочие `data:image` по умолчанию пропускаются; включаются галочкой `other`.
- Для защищённых yorenov-лоадеров не использовать/не выводить найденные токены; только имя asset-файла.
- Для 32-битных/DXT-текстур не пропускать палитру: палитра только при `rasterFormat & 0x2000` (PAL8) или `& 0x4000` (PAL4); иначе `dataSize` и пиксели сдвигаются на 64/1024 байта и PNG получаются пустыми (баг 1.2, исправлен в 1.3).
- `dataSize` в TXD может быть 0 или размером всех мипов — брать размер первого мипа по формату, а не слепо доверять полю.

## Ограничения

- Если `.asi` защищён нестандартно и PNG не лежат ни внутри, ни во внешнем asset-файле, программа сообщит об ошибке.
- Режим «Из запущенной игры» читает память процесса: нужны права администратора; античит игры может блокировать `OpenProcess` — тогда импорт готового JS.
- Сканер рассчитан на 32-битный `gta_sa.exe` (адреса < 4 ГБ); 64-битные процессы не поддерживаются.
- Программа не запускает игру.
- OSS GAMEPLAY САКУРА: `ModsLoader.asi` — Themida/WinLicense (12 072 464 байт), открытых PNG внутри нет; `ModsLoader.build` — CryptoJS AES (`U2FsdGVk...`, 172 байта), пароль неизвестен. HUD-картинки сборки лежат в локальных TXD (`models/hud.txd`, `models/txd/hud.txd`, `models/txd/CUSTOM.txd`), а не в `.asi`.
- Windows Defender удаляет распакованный `ModsLoader.asi` через несколько секунд; для анализа использовать `UnRAR p` (stdout) или обрабатывать сразу после распаковки.

## GitHub-ссылки на PNG (версия 1.5)

- Программа скачивает PNG по ссылкам GitHub: `github.com/owner/repo/blob|raw/branch/path.png`, `https://raw.githubusercontent.com/owner/repo/branch/path.png`.
- Категория по имени файла: logo, icons, weapon, speedometer, auth, иначе other.
- Кэш: `%TEMP%\hud_png_extractor_cache`; валидация — сигнатура PNG.
- Скан в `process_file` по тексту входа (JS/TXT, в т.ч. UTF-16) или байтам файла.
- Публичный хост yorenov asset-файлов: `https://raw.githubusercontent.com/chifuyu1337/chifuyu1337/main/NNNN_images_yorenov_mods.txt`.
- Репозитории `majesty222/asasdaasd`, `Grande099/grandewrk` (hud.asi, `mxzzx_hudNN.js.enc`) приватны без токена.

## Вкладка «Достать git токен» (версии 1.6–1.7)

- Отдельная вкладка GUI: файлы/папки/дампы, поиск GitHub-токенов (`ghp_/gho_/ghu_/ghs_/ghr_/github_pat_` + старый hex в контексте), проверка через GitHub API.
- `token_truth_raw.txt` — все найденные кандидаты (пишется после каждого файла); `token_truth.txt` / `MAIN_TOKEN.txt` — результат проверки в `app_dir()`.
- С v1.7 рядом пишется `valid_token.txt` — только валидные токены по одному в строке; накапливается между запусками (дедуп), токены с HTTP 401 из текущего прогона вычищаются. Логика — `update_valid_token_file(validated, target=None)`.
- XFNC-протектор (`limit_fix1.asi`, секция `.xfnc`, маркеры `XFNC_RVA`/`XFNC_RL1A` в `.data`): код секции расшифровывается in-place функцией по RVA `0x14ee0` (ключ из `0x100623b0` + релоки), но токен лежит в ресурсах RCDATA: ID 101–104 по 32 байта — XOR-доли 32-байтного ключа; ID 105 (156 Б) = nonce(12) + AES-256-GCM ciphertext(128) + tag(16). Расшифровка — `decrypt_xfnc_resources()` + `_aes_gcm_decrypt()` (CNG `bcrypt.dll`, структура `BCRYPT_AUTHENTICATED_CIPHER_MODE_INFO`; `cryptography` опционально). Внутри: `zzzfrom661\nasilimit\ngithub_pat_...\nlimit_fix1.js\n`. Найденный токен валиден (логин `zzzfrom661`). Ресурсы в памяти после инициализации затираются нулями (функция RVA `0xb6d0`), поэтому дамп памяти без перехвата на ранней стадии токен не даёт; статическая расшифровка ресурсов — основной путь.
- Для анализа XFNC использовался собственный 32-битный `memdump32.exe` (MinGW i686): LoadLibrary ASI + VirtualQuery-дамп регионов; заголовки PE в памяти затёрты (первый лист нули), секции на месте (`.xfnc` после распаковки — код, энтропия ~6.3).
- API-проверка только для `is_gh_token`-правдоподобных кандидатов; остальные помечаются `not_checked_garbage_candidate` и не ходят в сеть.
- Сканер: raw/UTF-16, base64/url, base32, hex, gzip/bz2/xz/lzma/zlib, single-byte XOR, add/sub, rotate, nibble/swap16, XOR/RC4 по ключам-кандидатам (строки файла + имя + MULTI_KEYS, до 400 ключей), known-plaintext XOR (периоды <= длины префикса), обратный локальный токен, фильтрация непечатаемых/не-токеновых символов, склейка строк.
- Скорость: RC4 через `advapi32.SystemFunction032`; XOR через big-int; known-plaintext через побитовые маски (bytes/int), без попиксельного Python-перебора; raw сканируется один раз (без дублей по секциям/ресурсам). На `limit_fix1.asi` (414 КБ) полный скан ~3.4 с вместо зависания.
- `.data/.slpkg` декодируются через `lastdance_packaging.py`, который должен лежать рядом с exe/скриптом; `.enc` — best-effort.
- Сборка exe: `python -m PyInstaller --noconfirm --clean --onefile --windowed --name LastdanceExtractor --add-binary "loader32.exe;." hud_png_extractor.py`; синхронизировать `hud_png_extractor.py` и `LastdanceExtractor.exe` в обе папки (`Рабочий стол\пнг достать из худа` и `Рабочий стол\тулки\пнг достать из худа`).

## ScriptLoader-трио и дампы памяти (версия 1.8)

- Новый дистрибутив HUD: `ScriptLoader.asi` (~13 МБ, Themida/WinLicense: секции `.themida` (raw=0), `.boot`, безымянные; энтропия 8.0; импорт только kernel32 + строка WINHTTP) + `ScriptLoader.content` (34 hex-символа = 17 байт, ключ/лицензия) + `ScriptLoader.json` (настройки `radar.type=Овальный`, `capture.captureType=Олд табло`, `logo 25x9`). PNG/JS/data-URI внутри ASI нет ни в файле, ни после standalone LoadLibrary: Themida держит секции зашифрованными, а HTTP-сервер/расшифровка контента поднимаются только внутри GTA/RADMIR (вне игры порт не слушается).
- Standalone-загрузка ASI нашим 32-битным дампером (`LoadLibraryA` + VirtualQuery) успешна: образ распаковывается до ~22 МБ по базe `0x5dd60000`; в памяти видны JSON-конфиг, HTTP/CEF-строки (`__rlNotifInit`), но ассетов HUD нет — нужна игровая сессия.
- Пути к рантайму RADMIR CRMP: игра `C:\Program Files (x86)\RADMIR Games\RADMIR CRMP` (`gta_sa.exe`, `hud.asi`, `uiresources\hud_<PID>.html` + `assets\*.png` — туда CEF-рантайм пишет расшифрованный HUD; все hud_*.html — копии одного «Hassle interfaces»/Lastdance HUD с 89 data:image PNG); краш-дампы `%LOCALAPPDATA%\CrashDumps\gta_sa.exe.<pid>.dmp` (MDMP, ~85–92 МБ, но без полных PNG для той сессии).
- Семейство ScriptLoader/HUD уже имеет расшифрованные JS с PNG в `Рабочий стол\ScriptLoader\`: `asi\radmir_image_hud_0005.js` (7.35 МБ, 81 ассет), `loader\ready\{hud,lastdance,radmirtest}.js` (86–92 ассета), плюс `script.slpkg` и `ScriptLoader.data` (11 МБ). Текущий экстрактор достаёт PNG из этих JS напрямую.
- В v1.8 добавлено: `extract_assets_from_memory_blob()` (те же карверы data:image ASCII/UTF-16, JS-chunks, сырые PNG + фолбэк); `process_file` принимает `.dmp/.mdmp` и `dump_*.bin/hudpng_dump_*.bin`; `SUPPORTED_SUFFIXES` += `.dmp/.mdmp`, в папках подбираются только `dump_*.bin`; файловый диалог PNG-вкладки включает дампы; `_run_protected_dump` ищет свежие `dump_*.bin` в CWD, рядом с целевым ASI и в TEMP (loader32 пишет дамп рядом с целевым файлом, а не в свой CWD); для `.asi` с соседними `.content/.json` пишется подсказка про игровую память/дамп.
- Для анализа защищённых ASI собирался временный `sldump32.exe` (MinGW i686, static): LoadLibrary + сон + обход VirtualQuery + карвинг PNG/JPG и дамп всех приватных/образ-регионов; в репозиторий инструмента не входит.
