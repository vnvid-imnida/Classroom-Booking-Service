# Classroom Booking Service

A classroom booking service for Peter the Great St. Petersburg Polytechnic University (SPbPU). Students and staff can search for a free room, send a booking request, and follow its status on the website or in Telegram. The timetable is kept in sync with the university schedule, so a room occupied by a class is not offered as free.

This is a team course project by Diana Safina and Maya Elich. The interface is in Russian.

## What it does

- register with an SPbPU email and confirm the address with a one-time code
- search for free rooms by building and time
- create, submit and cancel a booking request
- review requests as an administrator or dispatcher
- book from the website or from the Telegram bot
- receive an email or Telegram message when a request changes status, and a reminder 24 hours and 1 hour before the booking
- import class times from the RUZ schedule and cancel a manual booking if a class later appears in that room

## Services

| Path | Role | README |
|------|------|--------|
| `services/backend` | REST API, email and Telegram notifications | [README](services/backend/README.md) |
| `services/frontend` | Web interface, React and TypeScript | [README](services/frontend/README.md) |
| `services/telegram-frontend` | Telegram bot | [README](services/telegram-frontend/README.md) |
| `services/parser` | Syncs the RUZ timetable into bookings | [README](services/parser/README.md) |
| `services/auth` | Shared email-domain and role rules | [README](services/auth/README.md) |
| `services/notification` | Kafka consumer for notification experiments | [README](services/notification/README.md) |
| `services/message-generator` | Test Kafka producer, not used in normal operation | [README](services/message-generator/README.md) |

Status notifications are sent by the backend. The Go notification service listens to Kafka and is used for that pipeline and for tests. The backend does not publish booking events to Kafka.

Infrastructure in `docker-compose.yaml`: PostgreSQL, Redis, Kafka and ZooKeeper.

## Run with Docker

```bash
git clone https://github.com/vnvid-imnida/Classroom-Booking-Service.git
cd Classroom-Booking-Service
git checkout develop
cp .env.example .env
```

Fill in `TELEGRAM_BOT_TOKEN`, `SMTP_*` and `JWT_SECRET` in `.env`, then:

```bash
docker compose up -d --build
```

| Service | URL |
|---------|-----|
| Backend API | http://localhost:8083/health |
| Parser (RUZ) | http://localhost:8082/health |
| Notification | http://localhost:8084/health |
| Telegram bot health | http://localhost:8090/health |
| Kafka UI | http://localhost:8080 |

The web interface is started separately. See [services/frontend/README.md](services/frontend/README.md).

## Useful commands

```bash
docker compose up -d
docker compose ps
docker compose logs -f backend
docker compose up -d --build backend telegram parser
```

The test Kafka generator is optional:

```bash
docker compose --profile generator up --build generator
```

## Repository layout

```text
services/    microservices and the shared auth module
database/    schema and migrations
docs/        API contract and bot login notes
.github/     issue and pull request templates
scripts/     local start scripts
```

Team process notes are in [GIT_WORKFLOW.md](GIT_WORKFLOW.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md). The API contract is in [docs/api-contract.md](docs/api-contract.md). Bot login is described in [docs/BOT_LOGIN.md](docs/BOT_LOGIN.md).
