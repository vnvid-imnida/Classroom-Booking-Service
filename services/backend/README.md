# Backend (`services/backend`)

The REST API for classroom booking. The website and the Telegram bot both call this service.

Port: **8083**. Compose service: `backend`.

## Features

- Registration, email verification code, login with JWT, and Telegram linking (`X-Telegram-Id`)
- Buildings, rooms, free-slot search and occupancy
- Booking requests: create, submit, cancel, and approve or reject
- Personal cabinet with the user's requests and bookings
- Admin create and soft-delete of rooms
- Email (SMTP) and Telegram messages when a request changes status, plus reminders 24 hours and 1 hour before the booking

Domain and role rules are in [`services/auth`](../auth/README.md). The API contract is in [`docs/api-contract.md`](../../docs/api-contract.md).

## Files

| File | Purpose |
|------|---------|
| `app.py` | FastAPI routes |
| `main.py` | uvicorn entry point |
| `db.py` | PostgreSQL access |
| `auth_utils.py` | JWT and bcrypt |
| `email_utils.py` / `email_verification.py` | SMTP and verification codes |
| `telegram_utils.py` | Telegram `sendMessage` |
| `booking_notify.py` | Status messages and the reminder loop |
| `captcha_utils.py` | Cloudflare Turnstile |

The Docker build context is `./services`, so the image can import the `auth` package.

## Environment

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | PostgreSQL |
| `JWT_SECRET` | JWT secret |
| `TELEGRAM_BOT_TOKEN` | Bot token used for notifications |
| `TELEGRAM_NOTIFY_ENABLED` | `true` or `false`, default `true` |
| `EMAIL_ENABLED`, `SMTP_*` | Mail for codes and booking notifications |
| `TURNSTILE_SECRET_KEY` | Captcha on website registration |
| `BOOKING_REMINDER_POLL_SECONDS` | Reminder poll interval, default 60 |
| `LINK_TOKEN_TTL_MINUTES` | Lifetime of a Telegram link token |

## Run

```bash
docker compose up -d --build backend
curl http://localhost:8083/health
```

Without Docker, start PostgreSQL, set `DATABASE_URL`, then from `services/backend` with `PYTHONPATH` pointing at `services`:

```bash
python main.py
```

## Notifications

`booking_notify._deliver` sends email and/or Telegram using `users.email` and `users.telegram_id`. A reminder is marked as sent in `reminder_24h_sent_at` or `reminder_1h_sent_at` only after at least one channel succeeds.

The Go `notification` service listens to Kafka. The backend does not publish booking events there. Live status notifications are sent by the backend directly.
