# OSINT SNG Bot (Railway Ready)

Готовая папка для деплоя в Railway.

## Что сделать

1. Залей содержимое этой папки в отдельный GitHub-репозиторий.
2. В Railway создай новый проект `Deploy from GitHub repo`.
3. В `Variables` добавь:
   - `BOT_TOKEN=...`
   - `REQUEST_TIMEOUT=12` (опционально)
   - `PROXY_URL=` (опционально; для Railway обычно не нужен)
4. Нажми Deploy.

## Запуск

- Команда старта уже задана:
  - `python bot.py`
- Также добавлен `Procfile`:
  - `worker: python bot.py`

## Важно

- Не коммить `.env` с токеном.
- Если токен уже где-то светился, перевыпусти его в BotFather.
