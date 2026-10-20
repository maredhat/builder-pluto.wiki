# Сборка .exe

Билдер умеет упаковывать проекты в автономный .exe через lua-to-exe (github.com/Water-Run/luaToEXE).

## Требования

- Python 3.8+ в PATH
- pip (устанавливается автоматически через ensurepip, если нет)
- lua-to-exe (устанавливается автоматически через pip)

Билдер всё ставит сам — от вас только Python в системе.

## Собрать проект в .exe

    pluto build.pluto --exe --dir "C:\Games\MyGame"

Результат: C:\Games\MyGame\MyGame.exe.

Опции:

- --exe-name <n>    имя .exe (default: из pluto.json → name)
- --lua-version <v> версия Lua (см. ниже)

## Собрать и запустить

    pluto build.pluto --exe --run --dir "C:\Games\MyGame"

## Собрать сам билдер в .exe

    pluto build.pluto --self-exe --exe-name builder

Результат: builder.exe — один файл без lib/ рядом. Всё встроено через package.preload.

Проверка:

    builder.exe --version
    builder.exe --help
    builder.exe --new MyGame --all --build

## Версии Lua

lua-to-exe использует srlua под капотом. Доступные версии:

- 5.1.5-64  встроена
- 5.4.6-64  встроена
- 5.5.0-64  может потребовать ручной установки

Pluto 0.12.x основан на Lua 5.4 → --lua-version 5.4.6-64 работает из коробки.

Pluto 0.13+ основан на Lua 5.5 → билдер попробует скачать srlua из oAGoulart/srlua-vc. Если не удастся — используйте --lua-version 5.4.6-64 или откатитесь на Pluto 0.12.x.

## bad header in precompiled chunk

Эта ошибка означает конфликт версий байт-кода. Причины:

1. .luac скомпилирован под Lua 5.5, а srlua использует Lua 5.4
2. Или наоборот

Решение:

    # проверить версию Pluto
    pluto -v

    # принудительно указать версию
    pluto build.pluto --exe --lua-version 5.4.6-64

Если это не помогает — ваш Pluto основан на 5.5, а srlua для 5.5 недоступен. Установите Pluto 0.12.x (Lua 5.4) — всё заработает.

## Как это работает

1. --self-exe собирает build_bundled.pluto (все модули в package.preload)
2. plutoc компилирует → plutoc.out (байт-код)
3. lua-to-exe переименовывает в plutoc.out.lua и упаковывает через srlua в .exe
4. Интерпретатор Lua встраивается внутрь .exe

## Размер .exe

Обычно 200–400 КБ — интерпретатор Lua + байт-код вашего проекта.

## Автономность

Готовый .exe не требует:

- pluto в PATH
- lib/ рядом
- python на целевой машине

Всё внутри.