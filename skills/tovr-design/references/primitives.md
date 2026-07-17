# TOVR `ds/` primitives — inventory & usage

**Source:** `apps/web/components/ds/` (barrel: `ds/index.ts`). These are the on-brand composition layer built on the same tokens + `cn` util as `ui/`. **Compose pages from `ds/` first; drop to `ui/` for controls.** Read the actual files for props — this is the map, not the API.

| Primitive | File | Use |
|---|---|---|
| `Container` | `container.tsx` | Canonical page width — `max-w-[1180px] px-6 lg:px-8`. Wrap page content in it. |
| `Section` | `section.tsx` | Vertical rhythm block. |
| `Eyebrow` + `eyebrowClass()` | `eyebrow.tsx` | Mono uppercase muted labels above headings. |
| `SectionHeader` | `section-header.tsx` | Marketing-scale headings (large clamp, tight tracking). |
| `PageHeader` | `page-header.tsx` | App-scale page heading. **Note:** app pages usually get identity from the shell breadcrumb — check `rules.md` before adding a header. |
| `Stat` + `StatGrid` | `stat.tsx`, `stat-grid.tsx` | Dense stat bands. **Use instead of `ui/card` grids** for KPI rows. Mono values, tight tracking. |
| `Panel` + `PanelHeader` | `panel.tsx` | **Preferred over `ui/card`** for app surfaces. |
| `Pill` | `pill.tsx` | Small status/label pills. |
| `Reveal` | `reveal.tsx` | Scroll/entrance reveal wrapper. |
| `ColumnToggle` | `column-toggle.tsx` | Data-table column show/hide control. |
| `FileDropzone` | `file-dropzone.tsx` | Upload dropzone. |

## The `ui/` base layer (`apps/web/components/ui/`)
~65 Shadcn (new-york) primitives: accordion, alert, alert-dialog, avatar, badge, button, calendar, card, chart, checkbox, command, data-table, dialog, drawer, dropdown-menu, form, input, phone-input, popover, select, sheet, sidebar, sonner, table, tabs, tooltip, … plus app-specific `bubble`, `message`, `message-scroller`, `country-dropdown`. Use these for controls; prefer the `ds/` wrapper where one exists (`Panel` over `card`, `Stat` over `card` grids).

## Rules of thumb
- KPI / metric rows → `StatGrid` + `Stat` (never a grid of `Card`s).
- App surface / grouped content → `Panel` + `PanelHeader` (not `ui/card`).
- Page width → always `Container`.
- Labels above headings → `Eyebrow` (mono, uppercase).
- Do not re-implement a primitive that exists — check `ds/index.ts` and `ui/` first.
