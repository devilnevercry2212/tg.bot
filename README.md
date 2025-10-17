# Telegram Bot для сбора заявок

Telegram бот для сбора заявок от пользователей с отправкой в канал.

## Функции

- Сбор данных пользователя (имя, город, телефон)
- Отправка заявок в Telegram канал
- Редактирование заявок при получении дополнительных сообщений
- Поддержка webhook для production

## Установка

1. Установите зависимости:
```bash
pip install -r requirements.txt
```

2. Запустите бота:
```bash
python bot.py
```

## Конфигурация

- `TOKEN` - токен бота от @BotFather
- `CHAT_ID` - ID канала для отправки заявок
- `WEBHOOK_URL` - URL для webhook (для production)

## Деплой на Render

1. Подключите GitHub репозиторий
2. Укажите:
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `python bot.py`
   - Environment Variables: `WEBHOOK_URL`, `PORT`