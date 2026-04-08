# Estimates

**Trigger:** "Generate estimates", "Estimate project", or automatically during "Initialize project" and "Create roadmap"

## Purpose

Produce two side-by-side estimates for every project:
1. **Manual** — fully human, no AI tools
2. **With AI** — developer working with Claude Opus 4.6 (1M context)

Both are shown in ROADMAP.md and surfaced in INDEX.md for GitHub visitors.

## Inputs Required

Ask the user once at project initialization (store in PROJECT.md under Constraints):

```
Your hourly rate in USD? (e.g. 35)
```

Carry this rate into all estimate calculations. Never hardcode a rate — always use what the user provided.

## Estimation Rules

### Time unit
- 1 working day = 8 hours (always, for both manual and AI estimates)
- Round hours to nearest 0.5h, days to nearest 0.5d

### Manual estimate
- Estimate realistic human effort: analysis + design + implementation + testing + integration
- No AI acceleration applied
- Cost = hours × rate

### AI-assisted estimate
- Estimate honest clock-time when working with Claude Opus 4.6
- AI typically reduces effort by 2x–4x depending on task type:
  - Boilerplate / CRUD / config: 4x faster
  - Business logic / architecture decisions: 1.5x–2x faster
  - Research / debugging unknown issues: 1.2x–1.5x faster
- Apply reduction factor per task category, then sum
- Cost = hours × rate + Claude API cost (see below)

### Claude API cost estimation
Approximate based on project complexity. Use these rough brackets:

| Project size | Typical API cost |
|---|---|
| Small (< 40h manual) | ~$5–$20 |
| Medium (40–120h manual) | ~$20–$60 |
| Large (120–300h manual) | ~$60–$150 |
| Very large (300h+ manual) | ~$150–$400 |

Always label as "~$XX (approximate)" — never present as exact.

Pricing basis: Claude Opus 4.6 at $15/1M input tokens, $75/1M output tokens (verify current pricing at anthropic.com/pricing).

## Output format

Produce two estimate blocks — MVP and Full Scope — using this table:

```markdown
| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Effort** | Xh / Y days | ~Xh / ~Y days |
| **Dev cost** ($RATE/h) | $X,XXX | $X,XXX |
| **Claude API cost** | — | ~$XX |
| **Total** | **$X,XXX** | **~$X,XXX** |
| **AI efficiency** | baseline | ~Xx faster, ~XX% cheaper |
```

Include a short notes block:
```markdown
> - 1 working day = 8h
> - AI estimates reflect real clock-time with Claude (faster than manual)
> - Claude API cost is approximate based on typical session token usage
> - Dev rate: $RATE/h (adjust to your market)
```

## Where estimates appear

1. **ROADMAP.md** — `## Estimates` section at the bottom (see roadmap.md)
2. **INDEX.md** — `## Cost & Time Estimates` section (see index-guide.md)

## Estimate breakdown (internal working, not shown to user)

Before producing the final table, internally break the project into task categories and estimate each:

```
Category              | Manual hours | AI reduction | AI hours
----------------------|-------------|--------------|----------
Project setup/config  | Xh          | 4x           | ~Xh
Data models/schema    | Xh          | 3x           | ~Xh
API / business logic  | Xh          | 2x           | ~Xh
Frontend / UI         | Xh          | 2.5x         | ~Xh
Testing               | Xh          | 2x           | ~Xh
Documentation/spec    | Xh          | 3x           | ~Xh
Integration/deploy    | Xh          | 2x           | ~Xh
----------------------|-------------|--------------|----------
TOTAL                 | Xh          |              | ~Xh
```

Sum and round. Use this breakdown to justify the final numbers if the user asks.
