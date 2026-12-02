# RADMIR HUD BUILDER — конструктор HUD → самодостаточный .asi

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

## Состояние

- Готово: Builder (визуальный редактор, слои, 15 типов, dynamic vars, preview resolutions, hotkeys, Build ASI), C++ движок (D3D9 Present-хук, текстуры из памяти, /logo, /radar), демо-проект, README, smoke-тесты.
- Проверено: сборка, PE32-i386, C++-парсер payload, CRC, `--selftest` в packaged exe. В игре не тестировалось.
- `{ping}` = 0 (нет надёжного источника), `Fuel` — только визуальный тип; радар — свой overlay/рамка поверх CEF-радара Radmir.
