# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A public collection of software project ideas with full AI-assisted and manual cost/time estimates. Each project lives in its own folder — the folder name is the project name, and inside is a `.txt` file describing the idea.

The goal: anyone can browse GitHub and see what it would realistically cost and take to build a given project — with and without AI.

## Adding a New Project

1. Create a new folder with the project name (snake_case or kebab-case)
2. Inside it, add a `.txt` file describing the idea
3. Say "initialize project" — the `tlc-spec-driven-with-estim` skill takes over:
   - Asks clarifying questions including your hourly rate
   - Generates `.specs/project/PROJECT.md` + `ROADMAP.md` (with estimates) 
   - Generates `INDEX.md` — the human-readable GitHub overview with cost tables

## Skills Installed

### `tlc-spec-driven-with-estim` (repo-local: `.claude/skills/tlc-spec-driven/`)

Extended spec-driven workflow based on TLC Spec-Driven v2.0.0. Same 4 adaptive phases (Specify → Design → Tasks → Execute), plus:
- **INDEX.md** — human-readable project overview generated for GitHub visitors
- **Estimates** — manual vs AI-assisted (Claude Opus 4.6), in ROADMAP.md and INDEX.md
- Asks for hourly rate once at project init, carries it into all estimate calculations

**Key triggers:** "initialize project", "specify feature", "map codebase", "implement", "pause work", "resume work", "generate estimates", "create index"

### `skill-creator` (global: `~/.claude/skills/skill-creator/`)

Tool for creating, editing, auditing, and packaging new AgentSkills.

**Key triggers:** "create a skill", "improve this skill", "audit the skill", "tidy up a skill"

Scripts live in `~/.claude/skills/skill-creator/scripts/`:
- `init_skill.py <name> --path <dir>` — scaffold a new skill directory
- `package_skill.py <skill-dir>` — validate + package into `.skill` file
- `quick_validate.py <skill-dir>` — validate without packaging

## Project Spec Structure

After running the skill on a project:

```
<project-name>/
├── <project-name>.txt       # Original idea description (source of truth)
├── INDEX.md                 # Human-readable overview for GitHub visitors
└── .specs/
    ├── project/
    │   ├── PROJECT.md       # Vision, goals, constraints, hourly rate
    │   ├── ROADMAP.md       # Milestones + estimates (manual vs AI)
    │   └── STATE.md         # Decisions, blockers, deferred ideas
    ├── codebase/            # Only for brownfield projects
    └── features/
        └── <feature>/
            ├── spec.md
            ├── design.md
            └── tasks.md
```

## Estimates Logic

Every project has two estimates in both ROADMAP.md and INDEX.md:

| | Manual | With AI (Claude Opus 4.6) |
|---|---|---|
| Time | Xh / Y days | ~Xh / ~Y days (honest, faster) |
| Dev cost | hours × $RATE | hours × $RATE |
| Claude API | — | ~$XX (approximate) |
| Total | $X,XXX | ~$X,XXX |

- 1 working day = 8h (always)
- AI time is honest clock-time, not padded to 8h/day
- Rate is asked at project init and stored in PROJECT.md
- Full methodology: `.claude/skills/tlc-spec-driven/references/estimates.md`

## Fetching Skills from SkillsMP

To add new trusted skills from [skillsmp.com](https://skillsmp.com):

```bash
# Search via API
curl -X GET "https://skillsmp.com/api/v1/skills/search?q=<query>" \
  -H "Authorization: Bearer <your-api-key>"

# Then fetch the skill content directly from the githubUrl returned in the response
# using raw.githubusercontent.com or GitHub API
```

**Security rule:** Only install skills from authors/repos you explicitly trust. Never auto-fetch skills from unknown sources.
