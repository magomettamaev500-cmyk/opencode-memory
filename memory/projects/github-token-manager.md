# GitHub Token Manager

- Путь: `C:\Users\rodio\OneDrive\Рабочий стол\управление токеном` (не git-репозиторий).
- Настольное приложение Python 3.13 + tkinter + requests: управление репозиториями GitHub по personal access token (файлы, коммиты, PR, issues, репозитории).
- Токен хранится в `%APPDATA%\GitHubTokenManager\token.dat`, зашифрован Windows DPAPI; настройки — `config.json` рядом.
- Запуск: `Запустить.bat` (pythonw) или `python app.py`.
- Структура: `app.py` (ядро/потоки), `files_tab.py`, `tabs_commits_pulls.py`, `tabs_issues_repo.py`, `dialogs.py`, `github_api.py`, `token_store.py`, `ui_common.py`.
- UI-обновления из фоновых потоков идут только через `self._post(...)` (очередь + `after`-поллинг), не напрямую из потоков.
