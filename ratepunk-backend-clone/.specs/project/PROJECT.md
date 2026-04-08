# ratepunk-backend-clone

**Vision:** Backend service that aggregates hotel/travel prices from multiple external APIs, provides search with filters, user authentication, and favourites — analogous to the backend powering ratepunk.com.

**For:** Developers evaluating how long and how much it costs to build a price-aggregation backend at this complexity level.

**Solves:** No clear public reference exists for realistic time/cost estimates of a backend combining external API aggregation, search, auth, and favourites at production quality.

## Goals

- Deliver a production-ready NestJS backend covering all 4 MVP modules (auth, aggregation, search, favourites)
- Provide accurate manual vs AI-assisted estimates for GitHub audience

## Tech Stack

**Core:**

- Framework: NestJS (REST API)
- Language: Node.js + TypeScript
- Database: PostgreSQL
- Cache: Redis

**Key dependencies:**
- `@nestjs/jwt` + `passport` — auth
- `typeorm` or `prisma` — ORM
- `axios` / `got` — external API calls
- `ioredis` — Redis client
- `jest` + `supertest` — testing

## Scope

**MVP includes:**

- JWT auth: register, login, token refresh, route guards
- External API integration: price aggregation from ≥1 provider, adapter pattern for extensibility
- Search + filters: by destination, dates, price range, rating; PostgreSQL full-text or query builder
- Favourites: CRUD per authenticated user
- Redis caching for aggregated results
- Docker setup
- Unit + e2e tests for all modules

**Explicitly out of scope (MVP):**

- Admin panel
- Payment (Stripe)
- Event queues (RabbitMQ/Kafka)
- Analytics integrations
- Frontend

## Constraints

- Timeline: none
- Technical: Node.js + TypeScript stack (per job spec reference)
- Resources: solo developer
- **Rate: $35/h** (senior fullstack, UA market)
