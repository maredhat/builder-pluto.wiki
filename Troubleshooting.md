# Troubleshooting

Частые проблемы и решения.

## module 'lib.colors' not found

Причина: билдер запускается не из своей папки, а lib/ лежит отдельно.

Решение:

    cd /d C:\путь\к\билдеру
    pluto build.pluto --build --dir "C:\Games\MyGame"

Билдер должен запускаться из папки, где лежат его lib/ и build.pluto.

## lib/ not found next to build.pluto

Причина: рядом с build.pluto нет папки lib/.

Решение: скопируйте lib/ из репозитория билдера в ту же папку, где лежит build.pluto.

## bad header in precompiled chunk

Причина: конфликт версий байт-кода между Pluto и srlua из lua-to-exe.

Решение:

    # 1. Проверить версию Pluto
    pluto -v

    # 2. Принудительно указать версию srlua
    pluto build.pluto --exe --lua-version 5.4.6-64

Если не помогает — установите Pluto 0.12.x (Lua 5.4).

## name 'rplutoc' is not defined

Причина: вложенные кавычки в python -c — cmd.exe ломает их.

Решение: обновите lib/exe.pluto до v0.6.0+. В нём используется отдельный .py-файл вместо -c.

## cannot open -o: No such file or directory

Причина: plutoc не поддерживает флаг -o.

Решение: plutoc пишет вывод в plutoc.out. Билдер это учитывает — используйте --build, он сам переименует.

## --dir без значения игнорируется

Причина: --dir — последний аргумент без значения.

Решение:

    # неправильно
    pluto build.pluto --build --dir

    # правильно
    pluto build.pluto --build --dir "C:\Games\MyGame"

## lua_to_exe: Cannot find input Lua file: plutoc.out.lua

Причина: lua-to-exe ищет .lua, а не .luac.

Решение: обновление до v0.6.0+ автоматически переименовывает plutoc.out → plutoc.out.lua.

## Python не найден в PATH

Причина: Python не установлен или не добавлен в PATH.

Решение:

1. Установите Python 3.8+ с python.org/downloads
2. При установке отметьте «Add Python to PATH»
3. Перезапустите терминал

Проверка:

    python --version

## pip не найден

Причина: pip не установлен вместе с Python.

Решение: билдер автоматически вызовет python -m ensurepip. Если это не сработало:

    python -m ensurepip --upgrade

## plutoc не найден

Причина: plutoc не в PATH и не скачан локально.

Решение:

    # скачать локально
    pluto build.pluto --get-lsp --dir .

    # или установить Pluto глобально

## VS Code не подхватывает LSP

Причина: нет клиента LSP для Pluto.

Решение:

1. Установите расширение mjmorales.generic-lsp-proxy из Marketplace VS Code
2. Убедитесь, что .vscode/lsp-proxy.json существует
3. Проверьте, что tools/lsp/pluto-language-server.exe существует:

    dir tools\lsp

4. Если нет — tools\get-lsp.bat

## srlua для Lua 5.5 недоступна

Причина: в lua-to-exe нет готового srlua для Lua 5.5.

Решение:

- Откатиться на Pluto 0.12.x (Lua 5.4) → srlua 5.4.6 встроен
- Или вручную собрать srlua для 5.5 и положить в site-packages/lua_to_exe/srlua/5.5.0-64/
- Или использовать --lua-version 5.4.6-64, если ваша версия Pluto генерирует совместимый байт-код

## Permission denied на .exe

Причина: предыдущий .exe всё ещё запущен.

Решение: закройте его и повторите сборку.

## Как сбросить всё

Полная очистка проекта:

    pluto build.pluto --clean --dir .

Полная очистка билдера:

    del build_bundled.pluto
    del plutoc.out
    del _l2e_convert.py
    del .lua_to_exe.log
    del .plutoc.log