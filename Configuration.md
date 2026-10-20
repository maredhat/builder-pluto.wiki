# Конфигурация

## pluto.json

Главный конфиг проекта. Читается при --build, --run, --exe.

    {
      "name": "MyGame",
      "version": "0.1.0",
      "entry": "src/main.pluto",
      "src_dir": "src",
      "out_dir": "bin",
      "lib_dir": "lib",
      "target": "pluto"
    }

Поля:

- name     — имя проекта (для --exe), default: "project"
- version  — версия проекта, default: "0.1.0"
- entry    — точка входа для --run, default: "src/main.pluto"
- src_dir  — папка с .pluto исходниками, default: "src"
- out_dir  — папка для .luac, default: "bin"
- lib_dir  — папка с модулями, default: "lib"
- target   — целевая платформа (зарезервировано), default: "pluto"

Все поля опциональны — если файла нет, используются дефолты.

## Переопределение через флаги

    # собрать из другой папки
    pluto build.pluto --build --src other_src

    # собрать в другую папку
    pluto build.pluto --build --out other_bin

    # собрать конкретный проект (не переходя в него)
    pluto build.pluto --build --dir "C:\Games\MyGame"

## Приоритет источников

Для src_dir / out_dir:

1. Флаг --src / --out (наивысший)
2. pluto.json
3. Значение по умолчанию

Для --dir:

1. --dir (явно указан)
2. --new (если в этой же команде)
3. Текущая папка "."

## Переменные окружения

- PLUTO         — путь к pluto.exe (для .bat в tools/)
- PLUTO_BUILDER — путь к build.pluto (для .bat в tools/)

Пример:

    set PLUTO=C:\Tools\pluto.exe
    set PLUTO_BUILDER=C:\Tools\pluto-builder\build.pluto
    tools\build.bat

## Пример: несколько проектов из одного билдера

    # проект A
    pluto build.pluto --build --dir "C:\Games\ProjectA"

    # проект B
    pluto build.pluto --build --dir "C:\Games\ProjectB"

    # оба в одном скрипте

Не нужно копировать билдер в каждый проект — он работает через --dir.