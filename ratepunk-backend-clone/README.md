# ratepunk-backend-clone

> Backend-only estimate for a price-aggregation service similar to RatePunk: JWT auth, external API aggregation, search with filters, and favourites.

## What is this?

A spec and time/cost estimate for building the backend of a travel price aggregation platform. The scope mirrors the core backend of [ratepunk.com](https://www.ratepunk.com/) — a service that pulls hotel and travel prices from multiple providers and surfaces the best deals to users. This is a backend-only project: REST API, no frontend.

## Why build it?

Price aggregation backends are notoriously underestimated. Between provider API quirks, caching strategy, and search performance, what looks like a simple CRUD app is actually a medium-complexity distributed system. This spec gives a realistic baseline for anyone planning something similar.

## Tech Stack

| Layer | Choice |
|---|---|
| Language | Node.js + TypeScript |
| Framework | NestJS |
| Database | PostgreSQL |
| Cache | Redis |
| Auth | JWT (access + refresh tokens) |
| Testing | Jest + Supertest |
| Infra | Docker + docker-compose |

## Features (MVP)

- **JWT auth** — register, login, token refresh, route guards
- **Price aggregation** — adapter pattern for ≥1 external travel/hotel API, Redis TTL cache
- **Search + filters** — by destination, dates, price range, rating; pagination + sorting
- **Favourites** — authenticated CRUD wishlist per user
- **Infrastructure** — nginx (TLS, security headers, rate limiting on auth), Docker, GitHub Actions CI
- **Observability** — structured JSON logging with correlation ID, no PII in logs

## Roadmap after MVP

| Phase | What it adds |
|---|---|
| Post-MVP | Event queues (RabbitMQ/Kafka), admin panel API, Stripe payments, OWASP audit |
| Future | Price alerts, ML-based price prediction, multi-currency |

## Cost & Time Estimates

*Rate used: $35/h · 1 day = 8h · AI model: Claude Opus 4.6*

### MVP

| | Manual | With AI |
|---|---|---|
| **Time** | 142h (~18 days) | ~68h (~8.5 days) |
| **Dev cost** | $4,970 | $2,380 |
| **Claude API** | — | ~$850 |
| **Total** | **$4,970** | **~$3,230** |

### Full Scope (MVP + Post-MVP)

| | Manual | With AI |
|---|---|---|
| **Time** | 234h (~29 days) | ~118h (~15 days) |
| **Dev cost** | $8,190 | $4,130 |
| **Claude API** | — | ~$1,475 |
| **Total** | **$8,190** | **~$5,605** |

> AI estimates reflect real clock-time working with Claude — not padded to 8h/day.
> Claude API cost based on ~$100/day of active AI-assisted work (real-world observation).
> Dev rate: $35/h — adjust to your market.

## Spec

Full specification lives in [`.specs/`](.specs/) — PROJECT.md, ROADMAP.md, and STATE.md.
