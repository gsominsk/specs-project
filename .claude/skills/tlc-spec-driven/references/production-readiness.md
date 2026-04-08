# Production Readiness

Reference for turnkey projects. Load when designing infrastructure, security, or non-functional requirements.

---

## Infrastructure & Deployment

**Questions to resolve at project init (if project targets production):**

- Hosting: VPS / managed PaaS / bare metal / cloud? (affects nginx config, scaling approach, cost)
- Domain + TLS required?
- Single server or distributed from the start?
- CI/CD pipeline: GitHub Actions / GitLab CI / manual?
- Containerization: Docker? Docker Compose sufficient, or orchestrator needed (Swarm, k8s)?

**Typical minimal production stack (single server):**

```
Internet → nginx (TLS termination, rate limiting) → app process(es) → DB
```

**nginx responsibilities to design for explicitly:**

- TLS (Let's Encrypt / certbot)
- Rate limiting (`limit_req_zone`)
- Request size limits
- Security headers (`X-Frame-Options`, `Content-Security-Policy`, `HSTS`, etc.)
- Static file serving (bypass app)
- Reverse proxy to app socket/port

---

## Scaling

Document scaling strategy in design.md when the project has load requirements:

| Level | Approach | When to plan for it |
|---|---|---|
| App | Stateless processes, horizontal replication | >1 server or HA required |
| DB | Read replicas, connection pooling (pgBouncer) | High read load |
| Cache | Redis / Memcached for hot data | Repeated expensive queries |
| Queue | Background workers (Sidekiq, Celery, BullMQ) | Async workloads, email, webhooks |
| CDN | Static assets / edge caching | Global audience or media-heavy |

**Key constraint:** If the app is stateless, sessions/uploads must live outside the process (Redis, S3, DB). Resolve this in design before implementation — it affects every horizontal scaling decision.

---

## Logging & Observability

**Minimum for production:**

- Structured logs (JSON): timestamp, level, request_id, user_id (where applicable), message
- Correlation ID: generate on entry (nginx or app), propagate through all log lines for a request
- Log levels: ERROR for action-required, WARN for degraded-but-running, INFO for normal flow, DEBUG gated by flag
- Log destination: stdout → log aggregator (Loki, Datadog, CloudWatch) or file with rotation

**In tasks.md:** Logging is not a separate task. Each component task includes "logs errors with correlation ID" in Done when.

**Alerting (define thresholds in spec, not at deploy time):**

- Error rate spike (5xx > N%)
- Latency p95 > threshold
- Disk / memory pressure

---

## Security

**At spec phase — resolve explicitly, not at implementation time:**

| Concern | Questions to answer |
|---|---|
| Authentication | Who authenticates? JWT / session / OAuth? Token expiry + refresh strategy? |
| Authorization | Role model? Resource ownership checks? Deny by default? |
| Input validation | Where validated (edge, API layer, DB constraints)? All three layers? |
| Secrets management | Env vars only — no secrets in code or config files. `.env` in `.gitignore`. |
| Dependency risk | Audit on install (`npm audit`, `pip-audit`, `bundler-audit`). Block on critical CVEs. |
| Data exposure | PII in logs? API responses return only what's needed? |
| Rate limiting | Per-IP and per-user limits for auth endpoints and expensive operations |
| HTTPS only | Redirect HTTP → HTTPS at nginx level, `HSTS` header |

**In design.md:** Add a Security section for features that touch auth, payments, PII, file uploads, or external integrations. Use the Concerns template (`concerns.md`) for existing gaps.

**OWASP Top 10 touchpoints to check at validate phase:**

- Injection (SQL, command, template)
- Broken auth / session management
- Sensitive data exposure
- Missing access control checks
- Security misconfiguration (debug mode, default creds, open ports)

---

## Testing Strategy (Production Context)

**Manual testing is required for production sign-off.** AI generates and runs automated tests; humans run manual smoke tests before and after deploy.

**Smoke test checklist (add to validate.md's UAT section for each deploy-ready feature):**

```
Production Smoke Test
□ Critical happy path works end-to-end
□ Auth flow: login, session persistence, logout
□ Error states show user-friendly messages (not stack traces)
□ Logs show no unexpected ERRORs under normal use
□ Rate limiting active on auth endpoints (verify with curl)
□ HTTPS enforced, HTTP redirects
□ No sensitive data in responses (inspect network tab)
```

**Staging environment:** Design should specify: does a staging env exist? Is it prod-like (same infra config)? Smoke tests run on staging before prod deploy.

---

## Architectural Patterns

Design phase should explicitly name the chosen pattern — not leave it implicit:

| Pattern | Use when |
|---|---|
| Layered (MVC / Controller → Service → Repository) | Standard CRUD apps, most web projects |
| Hexagonal (ports & adapters) | Complex domain logic, high testability needed |
| Event-driven | Async workflows, microservices, audit trails |
| CQRS | High read/write asymmetry, complex query needs |
| Monolith-first | Default for new projects — extract services only when pain is proven |

**Rule:** Monolith-first unless there is a concrete, measured reason to split. Premature distribution is the #1 complexity killer.

Document in design.md:

```markdown
## Architecture Pattern
**Chosen:** [pattern name]
**Rationale:** [one sentence — why this fits the project]
**Key constraint:** [what this pattern requires discipline around]
```
