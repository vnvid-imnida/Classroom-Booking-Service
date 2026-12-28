# Message generator (`services/message-generator`)

A test Kafka producer. It sends fake booking and timetable events to the topics used by the notification service.

Compose service: `generator`. It starts only with the `generator` profile.

## Purpose

- Check the `notification-service` consumer without the real backend
- Show the Kafka-to-notification path

This service is not part of normal operation. Live status notifications are sent by the backend.

## Events

It generates messages for the topic schema (`booking.created`, `booking.updated`, `booking.cancelled` and others) with test `user_id`, `telegram_id` and time slots between classes.

## Run

```bash
docker compose --profile generator up --build generator

docker compose --profile generator run --rm generator
```

Environment: `KAFKA_BOOTSTRAP_SERVERS`. In Compose this is `kafka:9092`.

Before a run, `notification-service` should be up. If Telegram sending is needed, set `TELEGRAM_ENABLED=true` and a valid token.
