# Handoff notes

See `docs/ДОМАШНЕЕ_ЗАДАНИЕ.md` for the full Russian package.

Short start for a new specialist:

1. Read Project Overview, scheme, risks.
2. Import both workflows.
3. Create credentials in n8n. Do not paste tokens into chat or Git.
4. Check a successful Telegram reply.
5. Force one error and confirm a new row in `log_tg` plus a Telegram alert.

Known debts:

- local n8n + ngrok, not a permanent server
- reply Chat ID was fixed to one personal dialog
- Error Trigger logs only failures
- log header has a typo: `timeslamp`
