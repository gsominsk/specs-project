# Roadmap

**Current Milestone:** MVP
**Status:** Planning

---

## MVP — Core Backend

**Goal:** Fully functional backend with auth, price aggregation, search, and favourites. Deployable via Docker.
**Target:** First shippable version

### Features

**JWT Authentication** — PLANNED

- POST /auth/register (email + password, hashed)
- POST /auth/login (returns access + refresh tokens)
- POST /auth/refresh (rotate refresh token)
- Route guards via NestJS decorators

**External API Integration (Price Aggregation)** — PLANNED

- Adapter pattern: one interface, multiple provider implementations
- Integration with ≥1 real travel/hotel price API
- Background fetch with Redis cache (TTL-based)
- Error handling, retry logic, timeout management

**Search + Filters** — PLANNED

- GET /search?destination=&checkin=&checkout=&min_price=&max_price=&rating=
- PostgreSQL full-text search or query builder filters
- Pagination (cursor or offset)
- Sorting by price / rating / relevance

**Favourites (Wishlist)** — PLANNED

- POST /favourites/:itemId — add
- DELETE /favourites/:itemId — remove
- GET /favourites — list for authenticated user
- Tied to user session (JWT required)

**Infrastructure & Security** — PLANNED

- Docker + docker-compose (app + postgres + redis)
- nginx reverse proxy: TLS (Let's Encrypt), security headers (HSTS, X-Frame-Options, CSP), rate limiting on `/auth/*` endpoints
- Environment config via `.env` (no secrets in code or config files)
- Structured JSON logging with correlation ID; no PII in log output
- Rate limiting on auth endpoints (per-IP, Redis-backed) — MVP requirement, not deferred
- Input validation on all endpoints (class-validator); deny by default on auth guards
- GitHub Actions CI: lint + test gate on PR
- Unit tests per module; e2e tests for auth and search flows

---

## Post-MVP — Extended Platform

**Goal:** Production hardening + additional integrations

### Features

**Event-Driven Architecture** — PLANNED

- RabbitMQ or Kafka for async price update events
- Background workers for aggregation

**Admin Panel API** — PLANNED

- User management endpoints
- Provider management (enable/disable API sources)

**Payment Integration** — PLANNED

- Stripe subscription or one-time payment
- Webhook handling
- Subscription lifecycle (rebilling, dunning)

**Analytics Integrations** — PLANNED

- Event tracking for search/click/book actions
- Integration with third-party analytics platform

**Security Hardening (Post-MVP)** — PLANNED

- OWASP audit pass (injection, broken auth, data exposure, misconfiguration)
- Per-user rate limiting on search/favourites endpoints (MVP covers auth only)
- Dependency vulnerability audit (`npm audit`), block on critical CVEs in CI

---

## Future Considerations

- Multi-currency support
- Price alerts (notify user when price drops)
- ML-based price prediction layer

---

## Estimates

> Methodology: [estimates.md](../references/estimates.md) (in skill references)

### MVP (~5 modules + infra/security/CI)

Scope now includes: auth, aggregation, search, favourites + nginx/TLS, rate limiting (auth endpoints), structured logging, GitHub Actions CI.

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Effort** | 142h / ~18 days | ~68h / ~8.5 days |
| **Dev cost** ($35/h) | $4,970 | $2,380 |
| **Claude API cost** | — | ~$850 |
| **Total** | **$4,970** | **~$3,230** |
| **AI efficiency** | baseline | ~2x faster, ~35% cheaper |

### Full Scope (MVP + Post-MVP)

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Effort** | 234h / ~29 days | ~118h / ~15 days |
| **Dev cost** ($35/h) | $8,190 | $4,130 |
| **Claude API cost** | — | ~$1,475 |
| **Total** | **$8,190** | **~$5,605** |
| **AI efficiency** | baseline | ~2x faster, ~32% cheaper |

> - 1 working day = 8h
> - AI estimates reflect real clock-time with Claude (faster than manual)
> - Claude API cost ~$100/day of active AI-assisted work (real-world observation)
> - Dev rate: $35/h (adjust to your market)
