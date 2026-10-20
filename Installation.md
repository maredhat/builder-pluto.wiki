# Установка

## Требования

- Windows 10/11 — обязательно
- Pluto — обязательно (pluto и plutoc в PATH)
- Python 3.8+ — только для --exe / --self-exe

## Проверка окружения

    pluto -v
    plutoc -v
    python --version

Если что-то не найдено:

- Pluto — скачать с github.com/PlutoLang/Pluto/releases, добавить папку с pluto.exe в PATH
- Python — python.org/downloads, при установке отметить «Add Python to PATH»

## Клонирование билдера

    git clone https://github.com/yourname/pluto-builder.git
    cd pluto-builder

Или скачать ZIP с GitHub и распаковать.

## Проверка

    pluto build.pluto --check

Ожидаемый вывод:

    PLUTO BUILDER · check
      ✓ pluto
      ✓ plutoc: глобальный (PATH)
      ! pluto-language-server не найден — запустите --get-lsp
      ✓ python: Python 3.11.4

## Что дальше

Перейдите к разделу Quick-Start.