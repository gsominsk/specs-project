# README.md Guide

**Trigger:** "Create index", "Generate README.md", or automatically at end of "Initialize project"

## Purpose

README.md is the human-readable entry point for GitHub visitors. It sits at the root of the project folder (next to the `.txt` idea file) and gives anyone browsing the repo an instant understanding of:
- What this project is
- Why it exists
- What it would take to build it (time + cost)
- What the roadmap looks like after MVP

It is NOT a technical spec — it is a public-facing summary written for developers who stumble upon this repo and want to evaluate whether to build something similar.

## When to generate

Generate README.md immediately after ROADMAP.md is complete (estimates must exist first).
Update README.md if ROADMAP.md estimates change significantly.

## Output: <project-name>/README.md

```markdown
# [Project Name]

> [One-sentence hook — what it does and why it's interesting]

## What is this?

[2-4 sentences. Plain language. What the project does, who it's for, what problem it solves.
No jargon. Write as if explaining to a smart developer who has never heard of this.]

## Why build it?

[2-3 sentences. The motivation behind this idea. What gap does it fill?
What's wrong with existing solutions?]

## Tech Stack

| Layer | Choice |
|---|---|
| [Frontend / Backend / DB / etc.] | [Technology] |
| ... | ... |

## Features (MVP)

- [Feature 1 — one line description]
- [Feature 2 — one line description]
- [Feature 3 — one line description]

## Roadmap after MVP

| Phase | What it adds |
|---|---|
| Post-MVP | [Key capability added] |
| Future | [Key capability added] |

## Cost & Time Estimates

*Rate used: $RATE/h · 1 day = 8h · AI model: Claude Opus 4.6*

### MVP

| | Manual | With AI |
|---|---|---|
| **Time** | Xh (~Y days) | ~Xh (~Y days) |
| **Dev cost** | $X,XXX | $X,XXX |
| **Claude API** | — | ~$XX |
| **Total** | **$X,XXX** | **~$X,XXX** |

### Full Scope

| | Manual | With AI |
|---|---|---|
| **Time** | Xh (~Y days) | ~Xh (~Y days) |
| **Dev cost** | $X,XXX | $X,XXX |
| **Claude API** | — | ~$XX |
| **Total** | **$X,XXX** | **~$X,XXX** |

> AI estimates reflect real clock-time working with Claude (not inflated to 8h/day).
> Claude API cost is approximate. Dev rate: $RATE/h — adjust to your market.

## Spec

Full specification lives in [`.specs/`](.specs/) — PROJECT.md, ROADMAP.md, feature specs, and task breakdowns.
```

## Writing guidelines

- **No marketing language.** No "revolutionary", "game-changing", "powerful". Just clear facts.
- **One sentence = one idea.** Short paragraphs.
- **Estimates first, details second.** The estimates table is the most valuable thing on the page for GitHub visitors — keep it prominent.
- **Link to .specs/** at the bottom — visitors who want to go deeper know where to look.
- **Keep it under 400 lines.** README.md is a summary, not a copy of the spec.
