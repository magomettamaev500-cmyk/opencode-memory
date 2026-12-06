# HUD PNG Extractor — PNG из .asi-худов

## Что это

- Программа: `C:\Users\rodio\OneDrive\Рабочий стол\пнг достать из худа`.
- Файлы: `HUD_PNG_Extractor.exe`, `hud_png_extractor.py`, `loader32.exe`, `README.txt`.
- Назначение: доставать PNG-картинки `icons`, `logo`, `weapon`, `auth`, `speedometer` из `.asi`-худов ASICPP, Yorenov HUD и обычных `.js/.txt`.
- GUI на tkinter; exe собран PyInstaller 6.22.3 (onefile, windowed, с `loader32.exe`).
- Поддержан CLI: `--input`, `--output`, `--save-js`, `--other`, `--always-subfolder`, `--no-overwrite`, `--no-messagebox`.
- Поддержка TXD (RenderWare texture dictionary): текстуры декодируются в PNG (A8R8G8B8, DXT1/3/5, палитра 8-bit).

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

## Проверка

- `fix_01.asi` — 79 файлов: 13 icons, 21 logo, 44 weapon, 1 auth.
- `хтм гробы.asi` — 77: 10 icons, 21 logo, 45 weapon, 1 auth.
- `hud_image_0000.asi` — 76: 10 icons, 21 logo, 44 weapon, 1 auth.
- `Lastdance.asi` — 79: 13 icons, 21 logo, 44 weapon, 1 auth.
- `0081_images_yorenov_mods.txt` (прямой asset) — 80 файлов: 12 icons, 21 logo, 44 weapon, 1 auth, 2 speedometer (+8 other).
- `yorenov-sborki — копия (81)_protected.asi` — извлечение через fallback на `0081_images_yorenov_mods.txt`: 80 файлов, OK.
- `MobileHud/mobilescs.txd` (89 МБ, 9 текстур 1920x1080 A8R8G8B8) — извлечено 9 PNG, OK.

## Решения

- Парсер PE-ресурсов — только stdlib, без `pefile`.
- При одном входном файле папки категорий создаются прямо в выбранной папке; при нескольких — подпапка с именем файла.
- Не-PNG сохраняется с реальным расширением.
- Прочие `data:image` по умолчанию пропускаются; включаются галочкой `other`.
- Для защищённых yorenov-лоадеров не использовать/не выводить найденные токены; только имя asset-файла.

## Ограничения

- Если `.asi` защищён нестандартно и PNG не лежат ни внутри, ни во внешнем asset-файле, программа сообщит об ошибке.
- Программа не запускает игру.
