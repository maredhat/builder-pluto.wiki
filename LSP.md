# LSP и VS Code

Билдер автоматически настраивает Pluto Language Server (github.com/PlutoLang/pluto-language-server) для VS Code.

## Автоматическая настройка

    pluto build.pluto --new "C:\Games\MyGame" --all --get-lsp

Что произойдёт:

1. Скачаются pluto-language-server.exe и plutoc.exe в tools/lsp/
2. Создастся .vscode/lsp-proxy.json с абсолютным путём к локальному серверу
3. Создастся .vscode/settings.json с ассоциацией .pluto → pluto

Откройте проект в VS Code — LSP запустится автоматически.

## Ручная загрузка

Если проект уже создан, но LSP не скачан:

    pluto build.pluto --get-lsp --dir "C:\Games\MyGame"

Или из папки проекта:

    tools\get-lsp.bat

## Что даёт LSP

- Автодополнение
- Проверка типов
- Подсветка ошибок
- Подсказки по сигнатурам

## Требования для VS Code

Нужен клиент LSP для Pluto. Поскольку официальное расширение calamity-inc.pluto-language-server было архивировано, используйте:

1. Расширение mjmorales.generic-lsp-proxy
2. Конфиг уже создан билдером в .vscode/lsp-proxy.json

## Конфиг .vscode/lsp-proxy.json

Билдер генерирует его автоматически:

    [
      {
        "languageId": "pluto",
        "command": "C:/Games/MyGame/tools/lsp/pluto-language-server.exe",
        "fileExtensions": [".pluto"],
        "transport": "tcp",
        "tcpPort": 9170
      }
    ]

command указывает на абсолютный путь к скачанному серверу.

## Ручной запуск сервера

Если VS Code не подхватил автоматически:

    tools\lsp.bat

Сервер запустится на localhost:9170. VS Code должен к нему подключиться.

## Проверка

    pluto build.pluto --check

Ищите:

    ✓ plutoc: локальный (tools/lsp/plutoc.exe)
    ✓ pluto-language-server: локальный

## Если LSP архивирован

Репозиторий PlutoLang/pluto-language-server архивирован 2 июня 2025. Релизы могут исчезнуть. Если --get-lsp перестанет работать:

1. Скачайте pluto-language-server.exe вручную из последнего релиза на GitHub
2. Положите в tools/lsp/
3. Запустите --get-lsp ещё раз — он увидит файл и не будет его перезаписывать