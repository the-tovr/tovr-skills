# TOVR Skills

Claude Code skills and plugins for [TOVR](https://tovr.eu) — the engineering toolkit our Claude instances use to design, plan, and ship big work across the monorepo.

## Installation

```
/plugin marketplace add the-tovr/tovr-skills
/plugin install tovr@tovr-skills
```

Installs globally into `~/.claude`, so every instance, worktree, and machine sees the same skills.

## What's inside

### Design
- **`tovr-design`** — TOVR's monochrome design system: zero-chroma OKLCH grayscale, Geist / Geist Mono, tight tracking, hairline borders; the only hues are `success`/`warning`/`destructive`. Points at the living source of truth in the codebase (`globals.css` + `components/ds/`) so it never drifts, and ships a copy-paste, theme-aware **Artifact scaffold** for artifact-first UI work.

### Freight intelligence (MCP)
- **`tovr`** — the TOVR MCP server for carriers: fleet status, load search, shipment matching, offer/booking workflows. See [`skills/tovr/SKILL.md`](skills/tovr/SKILL.md). Server: `https://mcp.tovr.eu`.

### Big-task flow (vendored from Mat Pocock, tuned to our stack)
A coherent flow for work too big for one session, adapted to the TOVR stack (`pnpm -F`, migration SSOT, `feature → dev → staging → main`, worktree-per-issue, artifact-first). Tuning conventions live in [`skills/tovr-conventions.md`](skills/tovr-conventions.md).

- **`research`** — investigate against primary sources, leave a cited Markdown file.
- **`wayfinder`** — map work too big for one session as decision tickets, resolved one at a time.
- **`grilling`** / **`grill-with-docs`** / **`grill-me`** — interview a change into shape; build the domain model.
- **`to-spec`** → **`to-tickets`** → **`implement`** → **`code-review`** — conversation → spec → tracer-bullet tickets → TDD build → two-axis review.
- **`triage`** — move issues through a state machine (the backbone of our GitHub issue model).
- **`prototype`**, **`tdd`**, **`domain-modeling`**, **`codebase-design`**, **`diagnosing-bugs`**, **`resolving-merge-conflicts`**, **`handoff`**, **`ask-matt`** (router), **`setup-matt-pocock-skills`**, **`improve-codebase-architecture`**.

## Attribution

The big-task flow skills are vendored from [mattpocock/skills](https://github.com/mattpocock/skills) under the MIT License (Copyright © 2026 Matt Pocock) and adapted for TOVR. See [`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES/).

## License

MIT (Copyright © 2025 TOVR) for TOVR-authored skills; vendored skills retain their upstream MIT notice.
