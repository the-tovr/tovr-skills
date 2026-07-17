# TOVR tokens (cheat-sheet)

**Source of truth:** `apps/web/app/[locale]/globals.css` (`:root` = light, `.dark` = dark, exposed to Tailwind via `@theme inline` as `--color-*`). Values below are a reference snapshot — if they disagree with `globals.css`, `globals.css` wins. Tailwind v4, CSS-first; there is **no** `tailwind.config.*`. Shadcn config: `components.json` (style `new-york`, baseColor `neutral`, lucide icons).

## Grayscale ramp — all zero-chroma OKLCH (light → dark)
| Token | Light | Dark |
|---|---|---|
| `--background` | `oklch(1 0 0)` | `oklch(0 0 0)` |
| `--foreground` | `oklch(0 0 0)` | `oklch(1 0 0)` |
| `--primary` | `oklch(0 0 0)` | `oklch(1 0 0)` (primary IS foreground) |
| `--secondary` / `--muted` / `--accent` | `oklch(0.9851 0 0)` | `oklch(0.1776 0 0)` |
| `--muted-foreground` | `oklch(0.5103 0 0)` | `oklch(0.7058 0 0)` |
| `--border` / `--input` | `oklch(0.937 0 0)` | `oklch(0.3211 0 0)` |
| `--ring` | `oklch(0 0 0)` | `oklch(1 0 0)` |
| chart `--chart-1..5` | `0`, `0.3867`, `0.5103`, `0.6268`, `0.738` (all `0 0`) | inverted |

Full `--sidebar-*` set exists (grayscale). Chart ramp is grayscale — do not colorize series; differentiate by value/label/shape.

## Semantic tokens — the ONLY chromatic values (each has `-foreground`)
| Token | Light | Dark | Use |
|---|---|---|---|
| `--destructive` | `oklch(0.596 0.2446 29.2339)` | `oklch(0.628 0.2577 29.2339)` | bad / error / destructive |
| `--success` | `oklch(0.59 0.13 152)` | `oklch(0.65 0.14 152)` | good / positive |
| `--warning` | `oklch(0.72 0.16 75)` | `oklch(0.78 0.16 75)` | warn / caution |

**Tints/borders = opacity modifiers only:** `bg-success/10`, `border-warning/30`, `text-destructive`. Never `bg-green-50`, `text-red-600`, etc. (ESLint blocks the build.)

## Type / spacing / radius / motion
- `--font-sans`: `Geist, -apple-system, …, sans-serif` · `--font-mono`: `Geist Mono, SFMono-Regular, Menlo, …, monospace` · `--font-serif`: Georgia stack.
- Fonts load via `next/font/google` in `apps/web/app/[locale]/layout.tsx` (`--font-geist-sans`, `--font-geist-mono`; Inter also applied as a body base class).
- `--radius`: `0.375rem`; derived `-sm/-md/-lg/-xl` at ∓2/4px. `--spacing`: `0.25rem`.
- `--tracking-normal`: `-0.02em` (applied to `body`); tighter/tight/wide/wider derived from it.
- Shadow scale `--shadow-2xs … --shadow-2xl` (soft black; heavier in dark).
- FOS motion utilities: `animate-fos-{glow,pulse,line-in,shimmer,travel,node-pulse}`, plus `shake`/`eq`; guarded by `.fos-motion-safe` under `prefers-reduced-motion`.

## Typographic specimens (from `ds/`)
- Container: `max-w-[1180px] px-6 lg:px-8`.
- Eyebrow: `font-mono font-medium uppercase text-muted-foreground`; marketing `text-[11.5px] tracking-[0.18em]`, app `text-[10.5px] tracking-[0.16em]`.
- PageHeader h1: `text-xl font-semibold tracking-[-0.03em]`.
- SectionHeader h2: `text-[clamp(28px,3.8vw,46px)] font-semibold leading-[1.06] tracking-[-0.035em]`.
- Stat value: `font-mono font-medium tracking-[-0.03em]`, marketing `text-[29px]` / app `text-[22px]`; label muted `text-[13.5px]` / `text-xs`.

## Canvas exception (the only literal hex)
`apps/web/components/map/map-colors.ts` — `MAP_COLORS` (vehicle `#22c55e`, shipment `#3b82f6`, filterUnloading `#f97316`, route states, etc.). Mapbox GL paints to WebGL and cannot resolve CSS variables; react-flow strokes fall under the same exception. **Nowhere else** may use literal palette hex.
