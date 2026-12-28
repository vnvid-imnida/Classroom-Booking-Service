# Telegram bot (`services/telegram-frontend`)

An aiogram bot for booking: sign-in, requests, the personal cabinet and moderation. Booking rules stay in the backend API.

Health port: **8090**. Compose service: `telegram`.

Login details are in [`docs/BOT_LOGIN.md`](../../docs/BOT_LOGIN.md).

## Features

- Registration and login through the same `/api/v1/auth/*` endpoints as the website
- Link Telegram with email and password, or with `/start link_<token>`
- Search for free rooms and submit a request
- Personal cabinet: active and archived bookings, cancel
- Request moderation for admin and dispatcher roles
- Sunday bookings are rejected, as on the website

## Structure

```text
main.py                 bot and /health
bot/config.py           environment
bot/api/client.py       HTTP calls to the backend
bot/handlers/           booking, cabinet, moderation, common
bot/middleware/auth.py  checks that telegram_id is linked
bot/keyboards.py
bot/states.py           FSM
```

The Docker build context is `./services`, so the bot can use the `auth` package for domains and messages.

## Environment

| Variable | Purpose |
|----------|---------|
| `TELEGRAM_BOT_TOKEN` | Token from @BotFather, required |
| `BACKEND_URL` | API address. In Compose: `http://backend:8083` |
| `FRONTEND_URL` | Website link shown during registration |
| `SERVICE_PORT` | Health port, default `8090` |

## Run

```bash
docker compose up -d --build telegram
```

For local bot work, start the backend first, then:

```bash
cd services/telegram-frontend
python main.py
```

Bot commands: `/start`, `/login`, `/logout`, `/help`.

## Notes

- Proxy variables such as `HTTP_PROXY` are cleared at startup. Otherwise calls to `api.telegram.org` and to localhost fail.
- Status notifications are sent by the backend (`telegram_utils`), not by this bot.
