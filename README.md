# FixForward Notification Service

The Notification Service is responsible for recording and delivering notifications to FixForward customers, service providers and technicians. Its planned capabilities include asynchronous event consumption, email and in-app notifications, templates, delivery tracking and retry handling.

This repository is being developed according to Raja's Individual Development Plan (R7).

## Technology baseline

- Java 21
- Spring Boot 4.2.0
- Maven
- Spring MVC and Spring Boot Actuator
- Spring Data JPA
- PostgreSQL
- Flyway database migrations
- Spring AMQP / RabbitMQ
- Jakarta Bean Validation

## Prerequisites

- JDK 21
- Apache Maven 3.9 or later
- Shared FixForward PostgreSQL infrastructure running locally, or an accessible PostgreSQL instance
- Shared FixForward RabbitMQ infrastructure running locally, or an accessible RabbitMQ broker

## Database configuration

The Notification Service uses its own PostgreSQL database. It must not connect to another microservice's database.

| Environment variable | Default | Purpose |
|---|---|---|
| DB_URL | jdbc:postgresql://localhost:5432/notification_db | Notification database JDBC URL |
| DB_USERNAME | notification_user | Dedicated database user |
| DB_PASSWORD | empty | Dedicated database password |
| SERVER_PORT | 8080 | HTTP server port |

Provision the `notification_db` database and `notification_user` role in the shared PostgreSQL instance using the project's infrastructure/database provisioning procedure. Grant that user access only to the Notification Service database and its required schema objects. Supply the credentials through the local environment; do not commit passwords or .env files.

Flyway is enabled and scans `classpath:db/migration`. Hibernate uses `ddl-auto=validate`; it does not create or modify the schema. Migration `V1__create_notifications_table.sql` creates the notification persistence schema.

## Notification persistence model (R7.3)

The `notifications` table stores:
- A UUID notification ID and UUID recipient ID, with a recipient type discriminator. Recipient IDs are owned by other services; there are deliberately no cross-service foreign keys.
- Notification type, channel, title, message and lifecycle status.
- Optional source event ID and correlation ID for tracing.
- An optional unique `deduplication_key`. Event handling should populate this with a stable event/recipient/notification-purpose identity when idempotent creation is required. A source event can legitimately produce more than one notification, so source event ID alone is not constrained to be unique.
- Creation, delivery and read timestamps.

Enum values are stored as strings and constrained by the database migration. Initial values are:
- Recipient types: `CUSTOMER`, `PROVIDER`, `TECHNICIAN`, `ADMIN`
- Notification types: `BOOKING_UPDATE`, `REPAIR_JOB_UPDATE`, `AI_ASSESSMENT_UPDATE`, `GENERAL`
- Channels: `IN_APP`, `EMAIL`
- Statuses: `PENDING`, `SENT`, `DELIVERED`, `READ`, `FAILED`

The repository supports recipient notification history and lookup by deduplication key.

## RabbitMQ consumer topology (R7.4)

The Notification Service consumes from the shared durable topic exchange `fixforward.events`. It declares and owns its own durable queue and dead-letter queue; it does not declare, bind or modify queues owned by other services.

| Element | Name |
|---|---|
| Main exchange | `fixforward.events` (durable topic) |
| Notification queue | `fixforward.notification-service.events` (durable) |
| Dead-letter exchange | `fixforward.events.dlx` (durable direct) |
| Dead-letter queue | `fixforward.notification-service.events.dlq` (durable) |
| Dead-letter routing key | `notification-service.events.dead` |

The AI queue `fixforward.notification-service.events` binds only to:
- `ai.repair-assessment.completed.v1`
- `ai.repair-assessment.failed.v1`

The repair-job consumer has a separate durable queue, `fixforward.notification-service.repair-job-status`, bound only to `repair-job.status-changed.v1`. Its dead-letter queue is `fixforward.notification-service.repair-job-status.dlq` with routing key `notification-service.repair-job-status.dead`. This separation prevents the repair-job listener from consuming AI events.

The AI assessment routes and envelope follow the canonical J2.5–J2.7 contract in the infrastructure repository. The repair-job route follows the Booking and Job Service R6.11 event contract. R7.5 introduces event-specific payload parsing and schema validation. Recipient resolution and live message consumption remain gated on the jointly agreed recipient-identity contract; R7.4 does not acknowledge or discard messages through placeholder handlers.

### RabbitMQ environment variables

| Variable | Default | Purpose |
|---|---|---|
| RABBITMQ_HOST | localhost | Broker host |
| RABBITMQ_PORT | 5672 | Broker AMQP port |
| RABBITMQ_USERNAME | guest | Broker username |
| RABBITMQ_PASSWORD | guest | Broker password |
| RABBITMQ_LISTENER_AUTO_STARTUP | false | Enables listener containers when safe event handlers are available |

The listener auto-startup remains disabled by default; set `RABBITMQ_LISTENER_AUTO_STARTUP=true` in the deployment environment after broker connectivity and queue declarations are verified. The RepairJobStatusChanged parser supports flat v1 customer-only payloads and v2 payloads with optional `providerId` and `technicianId`. The listener writes one deduplicated in-app `REPAIR_JOB_UPDATE` notification for each recipient present and acknowledges only after the transactional handler returns. Permanently invalid payloads are dead-lettered without retry. Transient persistence failures are sent to the durable repair-job retry queue, which applies a 5-second TTL before routing the event back to the repair-job queue. The listener permits three delayed retries; after the retry budget is exhausted, the event is rejected to the repair-job dead-letter queue. If retry publication itself fails, the original delivery is requeued so it is not acknowledged and lost. The retry count is carried in the `x-notification-retry-count` message header. The AI routes remain buffered on their separate queue and are not consumed by this listener.

## Run locally

From the repository root:

    mvn spring-boot:run

The application listens on port 8080 by default. Override it with SERVER_PORT. A reachable Notification Service PostgreSQL database and valid DB credentials are required. RabbitMQ topology declarations require a reachable broker; set its connection variables as described above.

## Verify

Run the test suite:

    mvn clean test

The test profile uses an isolated in-memory H2 database in PostgreSQL compatibility mode. Flyway applies the real versioned migration and Hibernate validates the resulting schema. Topology declaration tests validate the configured exchange, queues, bindings and dead-letter arguments without requiring a running RabbitMQ broker. These H2 tests are not a substitute for running the database migration against PostgreSQL or checking broker declarations against the shared RabbitMQ instance.

Check application health after startup:

    GET http://localhost:8080/actuator/health

## Event integration boundary

The Notification Service owns its notification database, queues, bindings and dead-letter queues. It consumes shared events; it does not access another microservice's database or reuse another consumer's queue. For RepairJobStatusChanged v1, `customerId` is the recipient. Version 2 additionally supports optional `providerId` and `technicianId`; each present recipient receives a separately deduplicated in-app notification. Event IDs provide at-least-once delivery deduplication.

## Configuration and secrets

Runtime-specific values must be supplied through environment variables. Never commit credentials, tokens or local .env files.


## Event payload handling (R7.5)

The event parser preserves the documented wire-format differences:
- AI assessment events use `eventName`, `producer`, `correlationId` and nested `data`, as defined by J2.5–J2.7.
- Repair job status events use `eventType` and the flat R6.11 payload.

AI assessment events currently use schema version 1. RepairJobStatusChanged supports schema versions 1 and 2; parsing validates the customer UUID and any optional provider/technician UUIDs. The handler creates recipient-specific notifications transactionally.

Verification: `RepairJobStatusChangedRabbitMqIT` verifies real RabbitMQ delivery and customer deduplication. Booking's cross-service E2E workflow additionally verifies a v2 status event produces deduplicated customer, provider, and technician in-app notifications.

### Recipient identity scope

For RepairJobStatusChanged, `customerId` maps to `RecipientType.CUSTOMER`; in v2, optional `providerId` and `technicianId` map to their corresponding recipient types. Missing recipient IDs are not inferred from repair request, task, booking or job IDs. The AI assessment producer contracts still lack an agreed notification recipient mapping; their routes remain isolated and unconsumed.


## Email delivery and templates (R7.6 / R7.8)

Email delivery uses Spring Mail and Thymeleaf. SMTP is opt-in and must be configured through environment variables; no credentials or provider-specific secrets belong in source control.

| Environment variable | Default | Purpose |
|---|---|---|
| `NOTIFICATION_EMAIL_ENABLED` | `false` | Enables the email sender and delivery service |
| `SMTP_HOST` | `localhost` | SMTP server |
| `SMTP_PORT` | `25` | SMTP port |
| `SMTP_USERNAME` | empty | SMTP username when authentication is enabled |
| `SMTP_PASSWORD` | empty | SMTP password when authentication is enabled |
| `SMTP_AUTH` | `false` | Enables SMTP authentication |
| `SMTP_STARTTLS` | `false` | Enables STARTTLS |
| `NOTIFICATION_EMAIL_FROM` | `no-reply@fixforward.local` | Sender address |

The email sender renders a template selected by notification type:
- `REPAIR_JOB_UPDATE` → `templates/email/repair-job-update.html`
- `BOOKING_UPDATE` → `templates/email/booking-update.html`
- `AI_ASSESSMENT_UPDATE` → `templates/email/ai-assessment-update.html`
- `GENERAL` → `templates/email/general.html`

Template variables are escaped by Thymeleaf's `th:text`; notification title and message are not inserted as unescaped HTML. The delivery service accepts the recipient email address as an explicit argument and sends only notifications whose channel is `EMAIL`.

Verification: `EmailNotificationDeliveryRealSmtpIT` runs a real local SMTP server, sends an
email through `EmailNotificationDeliveryService`, checks the received message and recipient,
and verifies that the persisted notification status and attempt metadata become `SENT`.
The test uses GreenMail inside Maven `verify`; no external SMTP credentials are required.

### Recipient-address integration boundary

The RepairJobStatusChanged event carries recipient IDs, not email addresses. The Notification Service must not derive an address from a UUID or query another service's database. Email delivery requires an approved, authenticated recipient-contact lookup contract. Provider and technician IDs are present in v2 for in-app delivery; email eligibility still depends on contact resolution.

## Delivery status tracking (R7.9)

The notification record tracks:
- `PENDING` before a delivery attempt;
- `SENT` after the SMTP server accepts the message (this is not proof of final mailbox delivery);
- `DELIVERED` when the channel provides a delivery confirmation, or when an in-app notification is committed to the inbox;
- `READ` when an in-app notification is read;
- `FAILED` when a delivery attempt fails.

The schema records `attempt_count`, `last_attempt_at`, `sent_at`, `delivered_at` and a bounded `failure_reason`. SMTP failures are recorded without persisting raw exception messages or credentials. The SMTP adapter does not claim a message is `DELIVERED` merely because SMTP accepted it.

Run `mvn clean verify` to validate the Flyway migrations, email template selection, SMTP adapter and delivery status transitions.

## In-app notification API (R7.7)

The notification API requires a valid Identity Service customer access token. The token must contain `userId` and `ROLE_CUSTOMER`; Notification Service validates the configured issuer, audience and JWKS key set.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/notifications` | List the authenticated customer's notifications, newest first |
| GET | `/api/v1/notifications/{id}` | Get one notification owned by the authenticated customer |
| PATCH | `/api/v1/notifications/{id}/read` | Mark an owned in-app notification read |

The API returns `404` for a notification that does not belong to the authenticated customer so that notification existence is not disclosed. Email notifications cannot be marked read.

Example:

```http
GET /api/v1/notifications
Authorization: Bearer <customer-access-token>
```

## Docker deployment

The repository includes a multi-stage non-root Dockerfile and a Compose stack with PostgreSQL, RabbitMQ and Notification Service.

Copy `.env.example` to `.env`, replace the placeholder passwords, and configure the customer JWT issuer, audience and JWKS URI. The local stack publishes:

- Notification Service: `http://localhost:8088`
- PostgreSQL: `localhost:55438`
- RabbitMQ AMQP: `localhost:5673`
- RabbitMQ management: `http://localhost:15673`

Run:

```powershell
docker compose --env-file .env.example up --build --detach
Invoke-RestMethod http://localhost:8088/actuator/health/readiness
```

The Compose stack enables RabbitMQ listener startup and declares the Notification Service topology. Identity Service must be reachable at `CUSTOMER_JWT_JWKS_URI` for API authentication. SMTP remains disabled unless `NOTIFICATION_EMAIL_ENABLED=true` and the SMTP variables are configured.
