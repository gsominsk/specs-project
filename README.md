<div align="center">
  <img src=".github/assets/readme-image.png" alt="Project Specs" width="100%" />

  <h1>project-specs</h1>

  <p>
    A public collection of software project ideas with full cost & time estimates —<br/>
    manual development vs AI-assisted (Claude Opus 4.6).
  </p>

  <p>
    <img src="https://img.shields.io/badge/estimates-manual%20vs%20AI-blue?style=flat-square" alt="estimates" />
    <img src="https://img.shields.io/badge/stack-agnostic-green?style=flat-square" alt="stack agnostic" />
    <img src="https://img.shields.io/badge/rate-$35%2Fh-orange?style=flat-square" alt="rate" />
    <img src="https://img.shields.io/badge/AI%20model-Claude%20Opus%204.6-blueviolet?style=flat-square" alt="Claude Opus 4.6" />
  </p>
</div>

---

## What is this?

Each folder in this repo is a real project idea. Inside you'll find:

- A `.txt` file with the original idea description
- An `INDEX.md` with a full breakdown: what it is, why build it, tech stack, features, and **cost & time estimates**
- A `.specs/` directory with the complete spec — PROJECT.md, ROADMAP.md, feature specs, task breakdowns

The goal is simple: **give developers a realistic benchmark** for how long and how much it costs to build something — with and without AI.

---

## How estimates work

Every project has two side-by-side estimates:

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| **Time** | Realistic human effort | Honest clock-time working with Claude |
| **Dev cost** | `hours × $rate` | `hours × $rate` |
| **Claude API** | — | ~$XX (approximate) |
| **Total** | **$X,XXX** | **~$X,XXX** |

- 1 working day = 8 hours
- AI time is **not** padded — it reflects real clock-time, which is faster
- Dev rate is shown per project — adjust to your market
- Claude API cost is approximate based on session token usage at current Opus 4.6 pricing

---

## Projects

| Project | What it is | Manual | With AI |
|---|---|---|---|
| [ratepunk-backend-clone](./ratepunk-backend-clone/) | Backend for a travel price aggregation platform — JWT auth, external API integration, search, favourites | 142h / $4,970 | ~72h / ~$3,420 |

---

## How to read a project

1. Open the project folder
2. Read `INDEX.md` — the human-readable summary with estimates
3. Dive into `.specs/` if you want the full technical breakdown

---

## Rate & methodology

Estimates in this repo use **$35/h** (senior fullstack developer, Ukrainian market). If you're in a different market, the hours are what matter — just multiply by your rate.

Full estimation methodology lives in `.claude/skills/tlc-spec-driven/references/estimates.md`.
