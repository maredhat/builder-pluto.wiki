# Разработка

Структура кода, как добавить команду, как собрать .exe.

## Структура

    pluto-builder/
    ├── build.pluto              ← точка входа
    └── lib/
        ├── colors.pluto         ← ANSI-цвета, заголовки
        ├── fs.pluto             ← файловые операции
        ├── args.pluto           ← парсер флагов
        ├── project.pluto        ← чтение pluto.json
        ├── templates.pluto      ← шаблоны генерируемых файлов
        ├── tools.pluto          ← установка tools/ в проект
        ├── help.pluto           ← справка
        ├── commands.pluto       ← new/build/run/clean/watch/list/check/exe/bundle
        ├── exe.pluto            ← упаковка в .exe через lua-to-exe
        ├── lsp.pluto            ← скачивание LSP + plutoc
        └── bundle.pluto         ← склейка модулей в один файл

Около 2000 строк кода на Pluto. Каждый модуль — одна задача.

## Запуск без .exe

    pluto build.pluto --help
    pluto build.pluto --check
    pluto build.pluto --new MyTest --all --build

## Добавить новую команду

1. lib/args.pluto — добавить обработку флага:

    elseif a == "--myflag" then
        o.myflag = true
        i = i + 1

2. lib/commands.pluto — добавить функцию:

    function M.myflag(opts)
        ui.head("myflag")
        -- ...
    end

3. build.pluto — добавить в диспетчеризацию:

    local has_cmd = ... or opts.myflag
    if opts.myflag then cmd.myflag(opts) end

4. lib/help.pluto — добавить описание:

    --myflag          что делает флаг

5. lib/bundle.pluto — если новый модуль, добавить в MODULES:

    local MODULES = {
        "colors", "fs", ..., "mymodule",
    }

## Пересобрать .exe

    pluto build.pluto --self-exe --exe-name builder

## Стиль кода

- Отступы: 4 пробела
- Имена: snake_case для переменных, PascalCase для классов
- Типизация: используйте аннотации Pluto (: string, : table?) где возможно
- Ошибки: ui.err(...) для пользовательских, error(...) для программистских

## Проверка перед коммитом

    # проверить синтаксис
    plutoc build.pluto

    # проверить окружение
    pluto build.pluto --check

    # создать тестовый проект
    pluto build.pluto --new _test --all --build

    # удалить
    rmdir /s /q _test

## Идеи для PR

- Кэш по хэшу содержимого
- --parallel сборка
- Плагины (пользовательские шаблоны)
- --minify для выхода
- --init — создать pluto.json в текущей папке
- --info — показать версию Pluto, LSP, Python

## Лицензия

MIT — Pull requests приветствуются.