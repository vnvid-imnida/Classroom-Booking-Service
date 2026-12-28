# Notification service (`services/notification`)

A Go service: it consumes Kafka messages, stores a notification in the database, and can send it to Telegram.

Port: **8084**. Compose service: `notification-service`.

## Role in the project

It listens to topics such as `booking.created`, `booking.updated`, `booking.cancelled`, `schedule.synced` and `schedule.conflict`.

Live booking notifications currently go another way: the backend sends email and Telegram directly (`booking_notify` and `telegram_utils`). This service is used for the Kafka pipeline and for load or integration checks. See [`message-generator`](../message-generator/README.md).

## Structure

```text
cmd/notification-service/main.go
internal/config/
internal/kafka/          consumer
internal/notification/   Manager and Telegram send
internal/database/
internal/models/
```

## HTTP

| Path | Purpose |
|------|---------|
| `GET /health` | Liveness |
| `GET /status` | Consumer state |
| `GET /metrics` | Simple metrics |

## Environment

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | PostgreSQL |
| `KAFKA_BOOTSTRAP_SERVERS` | Brokers |
| `KAFKA_GROUP_ID` | Consumer group |
| `KAFKA_TOPICS` | Comma-separated topic list |
| `TELEGRAM_BOT_TOKEN` | Bot token |
| `TELEGRAM_CHAT_ID` | Fallback chat for broadcast or debug |
| `TELEGRAM_ENABLED` | Enable Telegram sending |
| `REDIS_URL` | Redis |
| `MAX_RETRIES`, `MESSAGE_PROCESSING_TIMEOUT` | Processing limits |

## Run

```bash
docker compose up -d --build notification-service

curl http://localhost:8084/health
```

Kafka UI, when it is running: http://localhost:8080
