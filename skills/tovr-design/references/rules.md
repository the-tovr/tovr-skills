# TOVR design rules

**Authoritative doc:** `specs/general/design-audit-private-pages.md` (code is the source of truth; that doc + `globals.css` + `ds/` define the system). Summary below.

## Color
- Strictly monochrome; neutrals are zero-chroma OKLCH; `--primary` is the foreground.
- Only chromatic tokens: `destructive` / `success` / `warning` (+ `-foreground`). Status color = meaning, never per-category rainbow.
- Tints via opacity modifiers (`bg-success/10`, `border-warning/30`), never palette scales (`bg-green-50`).
- **ESLint guard** (`apps/web/eslint.config.mjs`): `no-restricted-syntax` bans `(bg|text|border|ring|from|to|via|fill|stroke)-(red|green|blue|yellow|amber|orange|purple|violet|indigo|emerald|teal|cyan|sky|rose|pink|fuchsia|lime)-[0-9]` in both string literals and template strings, across `app/**` + `components/**`. `components/transporeon/**` is excluded (known debt). Your UI must pass it.

## Typography
- Geist / Geist Mono. Tight negative heading tracking (`-0.03em`…`-0.04em`); global body tracking `-0.02em`.
- Mono, uppercase, wide-tracked, muted eyebrow labels.

## Layout & structure
- Page width = `ds/Container` (max 1180px).
- **Page identity comes from the shell**, not the page: the `DashboardHeader` breadcrumb via `lib/breadcrumb-config.ts`. App pages must **not** render their own title/description header.
- **Single scroll container** = the shell's `<main class="flex-1 overflow-y-auto">`. Don't add nested page-level scroll regions.
- Hairline `--border` surfaces; whisper shadows; no gradients.

## Overlays
- `Sheet` → detail / master-detail views.
- `Dialog` → focused, non-destructive create/edit.
- `AlertDialog` → **every** destructive confirmation.
- Never native `confirm()`; never a hand-rolled `fixed inset-0` shell. The **fOS agent surface** is the one sanctioned divergence.

## Canvas exception
Only `apps/web/components/map/map-colors.ts` may use literal hex (Mapbox/WebGL can't read CSS vars); react-flow strokes fall under the same exception.

## i18n
Every user-facing string needs keys in all three locales (`bg`/`en`/`de`). Edit the split sources under `apps/web/dictionaries/{locale}/…` — never the merged monoliths. See the monorepo CLAUDE.md i18n section.

## Known debt (don't copy these patterns)
- `components/transporeon/*`, `apex-admin/*` (pre-system), and fOS `fixed inset-0` shells. Reference-quality example to emulate instead: the **integrations** page.
