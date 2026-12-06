# HUD PNG Extractor — PNG из .asi-худов ASICPP

## Что это

- Программа: `C:\Users\rodio\OneDrive\Рабочий стол\пнг достать из худа`.
- Файлы: `HUD_PNG_Extractor.exe`, `hud_png_extractor.py`, `README.txt`.
- Назначение: доставать PNG-картинки `icons`, `logo`, `weapon`, `auth` из
  `.asi`-худов, собранных через ASICPP, и из обычных `.js`.
- GUI на tkinter; exe собран PyInstaller 6.22.3 (onefile, windowed).
- Поддержан CLI: `--input`, `--output`, `--save-js`, `--other`,
  `--always-subfolder`, `--no-overwrite`, `--no-messagebox`.

## Формат ASICPP

- `.asi` — PE-файл, JS лежит в ресурсе `RCDATA 101` (тип 10, имя 101, язык 1033).
- Первые 14 байт ресурса — заголовок; магия: `f6 cb cb 81 a9 8a d3 d1`.
- Остальное XOR-ится повторяющимся 8-байтным ключом
  `BA BE DE AD BE EF CA FE` (смещение 14).
- Расшифрованный JS начинается с `\ufefffunction...` (HUD BUILDER/Epilepsia)
  или `/* Lastdance HUD ... protected build */` (Lastdance).
- В ресурсе бывает +7 байт в конце (`\n})();\n`); на разбор картинок не влияет.
- Ключ и смещение определяются автоматически: по известным началам JS
  (`function`, `/* Lastd`, `/* Tucha`, `window.konfigHud` и т.п.).
  Это страховка, если новая версия ASICPP поменяет ключ.

## Структуры HUD

- HUD BUILDER / Epilepsia:
  `hudResourcePaths.imageAssets` (icons), `serverLogos` (logo),
  `weaponIcons` (weapon); значения — `data:image/png;base64,...`.
- Lastdance / Tucha:
  `window.konfigHud.icons`, `.logo`, `.weapon`.
- Auth: CSS `#app .authorization { background-image: url(data:image/...); }`.
- Дополнительно поддержаны точечные присваивания
  `icons.health = "data:image/..."` и блоки без обёртки.

## Проверка

- `fix_01.asi` — 79 файлов: 13 icons, 21 logo, 44 weapon, 1 auth.
- `хтм гробы.asi` — 77: 10 icons, 21 logo, 45 weapon, 1 auth.
- `hud_image_0000.asi` — 76: 10 icons, 21 logo, 44 weapon, 1 auth.
- `Lastdance.asi` — 79: 13 icons, 21 logo, 44 weapon, 1 auth.
- Все PNG проверены через `System.Drawing` — валидны.

## Решения

- Парсер PE-ресурсов — только stdlib, без `pefile`, чтобы exe был автономным.
- При одном `.asi` папки `icons/logo/weapon/auth` создаются прямо в выбранной
  папке; при нескольких — подпапка с именем `.asi`.
- Не-PNG (если внутри HUD был JPEG) сохраняется с реальным расширением,
  чтобы не портить данные.
- Прочие `data:image` (фоны радара, диалогов) по умолчанию пропускаются;
  включаются галочкой `other`.

## Ограничения

- Если `.asi` дополнительно защищён VMProtect/другим упаковщиком и ресурс
  недоступен, программа сообщит об ошибке.
- Программа не запускает HUD и не подключается к игре.
