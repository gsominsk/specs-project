# State

**Last updated:** 2026-04-08
**Phase:** Project initialized

## Decisions

- **Stack:** NestJS + TypeScript + PostgreSQL + Redis — chosen based on job market reference (djinni.co/jobs/814738)
- **Rate:** $35/h (senior fullstack, UA market)
- **MVP scope:** 5 modules — auth, price aggregation, search, favourites + infra/security
- **Adapter pattern** for external APIs — allows adding new providers without touching core logic
- **Architecture:** Layered monolith (NestJS modules). No microservices until pain is proven
- **Hosting:** Single VPS, nginx as reverse proxy + TLS termination (Let's Encrypt)
- **Security in MVP:** Rate limiting on auth endpoints (Redis-backed, per-IP), input validation (class-validator), structured logging without PII — these are MVP, not deferred
- **CI/CD:** GitHub Actions (lint + test gate on PR), manual deploy to VPS for MVP
- **OWASP hardening:** Deferred to Post-MVP (full audit pass, per-user rate limiting on search/favourites)

## Blockers

None.

## Deferred Ideas

- Price alerts / notifications
- ML price prediction
- Multi-currency

## Lessons

None yet.
