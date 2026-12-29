# Карманный Telegram-бот на n8n

Приватный пакет передачи учебного Telegram AI-бота.

Бот принимает сообщение в Telegram, отправляет его в AI Agent и возвращает ответ в чат. Сбои пишутся в Google Таблицу и дублируются владельцу в Telegram.

## Что внутри

- `docs/описание проекта.md` — полный пакет handoff: обзор, схема, промпты, метрики, риски, инструкции
- `docs/PROMPT_GUIDE.md` — краткий гид по промптам
- `docs/HANDOFF.md` — короткий старт для нового специалиста
- `workflows/` — шаблоны n8n без токенов и паролей
- `screenshots/` — скриншоты основного сценария и error workflow
- `.env.example` — только имена секретов; реальные значения в Git не кладутся

## Секреты

В репозитории не должно быть:

- токена Telegram-бота
- ключа OpenAI
- Google OAuth client secret или refresh token
- пароля владельца n8n
- encryption key n8n

Credentials создаются в n8n после импорта.

## Импорт

1. Открыть n8n.
2. Импортировать `workflows/telegram-pocket-assistant.json`.
3. Импортировать `workflows/error-trigger-logging.json`.
4. Подключить credentials Telegram, OpenAI и Google Sheets.
5. В настройках основного workflow указать error workflow.
6. Активировать оба сценария и отправить боту тестовое сообщение.


