# Быстрый старт

## Создать проект

    pluto build.pluto --new "C:\Games\MyGame" --all --build --get-lsp

Что произойдёт:

1. Создастся структура папок (src/, lib/, bin/, tools/, .vscode/)
2. Сгенерируются шаблоны (main.pluto, README.md, pluto.json, .gitignore)
3. Скачаются LSP и plutoc в tools/lsp/
4. Настроится VS Code (.vscode/lsp-proxy.json)
5. Проект сразу соберётся

Результат:

    C:\Games\MyGame\
    ├── bin/                 ← собранный байт-код
    ├── src/
    │   └── main.pluto       ← точка входа
    ├── lib/                 ← ваши модули
    ├── tools/
    │   ├── build.bat        ← сборка в один клик
    │   ├── run.bat          ← собрать и запустить
    │   ├── watch.bat        ← автосборка
    │   ├── exe.bat          ← собрать .exe
    │   ├── get-lsp.bat      ← скачать LSP
    │   ├── lsp.bat          ← запустить LSP вручную
    │   ├── build.pluto      ← копия билдера
    │   ├── lib/             ← модули билдера
    │   └── lsp/             ← скачанный LSP + plutoc
    ├── .vscode/
    │   ├── settings.json
    │   └── lsp-proxy.json   ← автонастройка LSP
    ├── .gitignore
    ├── pluto.json
    └── README.md

## Открыть в VS Code

    code "C:\Games\MyGame"

LSP подхватится автоматически — файл .vscode/lsp-proxy.json уже указывает на локальный pluto-language-server.exe из tools/lsp/.

## Написать код

Откройте src/main.pluto и замените шаблон:

    print("Hello, Pluto!")

    for i = 1, 5 do
        print($"Line {i}")
    end

## Собрать и запустить

Из папки проекта:

    tools\build.bat
    tools\run.bat

Или из папки билдера:

    pluto build.pluto --build --dir "C:\Games\MyGame"
    pluto build.pluto --run   --dir "C:\Games\MyGame"

## Собрать .exe

    tools\exe.bat

Результат: C:\Games\MyGame\MyGame.exe — автономный файл.

## Что дальше

- Commands — полный справочник флагов
- Configuration — настройка pluto.json
- Building-EXE — тонкости упаковки