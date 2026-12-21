## 2026-11-25 — итоговый Python-подгруз радара Radmir RP (по образу source/ + HUDBUILDER)

- Подгруз в C:\Users\rodio\OneDrive\Рабочий стол\мой подгруз
- Структура по принципу исходников source/ + HUDBUILDER:
  - builder.py — Python builder (собирает JS, вставляет картинки из папок в base64, как builder.py из source/)
  - hud_image_0000_base.js — JS шаблон для CEF (загружается через .asi файл, как hud_image_0000.asi из HUDBUILDER)
  - jspath/hud_image_0000.js — итоговый собранный скрипт (создается запуском builder.py)
  - logo/, icons/, weapon/ — папки для своих PNG ресурсов
  - readme.txt — инструкция
- Команды: /radarcolor <цвет> (CEF-меню цветов без аргументов), /radar (CEF-меню формы миникарты), /logosize <w> <h>
- Настройки в localStorage: цвет обводки, форма миникарты, размер логотипа
- Стиль по принципу исходников CEF (podozdat, podklyuchitKomanduChata, loaderModule.notification, addDialogInQueue, razobratOtvetDialoga)
- Нет батника, нет готовых hud .js/.asi файлов (не трогаются исходные худы)
- Плейсхолдеры RESOURCES заменяются на JSON объект ресурсов (иконки, лого, оружие)
- Исходники подгруз (source, сборки\подгроуз\Создание) не изменены
- Синхронизация с GitHub не прошла (нет сети), коммит локальный

## 2026-12-18 — исправление позиций иконок HUD (style 1) + восстановлен safe-zone

- bundle/original.js приведён к правилам .Old-Fixed-* из hud_image_0000.js: у иконок статов (.OLD-RADMIR-ikonka) margin-right:0.7vh, margin-top:-0.2vh, размеры health 1.4x1.2 / armour 1.4x1.4 / hunger 0.9x1.1 / breath 1.7x1.7; .OLD-RADMIR-clip margin-right:0.8vh; weapon icon 40vhx17.6vh; weapon back fon right:-1.4vh top:-1.6vh; patrony bottom:5.6vh right:6vh gap:3.4vh; circle margin-top:-0.25vh; breath pokaz display:none; oruzhie display:flex justify-content:flex-end; wanted (.OLD-RADMIR-rozysk) margin-right:6vh margin-top:-1.6vh translateY(60%)
- Safe zone: восстановлен кастомный safe-zone из бэкапа mods.js (иконка https://i.postimg.cc/T3nkT8sB/zone2.png, текст ' '); default cfg.icons.zone = https://i.postimg.cc/T3nkT8sB/zone2.png; текст «Безопасная зона» убран из green-zone разметки (только image)
- Сборка: builder.py --build, --build-samp, pyinstaller (аналог build_exe.bat) — артефакты (hud.asi, hud_samp.asi, LastdanceBuilder.exe) скопированы в C:\Users\rodio\OneDrive\Рабочий стол\подгруз

## 2026-12-19 — кряк RADMIR loader (api_trace.py) доведён

- api_trace.py: RING=0x20000 (было 0x2000), wrap-around чит корректен; cap хуков поднят до 1024.
- RET_KINDS по умолчанию = net; без этого трейс падал ~9 с (возвратные трейсеры всех хуков ломают загрузчик).
- Добавлены выводы connect/send/recv/WSASend/WSARecv (данные, sockaddr).
- Env DUMP_HOOKS=1 выводит список установленных хуков; SNAP_AT — дамп памяти.
- Direct3DCreate9 больше не патчится (загрузчик детектит подмену и падает на CreateDeviceD3D).
- Bypass админа: CheckTokenMembership всегда TRUE.
- .upx2 (46 MB, entropy ~7.97) не извлечён; PE внутри не найдено.
- Сервер service.extremecheats.me отдаёт заглушку (content is to be added).
- README с описанием трейсера помещён в C:\Users\rodio\OneDrive\Рабочий стол\123123 вместе с api_trace.py копией.

## 2026-12-19 — артефакты в 123123 + memory-коммит

- В C:\Users\rodio\OneDrive\Рабочий стол\123123: README.md, api_trace.py (копия), cheat.dll (заглушка: экспорт CheatInit), injector.exe (32-бит, загружает DLL в gta_sa.exe через CreateRemoteThread+LoadLibraryA).
- cheat.dll — заглушка: реальный клей из .upx2 ещё не извлечён.

## 2026-12-19 — статическая сборка артефактов

- cheat.dll и injector.exe в 123123 собраны с MinGW -static: без libgcc_s_dw2-1.dll (убрана системная ошибка).
- Зависимости: KERNEL32.dll и UCRT (есть в Windows 10+).
\n## 2026-12-19 — license bypass DLL created

- В C:\Users\rodio\OneDrive\Рабочий стол\123123: license_dll.dll добавлен как заменка extreme_r3.dll.
- Экспорты: GetExtremeCrackBase, GetExtremeCrackState (всегда 1), GetExtremeCrackLastError (всегда 0), IsExtremeLicensed (всегда TRUE).
- Обход лицензии: функции возвращают успех без сетевой проверки.
