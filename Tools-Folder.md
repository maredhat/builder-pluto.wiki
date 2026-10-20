# tools/ — скрипты в каждом проекте

При --new в проекте создаётся папка tools/ со всем необходимым для работы. Каждый .bat — самодостаточная обёртка над билдером.

## Структура

    tools/
    ├── README.md
    ├── build.bat         ← собрать
    ├── run.bat           ← собрать и запустить
    ├── clean.bat         ← удалить bin/
    ├── watch.bat         ← автосборка
    ├── exe.bat           ← собрать .exe
    ├── get-lsp.bat       ← скачать LSP + plutoc
    ├── lsp.bat           ← запустить LSP вручную
    ├── build.pluto       ← копия билдера
    ├── lib/              ← модули билдера
    └── lsp/              ← скачанный LSP + plutoc (после get-lsp)

## Команды

Все .bat можно запускать двойным кликом или из командной строки:

- tools\build.bat    = pluto build.pluto --build --dir .
- tools\run.bat      = pluto build.pluto --run --dir .
- tools\clean.bat    = pluto build.pluto --clean --dir .
- tools\watch.bat    = pluto build.pluto --watch --dir .
- tools\exe.bat      = pluto build.pluto --exe --dir .
- tools\get-lsp.bat  = pluto build.pluto --get-lsp --dir .
- tools\lsp.bat      — запускает tools\lsp\pluto-language-server.exe

## Автономность

Папка tools/ самодостаточна — внутри лежит своя копия билдера (tools/build.pluto) и его модули (tools/lib/). Проект можно копировать, коммитить, отдавать другому разработчику — tools\build.bat продолжит работать.

## Настройка окружения

Каждый .bat поддерживает переменные окружения:

    set PLUTO=C:\Tools\pluto.exe
    set PLUTO_BUILDER=C:\Tools\pluto-builder\build.pluto
    tools\build.bat

Если переменные не заданы — используются значения по умолчанию:

- PLUTO = pluto (из PATH)
- PLUTO_BUILDER = tools\build.pluto (локальная копия)

## Регенерация

Если обновили билдер и хотите обновить tools/ в существующем проекте:

    # из папки нового билдера
    pluto build.pluto --new "C:\Games\MyGame" --all

Файлы src/ и lib/ не перезаписываются — обновляются только tools/, .vscode/, .gitignore, README.md, pluto.json.

## Ручной запуск LSP

Если VS Code не подхватил LSP автоматически:

    tools\lsp.bat

Это запустит tools\lsp\pluto-language-server.exe в отдельном окне. Лог будет видно в консоли.