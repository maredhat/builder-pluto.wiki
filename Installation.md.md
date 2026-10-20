# Установка

## Требования

| Компонент | Обязательно | Зачем |
|---|---|---|
| **Windows 10/11** | ✅ | Все команды используют `dir`, `xcopy`, `rmdir` |
| **Pluto** | ✅ | `pluto`, `plutoc` в `PATH` |
| **Python 3.8+** | ⚠️ только для `--exe` / `--self-exe` | Упаковка в `.exe` |

## Проверка окружения

```bash
pluto -v
plutoc -v
python --version