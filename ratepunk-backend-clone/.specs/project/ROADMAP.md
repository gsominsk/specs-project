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

**Infrastructure** — PLANNED

- Docker + docker-compose (app + postgres + redis)
- Environment config via `.env`
- Unit tests per module
- e2e tests for auth and search flows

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

**Rate Limiting & Security Hardening** — PLANNED

- Per-user and per-IP rate limiting (Redis-backed)
- Input sanitization, OWASP basics

---

## Future Considerations

- Multi-currency support
- Price alerts (notify user when price drops)
- ML-based price prediction layer

---

## Estimates

> Methodology: [estimates.md](../references/estimates.md) (in skill references)

### MVP (~4 core modules + infra)

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Effort** | 142h / 17.5 days | ~72h / ~9 days |
| **Dev cost** ($35/h) | $4,970 | $2,520 |
| **Claude API cost** | — | ~$900 |
| **Total** | **$4,970** | **~$3,420** |
| **AI efficiency** | baseline | ~2x faster, ~31% cheaper |

### Full Scope (MVP + Post-MVP)

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Effort** | 234h / 29.5 days | ~120h / ~15 days |
| **Dev cost** ($35/h) | $8,190 | $4,200 |
| **Claude API cost** | — | ~$1,500 |
| **Total** | **$8,190** | **~$5,700** |
| **AI efficiency** | baseline | ~2x faster, ~30% cheaper |

> - 1 working day = 8h
> - AI estimates reflect real clock-time with Claude (faster than manual)
> - Claude API cost ~$100/day of active AI-assisted work (real-world observation)
> - Dev rate: $35/h (adjust to your market)
