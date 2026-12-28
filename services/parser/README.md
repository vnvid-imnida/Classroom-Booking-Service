# Parser (`services/parser`)

Copies the SPbPU timetable from the RUZ API into `bookings` with `source=RUZ`, so free-slot search accounts for classes.

Port: **8082**. Compose service: `parser`.

## How it works

1. Reads buildings, rooms and lessons from `https://ruz.spbstu.ru/api/v1/ruz`.
2. Matches rooms to local `rooms` by building and room number.
3. Before writing a RUZ slot, cancels overlapping **ACTIVE MANUAL** bookings and notifies the organiser by email and/or Telegram.
4. Upserts RUZ bookings for `RUZ_SYNC_WEEKS` weeks. Sync runs on a timer and can also be started by hand.

The SYSTEM user from migration `012_system_user.sql` is used as `cancelled_by`.

## Files

| File | Purpose |
|------|---------|
| `main.py` | FastAPI: `/health`, `/sync` |
| `sync.py` | Sync flow |
| `ruz_client.py` | RUZ HTTP client |
| `db.py` | PostgreSQL upsert |
| `config.py` | Environment, including the repo-root `.env` |
| `notify.py` / `email_utils.py` / `telegram_utils.py` | Notifications after a manual booking is cancelled |

## HTTP

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | Status and last sync |
| GET | `/sync` | Whether a sync is running, and the last result |
| POST | `/sync` | Start a sync in the background. Optional body: `{"weeks": 3}` |
| POST | `/sync/run` | Run the sync in the request. For debugging; it can take minutes |

Returns `409` if a sync is already running.

## Environment

| Variable | Default | Purpose |
|----------|---------|---------|
| `DATABASE_URL` | local postgres | Booking database |
| `RUZ_BASE_URL` | `…/api/v1/ruz` | RUZ base URL |
| `RUZ_SYNC_WEEKS` | `3` | How many weeks to sync |
| `RUZ_SYNC_INTERVAL_SECONDS` | `3600` | Interval. `0` or less means manual sync only |
| `RUZ_REQUEST_DELAY_SEC` | `0.2` | Pause between RUZ requests |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_NOTIFY_ENABLED` | — | Telegram notice after an automatic cancellation |
| `EMAIL_ENABLED`, `SMTP_*` | — | The same notice by email |

## Run

```bash
docker compose up -d --build parser

curl http://localhost:8082/health
curl -X POST http://localhost:8082/sync
```
