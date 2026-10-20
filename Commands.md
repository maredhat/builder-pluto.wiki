# Команды

Полный справочник всех флагов.

## Синтаксис

    pluto build.pluto <команда> [--dir <path>] [опции]

## Основные команды

- --new <dir>   создать проект
- --build       собрать src/*.pluto → bin/*.luac
- --run         собрать и запустить
- --clean       удалить bin/
- --watch       автосборка при изменениях
- --list        показать файлы к сборке
- --check       проверить окружение
- --get-lsp     скачать LSP + plutoc
- --exe         упаковать проект в .exe
- --bundle      собрать все lib/*.pluto в один файл
- --self-exe    bundle + compile + pack (для самого билдера)
- --help, -h    справка
- --version, -v версия

## --new <dir>

Создать структуру проекта.

    pluto build.pluto --new MyGame --all --build

Опции:

- --vscode   .vscode/settings.json
- --lsp      .vscode/lsp-proxy.json (требует --vscode)
- --git      .gitignore, README.md, pluto.json
- --all      = --vscode --lsp --git

## --build

Скомпилировать src/*.pluto → bin/*.luac.

    pluto build.pluto --build --dir "C:\Games\MyGame"

Опции:

- --force        пересобрать всё, даже если .luac существует
- --verbose      показать полный вывод plutoc
- --src <path>   другая папка исходников (default: src)
- --out <path>   другая папка вывода (default: bin)

## --run

Собрать и запустить точку входа (bin/main.luac).

    pluto build.pluto --run --dir "C:\Games\MyGame"

## --watch

Автосборка при изменении src/*.pluto.

    pluto build.pluto --watch --dir "C:\Games\MyGame"

Проверяет изменения каждые 2 секунды. Ctrl+C для остановки.

## --clean

Удалить bin/.

    pluto build.pluto --clean --dir "C:\Games\MyGame"

## --list

Показать, какие файлы попадут в сборку.

    pluto build.pluto --list --dir "C:\Games\MyGame"

## --check

Проверить окружение.

    pluto build.pluto --check

Проверяет: pluto, plutoc (локальный/глобальный), pluto-language-server, python.

## --get-lsp

Скачать Pluto Language Server и plutoc.exe с GitHub.

    pluto build.pluto --get-lsp --dir "C:\Games\MyGame"

Опции:

- --lsp-dir <path>  куда скачивать (default: tools/lsp)
- --force           перескачать, даже если файлы уже есть

Файлы попадают в tools/lsp/:
- pluto-language-server.exe
- plutoc.exe

Плюс обновляется .vscode/lsp-proxy.json.

## --exe

Упаковать проект в standalone .exe.

    pluto build.pluto --exe --dir "C:\Games\MyGame"

Опции:

- --exe-name <n>    имя выходного .exe
- --lua-version <v> 5.1.5-64, 5.4.6-64, 5.5.0-64

## --bundle

Собрать build.pluto + lib/*.pluto в один файл.

    pluto build.pluto --bundle --out builder_all.pluto

Не нужно для обычной работы — используется внутри --self-exe.

## --self-exe

Bundle + plutoc + lua-to-exe в один шаг. Создаёт автономный .exe без lib/ рядом.

    pluto build.pluto --self-exe --exe-name builder

Опции:

- --exe-name <n>    имя выходного .exe (default: builder.exe)
- --lua-version <v> принудительная версия Lua

## Совместимость с -np

Старый синтаксис работает как раньше:

    pluto build.pluto -np "C:\Games\MyGame" 1 1

- 1 1  VSCode + LSP
- 1 0  Только VSCode
- 0 0  Голая структура

## --dir

Указывает корень проекта для --build, --run, --clean, --list, --watch, --exe, --get-lsp.

    # работать с проектом, не переходя в него
    pluto build.pluto --build --dir "C:\Games\MyGame"

    # если в этой же команде есть --new — используется он
    pluto build.pluto --new MyGame --build

    # иначе — текущая папка
    pluto build.pluto --build