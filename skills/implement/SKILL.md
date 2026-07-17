---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work.

Commit your work to the current branch.

## TOVR stack (tovr-conventions.md)

- Run tests / typecheck / build via `pnpm -F <pkg> <script>` — never `npx tsx`, never `cd` into a package.
- `apps/web` has no `type-check` script — its type gate is `next build`; other packages use `pnpm -F <pkg> type-check`.
- Open PRs **feature → dev** only; never PR into `staging`/`main`. Work inside `.claude/worktrees/<slug>`.
- Commits carry **no** Claude attribution trailers.
- Full lifecycle + gates: [`../tovr-conventions.md`](../tovr-conventions.md).
