# TOVR conventions (skill tuning surface)

Single source of truth for how Mat Pocock's engineering skills adapt to the TOVR
monorepo. Skills point here instead of hard-coding TOVR specifics into their bodies.
The backbone is Mat's — his triage state machine and wayfinder labels are kept
**verbatim** so the vendored skills work out of the box; TOVR only layers orthogonal
facets and stack facts on top.

Repo: `the-tovr/tovr` (GitHub). Issue tracker: **GitHub Issues** (`gh` CLI).

---

## Label taxonomy

### State roles (Mat's — kept identical)

The five canonical triage roles; each label string equals its name.

- `needs-triage` — maintainer needs to evaluate
- `needs-info` — waiting on reporter
- `ready-for-agent` — fully specified, an AFK Claude instance can take it
- `ready-for-human` — needs human implementation (judgment / external access / design)
- `wontfix` — will not be actioned

### Category (GitHub defaults)

- `bug`, `enhancement`

### Wayfinder labels (Mat's)

- `wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task`

### TOVR facets (orthogonal additions)

- `area:*` — one of: `matching`, `chains`, `fleet`, `outreach`, `procurement`,
  `market-apex`, `quotes`, `fos-chat`, `onboarding`, `settings`, `integrations`,
  `billing`, `i18n`, `infra`, `design`, `docs`
- `size:*` — `S`, `M`, `L`, `XL`
- `mvp` — north-star scope marker; pairs with the GitHub Milestone **"MVP / North Star"**
- `needs-artifact` — UI issue: a published `tovr-design` Artifact must be signed off before code

State roles and facets are independent — a well-formed ticket typically carries one
state role + one `area:*` + one `size:*`, plus `mvp` / `needs-artifact` when they apply.

---

## Claim = assignee lifecycle

**Claim = GitHub assignee.** There is no separate "claimed" label. Claiming is the
session's first write: `gh issue edit <n> --add-assignee @me`.

One issue → one worktree → one instance:

```
ready-for-agent
  → assign @me (claim)
  → git worktree add .claude/worktrees/<slug>  on  feat/<#>-slug  off  dev
  → (if needs-artifact) publish + sign off the tovr-design Artifact first
  → implement (TDD)
  → PR feat → dev
  → /code-review
  → land
  → git worktree remove  + close issue
```

---

## Stack facts skills must honor

- **Commands**: `pnpm -F <pkg> <script>` for everything. Never `npx tsx` directly;
  never `cd` into a package to run scripts. Typecheck a package: `pnpm -F <pkg> type-check`.
- **apps/web type gate**: the web app has **no** `type-check` script — `next build` is
  its type gate. Other packages use `pnpm -F <pkg> type-check`. During the implement/TDD
  loop on web tickets, get fast feedback from `pnpm -F @tovr/core type-check` /
  `pnpm -F @tovr/services type-check` and reserve the slow `next build` for the end.
- **Migrations**: `pnpm -F scripts migration:new <slug>`. Numbering SSOT = `origin/dev`;
  `guard:migrations` gates PRs. Migration files are never renamed after merge.
- **Branch flow**: **feature → dev → staging → main**, one hop at a time. **NEVER** open a
  PR into `staging` or `main` directly — every change lands on `dev` first. If asked to PR
  straight to staging/main, stop and correct the flow. The user performs the `→ main` merge.
- **Worktrees**: live in `.claude/worktrees/<slug>`. Never edit on `dev`/`staging`/`main`
  or on another instance's branch — create the worktree before editing.
- **Gates**:
  - husky pre-commit — `guard:slugs`, `lint-staged`, `gitleaks`
  - husky commit-msg — strips Claude attribution trailers
  - `pr-validate.yml` (CI) — `type-check`, `validate:barrel-pg-free`, `count-casts` ratchet,
    `guard:migrations`, web build
- **Commits**: NEVER add `Co-Authored-By: Claude …` or `Generated with Claude Code …`
  trailers to commits or PR bodies.

## Code standards (data layer + DS)

- **Drizzle is the sole schema source** — no Supabase client, no `@supabase/*` imports.
  Reuse the query builders in `packages/core/src/schema/drizzle/queries.ts` and the utils
  under `packages/core/src/utils/` before writing new code.
- **`org_id`, not `company_vat`** — the tenancy key is `org_id` (company_vat is dead).
- **No loose casts** — no `as any` / `as unknown as` / `Record<string, any>` in prod code;
  `count-casts` is a ratchet in CI. Fix `text` → enum and dead columns on sight.
- **Monochrome design system** — semantic colors only (good/bad/warning/neutral), never a
  per-category rainbow. Design/domain layout lives under `specs/` and the `tovr-design` skill.

## Where artifacts land

- **Specs** → `/specs/<domain>/` in the monorepo — never inside app directories.
- **Data / research dumps** → `/specs/<domain>/` or `/data/`, matching where the repo
  already keeps notes.
- **Scripts** → `packages/scripts/`, never `apps/web/scripts/` or the repo root.
