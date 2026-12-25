# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Upgraded to Spring Boot 4.2.1, Java 25, springdoc 3.3.1 and Resilience4j 2.4.0 (Boot 4 starter)
- Updated container images: Temurin 25, PostgreSQL 18, RabbitMQ 4.4, Redis 8.12, Prometheus 3.17, Grafana 13.4

### Added
- Initial project scaffold with Spring Boot 3.2 and Java 21
- User CRUD REST API (`/api/v1/users`) with pagination
- Bean Validation with custom `@ValidEmail` annotation
- Global exception handler returning consistent `ErrorResponse` envelope
- Spring Cache (Caffeine) on `UserService`
- Async `NotificationService` with dedicated thread pool
- MDC logging filter for per-request correlation IDs
- Custom Actuator `HealthIndicator`
- Spring Security config (stateless, JWT-ready)
- OpenAPI / Swagger UI via springdoc
- Multi-stage layered Dockerfile
- `docker-compose.yml` with Postgres and health checks
- Dev / prod Spring profiles
- Unit, controller-slice, and repository-slice tests
