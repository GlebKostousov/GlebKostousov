# Python Backend и автоматизация

Разрабатываю сервисы на Python и автоматизирую процессы, которые до этого вели вручную.

**[ТАКТ](https://github.com/GlebKostousov/takt-showcase)** помогает планировать смены, находить замену и сверять рабочие часы. Веду продукт один, от проектирования до эксплуатации. В инженерной витрине разобрал [изоляцию данных компаний в PostgreSQL](https://github.com/GlebKostousov/takt-showcase/blob/main/adr/0001-multitenancy-schema-per-tenant.md) и [фоновую обработку через NATS JetStream](https://github.com/GlebKostousov/takt-showcase/blob/main/adr/0002-messaging-nats-jetstream.md).

**[Nebus Payments](https://github.com/GlebKostousov/nebus-payments)** — тестовый сервис обработки платежей. Шлюз эмулируется. Сервис хранит состояние в PostgreSQL, передаёт задачи через RabbitMQ и повторяет доставку уведомлений при сбоях.
