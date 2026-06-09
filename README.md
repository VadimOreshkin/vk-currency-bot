# VK Currency Bot

## Description

VK bot for currency conversion (RUB, USD, EUR). Built with VK Long Poll API.

## Quick Start

```bash
git clone https://github.com/VadimOreshkin/vk-currency-bot.git
cd vk-currency-bot
pip install vk-api
```

Create `config.py`:
```python
TOKEN = "your_vk_group_token"
```

Run:
```bash
python bot.py
```

## Commands

| Command | Description |
|---------|-------------|
| `/start` or `/help` | Show help |
| `/values` | List currencies |
| `<from> <to> <amount>` | Convert (e.g., `евро доллар 100`) |

## Project Structure

```
├── bot.py          # Main logic
├── config.py       # VK token
├── extensions.py   # Converter & exceptions
```

## Configuration

Get VK token:
1. Create VK group
2. Manage → API → Create token
3. Enable messages permission

## License

MIT © [Vadim Oreshkin]

---

# VK Бот-конвертер валют

## Описание

VK бот для конвертации валют (RUB, USD, EUR). Работает через VK Long Poll API.

## Быстрый старт

```bash
git clone https://github.com/VadimOreshkin/vk-currency-bot.git
cd vk-currency-bot
pip install vk-api
```

Создайте `config.py`:
```python
TOKEN = "токен_группы_vk"
```

Запуск:
```bash
python bot.py
```

## Команды

| Команда | Описание |
|---------|----------|
| `/start` или `/help` | Показать справку |
| `/values` | Список валют |
| `<откуда> <куда> <количество>` | Конвертация (например, `евро доллар 100`) |

## Структура проекта

```
├── bot.py          # Основная логика
├── config.py       # VK токен
├── extensions.py   # Конвертер и исключения
```

## Настройка

Как получить токен VK:
1. Создайте группу VK
2. Управление → Работа с API → Создать ключ
3. Разрешите доступ к сообщениям

## Лицензия

MIT © [Vadim Oreshkin]