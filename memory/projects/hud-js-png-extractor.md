# HUD JS PNG Extractor — PNG из зашифрованных HUD .js

## Что это

- Проект: `C:\Users\rodio\OneDrive\Рабочий стол\пнг из зашифрованного худа`.
- `HUD_JS_PNG_Extractor.exe` (10.5 МБ, PyInstaller onefile/windowed, GUI tkinter + CLI), исходники `hud_js_png_extractor.py`, `hud_js_decode.py`, `hud_js_assets.py`, `hud_js_keys.py`, `README.md`, `icon.ico`.
- Результат для тестовых файлов: `PNG (mxzzx_hud1-5)\mxzzx_hudN\{icons,logo,weapon,other}` + `report.txt` + `.decoded.js`.
- CLI: `-i/--input` (файл/папка, можно несколько), `-o/--output`, `--save-js`, `--other`, `--always-subfolder`, `--no-auto`, `--no-messagebox`, `--gui`.

## Форматы шифрования

- Обычный JS (UTF-8/UTF-16) — без изменений.
- **base64 + XOR `mySecretKey`** (11 байт, период 11): старый `.enc` (напр. `mxzzx_hud30.js.enc` в grandewrk). plaintext: `function AddHud() { const minimap = ...`, есть `jsLoader`, `/radmin`.
- **Бинарный XOR, период 17152** (= 2^8 * 67): тестовые `mxzzx_hud1..5.js` (White Team HUD / Hassle 2.0). Заголовок шифртекста `ae 16 2b ad 44 b9 f8 b0 ...`; plaintext: `// White Team HUD / Hassle 2.0: live model adapter, no game data writes.`, конфиг `oldRadmirConfig = { icons: {...}, logo: {"1".."21"}, weapon: {"0".."31"} }`.
- **Бинарный XOR, период 7424** (= 2^8 * 29): 80 бинарных `mxzzx_hudN.js.enc` из `grandewrk-main.zip` (Grande099). Заголовок `3e 8e a9 b3 6c b4 16 f0 ...`; plaintext: `function AddHud() {`, тот же `oldRadmirConfig`.
- Ключи 17152 и 7424 встроены в `hud_js_keys.py` (zlib+base64).

## Как взломано (метод)

- Совпадающие 12-байтные окна шифртекста возможны только при совпадении plaintext И фазы ключа → НОД расстояний между ними кратен периоду (17152 / 7424). Если НОД велик, перебираются делители с быстрой проверкой: в каждом остатке `r` должен существовать k, при котором `data[r::P] XOR k` почти весь печатный.
- Ключ: для каждого остатка `r` кандидаты k по максимуму печатных байт (`mx-2`), затем выбор по лог-правдоподобию текста (модель `TEXT_LOGPROB` — частоты байт `hud_image_0000.js`).
- Авто-подбор встроен в exe (флаг `--no-auto` отключает): на одиночных файлах 2–8 с, результат совпадает со встроенным ключом.
- Ключ `mySecretKey` из base64-варианта для бинарных семейств НЕ подходит.

## Извлечение

- `data:image/<mime>;base64,...`; секции определяются стеком `{}` по структурным токенам JS (строки/комментарии/шаблонные строки пропускаются — большие base64 не ломают контекст).
- Категории: `icons` (icons/imageAssets), `logo` (logo/serverLogos), `weapon` (weapon/weaponIcons), `speedometer`, `auth`, `other`.
- Имя = ключ объекта перед data URI; PNG без секции/ключа → `other/image_N`.
- PNG проверяется по чанкам (сигнатура, IHDR, длины, IEND): обрезанные base64 (у hud30 CSS auth фон — 102302 символа, не кратно 4) пропускаются как «битых PNG пропущено».
- Без `--other` не-PNG `data:image` пропускаются; с `--other` сохраняются в свои категории/other (svg/gif/jpg/webp).
- Несколько файлов → подпапка на файл; один → категории прямо в output.

## Проверка

- `mxzzx_hud1..5.js`: 5/5, 197 файлов (187 PNG + 10 SVG), Pillow OK 187/187. hud1–3: icons 9, logo 21, weapon 4, other 5 (3 PNG + 2 SVG); hud4–5: icons 10 (добавляется circle), logo 21, weapon 4, other 5.
- grandewrk выборка (hud1, hud10, hud13, hud30): 183 PNG, Pillow OK; hud30 — 5 (1 битый PNG пропущен).
- Референс `hud_image_0000.js` (обычный JS): 83 data:image (icons 10, logo 21, weapon 45, other 7).
- GUI smoke-тест и скриншот exe — OK; CLI exe (`Start-Process` с кавычками для путей с пробелами) — OK.

## Прочее

- `Hud (3).asi` (SimpleLoader) тянет `mxzzx_hud101.js.enc` из приватного `majesty222/asasdaasd`; токен из ASI недействителен (401). Расшифровка происходит, вероятно, в клиентском JS; в ASI строки `mySecretKey` нет.
- `grandewrk-main.zip` (443 МБ): 81 `.enc` (80 бинарных периода 7424 + 1 base64 hud30), других файлов нет.
