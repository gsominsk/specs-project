# Project Initialization

**Trigger:** "Initialize project", "Setup project", "Start new project"

## Process

Extract project vision via iterative Q&A (max 3-5 questions per message):

**Essential questions:**

1. What are you building?
2. Who is it for and what problem does it solve?
3. What tech stack are you using? (if known)
4. What's in scope for v1? What's explicitly excluded?
5. Critical constraints? (timeline, technical, resources)
6. Your hourly rate in USD? (used for estimates — ask once, carry into ROADMAP.md and README.md)

**If the project targets production deployment, also ask:**

7. Hosting target? (VPS / managed PaaS / bare metal / cloud provider)
8. Expected load? (order of magnitude: hundreds / thousands / millions of requests/day)
9. Authentication required? Any compliance constraints (GDPR, HIPAA, PCI)?
10. CI/CD pipeline needed, or manual deploy is acceptable for v1?

If answers are unknown, record as TBD in PROJECT.md and flag in ROADMAP.md as decisions to resolve before deploy. See [production-readiness.md](production-readiness.md) for full infrastructure checklist.

**Stop when:** Clear understanding of vision, goals, and boundaries.

## Output: .specs/project/PROJECT.md

**Structure:**

```markdown
# [Project Name]

**Vision:** [1-2 sentence description]
**For:** [target users]
**Solves:** [core problem being addressed]

## Goals

- [Primary goal with measurable success metric]
- [Secondary goal with measurable success metric]

## Tech Stack

**Core:**

- Framework: [name + version]
- Language: [name + version]
- Database: [name]

**Key dependencies:** [3-5 critical libraries/frameworks]

## Scope

**v1 includes:**

- [Core capability 1]
- [Core capability 2]
- [Core capability 3]

**Explicitly out of scope:**

- [What is NOT being built]
- [What is NOT being built]

## Constraints

- Timeline: [if applicable]
- Technical: [if applicable]
- Resources: [if applicable]
```

**Size limit:** 2,000 tokens (~1,200 words)

**Validation:**

- Vision clear in 1-2 sentences?
- Goals have measurable outcomes?
- Scope boundaries explicit?
