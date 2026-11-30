# BankingMicroservicesPractice

A small "Mini Bank" microservices project for learning and interview demos.
Reference implementation (more complete): `~/Documents/Projects/JavaModernMicroservices/banking-platform`
(see its `documentation/` folder, one doc per phase).

## How we work
- The user writes the code; Claude guides one step at a time, explains the why, and reviews.
- Keep answers short and structured. Explain important Java annotations and Angular concepts.
- One git commit per step.

## Architecture
```
Angular → API Gateway :8080 (JWT from Keycloak)
            ├─► account-service  :8081 → account_db
            └─► transfer-service :8082 → transfer_db
                    ├─HTTP─► account-service
                    └─Kafka─► notification-service (logs messages)
```

## Versions
- Java 21, Spring Boot 4.1.3, Spring Cloud 2026.0.0 (Boot 4.2 not yet supported by Spring Cloud)
- Maven multi-module: parent `com.minibank:banking-microservices-practice`, base package `com.minibank.<service>`

## Plan
| Step | Build | Status |
|---|---|---|
| 1 | Parent pom + account-service skeleton (actuator health) | in progress |
| 2 | Postgres via Docker Compose | |
| 3 | Account entity, Flyway, REST API, `@Version`, DB constraints | |
| 4 | Keycloak + JWT security, ownership checks | |
| 5 | API Gateway (routing, security, rate limit) | |
| 6 | transfer-service → account-service (HTTP interface, timeouts) | |
| 7 | Kafka + outbox + notification-service (idempotent consumer) | |
| 8 | Resilience4j (retry, circuit breaker) | |
| 9 | Angular frontend (login, interceptor, guard) | |
| 10 | Dockerfile + full docker compose | |
