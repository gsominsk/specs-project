# Roadmap Creation

**Trigger:** "Create roadmap", "Plan features", "Map project phases"

## Process

Based on PROJECT.md, decompose vision into:

- Milestones (shippable increments)
- Features (user-facing capabilities)
- Status tracking (planned/in-progress/complete)

## Output: .specs/project/ROADMAP.md

**Structure:**

```markdown
# Roadmap

**Current Milestone:** [milestone name]
**Status:** Planning | In Progress | Complete

---

## MVP — [Milestone 1 Name]

**Goal:** [What makes this milestone shippable]
**Target:** [Date or completion criteria]

### Features

**[Feature Name]** - STATUS

- [Capability 1]
- [Capability 2]
- [Capability 3]

**[Feature Name]** - STATUS

- [Capability 1]
- [Capability 2]

---

## Post-MVP — [Milestone 2 Name]

**Goal:** [What this milestone adds]

### Features

**[Feature Name]** - PLANNED
**[Feature Name]** - PLANNED

---

## Future Considerations

- [Potential future capability]
- [Potential future capability]

---

## Estimates

> See full methodology: [estimates.md](estimates.md)

### MVP

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Effort** | Xh / Y days | ~Xh / ~Y days |
| **Dev cost** ($RATE/h) | $X,XXX | $X,XXX |
| **Claude API cost** | — | ~$XX |
| **Total** | **$X,XXX** | **~$X,XXX** |
| **AI efficiency** | baseline | ~Xx faster, ~XX% cheaper |

### Full Scope (MVP + Post-MVP)

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Effort** | Xh / Y days | ~Xh / ~Y days |
| **Dev cost** ($RATE/h) | $X,XXX | $X,XXX |
| **Claude API cost** | — | ~$XX |
| **Total** | **$X,XXX** | **~$X,XXX** |

> **Notes:**
> - 1 working day = 8h
> - AI estimates reflect real clock-time with Claude (faster than manual)
> - Claude API cost is approximate based on typical session token usage
> - Dev rate: $RATE/h (adjust to your market)
```

**Status values:**

- PLANNED: Not started
- IN PROGRESS: Currently implementing
- COMPLETE: Shipped and verified

**Size limit:** 3,000 tokens (~1,800 words)

**Update strategy:**

- Mark features PLANNED → IN PROGRESS when starting
- Mark IN PROGRESS → COMPLETE when verified
- Add new milestones as project evolves

**Validation:**

- Each milestone has clear shippable outcome?
- Features are user-facing capabilities?
- Status reflects current reality?
