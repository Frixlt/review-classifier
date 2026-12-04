# Changelog

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/), проект придерживается [Semantic Versioning](https://semver.org/lang/ru/).

## [1.0.0] - 2026-12-04

### Added
- Микросервис на OpenJDK 25 LTS с Clean / Hexagonal архитектурой (`domain`, `application`, `adapters`, `infrastructure`).
- Многопоточный HTTP-сервер на базе JDK `HttpServer` и Virtual Threads (`POST /api/v1/reviews/classify`, `GET /health/live`, `GET /health/ready`, `GET /metrics`, `GET /actuator/prometheus`) с лимитом тела, семафором конкурентности и строгой JSON-валидацией без утечки ПДн в ответах `400`.
- Безопасная загрузка словаря весов (`data/sentiment_v1.json`) с проверкой SHA-256, лимитом размера (10 МБ) и реальным wall-clock дедлайном загрузки.
- Детерминированное маскирование ПДн (`PiiMasker`: `[PHONE]`, `[EMAIL]`, `[NAME]`) до скоринга, аудита и отправки в QA.
- Поддержка Runtime Fallback (`500` мс по `DEC-05`), локального durable outbox с `fsync`, карантином оборванного хвоста в `.corrupt`, асинхронными ретраями (`X-Idempotency-Key`) и контролем 15-минутного SLA.
- Конвейер качества: Spotless (`palantir-java-format`), Checkstyle, PMD, SpotBugs, `77` автоматизированных тестов JUnit 5 (`> 97%` покрытия строк ядра в JaCoCo), `Makefile`, multi-stage `Dockerfile` и GitHub Actions `CI Quality Gate`.
- Проектная документация (ПР-1 — ПР-3, ПР-6): `docs/layered-architecture.md`, `docs/openapi.yaml` (`3.0.3`), `docs/c4-container.md`, `docs/c4-component.md`, `docs/rationale.md`, `ADR-001..004`, диаграммы Mermaid, `CONTRIBUTING.md` и шаблон Pull Request.
