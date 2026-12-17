---
title: Vael theme system and design token contract
description: Zero-cyan color rules, typography, unified --vael-* CSS token contract, v2 product signatures and shared skins, and mappings to Tailwind v4, Starlight, and Rune OKLCH.
visibility: public
tags: [standards, ui, themes, brand, design, accessibility]
updated: 2026-12-12
status: published
authors: [neotales]
---

Unified visual language, color safety rules, semantic CSS token contract, and progressive themes across web UIs (`ui/`), documentation sites (`*-site`), and Rune desktop clients.

## Universal design invariants

1. **Zero cyan, teal, sky, or turquoise anywhere.** Forbidden in CSS variables, Tailwind utilities, SVGs, hero illustrations, chart palettes, Starlight Expressive Code syntax themes, Rune OKLCH themes, and ANSI `SGR 6/14` terminal palettes.
   - **Banned Tailwind scales:** `cyan-*`, `teal-*`, `sky-*` on any color utility (`bg-`, `text-`, `border-`, `ring-`, `outline-`, `fill-`, `stroke-`, `from-`, `via-`, `to-`, `accent-`, `decoration-`, `divide-`, `shadow-`).
   - **Banned CSS color keywords:** `aqua`, `cyan`, `turquoise`, `aquamarine`, `teal`, `deepskyblue`, `darkturquoise`, `lightcyan`, `paleturquoise`.
   - **Color-space hue guard:** Every literal `#hex`, `rgb()`, `hsl()`, and `oklch()` color with meaningful chroma (`HSL saturation >= 15%` or `OKLCH C >= 0.05`) must stay outside **`HSL 165°–205°`** (and its perceptual equivalent **`OKLCH 172°–238°`**).
   - _Why `165°–205°` HSL (not `160°–225°`):_ Emerald green (`#10B981` = HSL `160.1°`, `#6CE8A5` = HSL `147.6°`) and royal/cobalt blue (`#3B82F6` = HSL `217.2°`) are clean and allowed when a palette uses them, whereas starter UI template leaks typically land squarely inside `165°–205°` HSL (for example, `oklch(0.86 0.16 195.0)` = `#00f0f1` at HSL `180.2°`, `oklch(0.72 0.14 235.0)` = `#2eb1ef` at HSL `199.3°`, and starter `shadcn` `--chart-2` `oklch(0.6 0.118 184.704)` = `#009689` at HSL `174.8°` and `--chart-3` `oklch(0.398 0.07 227.392)` = `#104e64` at HSL `195.7°`).
2. **No LLM UI smells.** Flat tactile surface stepping with crisp `1px` hairlines. Never add neon glow shadows, frosted-glass blur everywhere, animated rainbow borders, or gradient-clipped hero display text. Every border, badge, or shadow must indicate state, hierarchy, or orientation.
3. **WCAG AA+ contrast floor.** Body and muted UI text require **`>= 4.5:1`** (`>= 7.0:1` in `high-contrast`), primary buttons and prose links require **`>= 5.0:1`**, and focus rings/interactive boundaries require **`>= 3.0:1`**.
4. **Typography.** Self-host **`IBM Plex Sans`** (`400`, `500`, `600`, `700`) and **`JetBrains Mono`** (`400`, `500`, `600`) via `@fontsource/*` in web/docs and Rune `embedded-fonts` on desktop. Enable `font-variant-numeric: tabular-nums` for code gutters, tables, timestamps, and metrics.
5. **House Purple.** `#6D28D9` (solid), `#7C3AED` (hover/border), `#A855F7` (mid), and `#C084FC` (dark-surface text) serve as the org badge/house mark across products and as the default `obsidian-amethyst` / `alabaster-amethyst` palette. Products with a distinct signature theme keep the badge purple while owning their own primary surfaces and accents.

---

## Unified semantic CSS token contract (`--vael-*`)

Standardize theme selectors on one root contract:

- **Theme selector attribute:** `:root[data-vael-theme="<theme-id>"]` paired with **`data-theme="dark"`** or **`data-theme="light"`** and `color-scheme: dark | light`.
- **Zero-FOUC boot rule:** Theme initialization runs inline in `<head>` before paint and syncs `data-vael-theme`, `data-theme`, and `colorScheme` from `localStorage.getItem('vael-theme')`.

| Token                             | Semantic role                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------- |
| `--vael-bg-canvas`                | Page / app shell background                                                     |
| `--vael-bg-surface`               | Cards, nav bars, sidebars, primary containers                                   |
| `--vael-bg-elevated`              | Popovers, hover rows, raised panels, inline code surface                        |
| `--vael-bg-sunken`                | Code blocks, inset logs, sunken inputs                                          |
| `--vael-bg-scrim`                 | Modal backdrop scrim                                                            |
| `--vael-border-subtle`            | Hairline dividers inside surfaces                                               |
| `--vael-border-default`           | Standard card, input, and sidebar borders (`1px`)                               |
| `--vael-border-strong`            | Active control borders and high-emphasis dividers                               |
| `--vael-text-primary`             | Headings and primary body copy                                                  |
| `--vael-text-secondary`           | Body subcopy and secondary UI labels                                            |
| `--vael-text-muted`               | Captions, metadata, placeholders (`>= 4.5:1` on canvas/surface)                 |
| `--vael-accent-solid`             | Primary action fill (`>= 5.0:1` with `--vael-text-on-accent`)                   |
| `--vael-accent-hover`             | Primary action hover fill                                                       |
| `--vael-accent-text`              | Prose links and inline accent text (`>= 5.0:1` on canvas)                       |
| `--vael-accent-tint`              | Selected nav item, active pill, subtle badge fill                               |
| `--vael-text-on-accent`           | Foreground text/icon inside `--vael-accent-solid`                               |
| `--vael-focus-ring`               | `:focus-visible` `2px` outline color                                            |
| `--vael-house-purple`             | House org badge text/border (`#C084FC` dark / `#6D28D9` light)                  |
| `--vael-status-success` / `-tint` | Verified / healthy / passed semantic foreground & tint                          |
| `--vael-status-warn` / `-tint`    | Pending / warning semantic foreground & tint (rose/silver in `obsidian-silver`) |
| `--vael-status-danger` / `-tint`  | Error / failed / destructive foreground & tint                                  |
| `--vael-status-info` / `-tint`    | Neutral/indigo/cobalt informational state (never cyan)                          |

---

## Theme system v2

Generate CSS from a single canonical token registry so product UIs and their documentation sites share one signature pair; each new product defines two unique entries (dark and light) before launch:

| Signature Family | Dark                | Light                |
| ---------------- | ------------------- | -------------------- |
| Copper           | `graphite-copper`   | `porcelain-copper`   |
| Forge            | `obsidian-forge`    | `parchment-forge`    |
| Jade             | `shades-of-jade`    | `celadon-jade`       |
| Silver           | `obsidian-silver`   | `alabaster-silver`   |
| Vault            | `fantasy-vault`     | `sunlit-vault`       |
| Amethyst         | `obsidian-amethyst` | `alabaster-amethyst` |
| Garnet           | `obsidian-garnet`   | `ivory-garnet`       |
| Cobalt           | `midnight-cobalt`   | `alabaster-cobalt`   |
| Ochre            | `obsidian-ochre`    | `sandstone-ochre`    |
| Plum             | `obsidian-plum`     | `vellum-plum`        |

Every picker includes its signature pair, both House amethysts, `high-contrast-dark` and `high-contrast-light` (AAA, `2px` borders, also Rune HighContrast), the seasonal/expressive skins below, and `system`. Store `system` as a preference, resolve it to the signature matching `prefers-color-scheme`, and follow changes only in that mode. Unknown IDs and unavailable storage fall back to `system`. Never auto-switch seasons. Default to unboxed, low-chrome layouts: use space and type to group content, reserving frames for actual controls and dialogs.

### Three layers

1. **Layer 0: instant tokens, `<= 4096` bytes gzip for the entire sheet.** Inline in the head, including the bare-root media fallback. No requests, flash, or dependency on scripts, fonts, or images, even on 2G/3G. Alongside color, use `--vael-font-sans`, `--vael-font-mono`, `--vael-font-display`, `--vael-radius-sm`, `--vael-radius-md`, `--vael-radius-lg`, `--vael-border-style`, `--vael-elevation`, `--vael-clip-panel`, `--vael-clip-button`, `--vael-rule-style`, `--vael-nav-marker`, and `--vael-skin-tier` (`minimal`, `seasonal`, or `expressive`). Self-host Latin subsets with `font-display: swap`. Match fallback metrics with `size-adjust` and ascent/descent overrides: Plex -> `system-ui`, JetBrains -> `ui-monospace`, literary serif -> `Iowan Old Style`, `Georgia`, or `Palatino`. No external font CDN.
2. **Layer 1: structure, `<= 6 KiB` gzip per expressive skin.** Lazy-load only the selected CSS on sites and full UIs; single-binary embedded UIs may inline compact scoped rules. Keep DOM, reading order, and layout stable. Put transitions, animation, and scanlines exclusively inside `@media (prefers-reduced-motion: no-preference)`. Keep static focus visible outside clips.
3. **Layer 2: optional art, `<= 15 KiB` gzip per expressive skin.** Fetch only after selection and text paint. Omit at the server for `Save-Data: on`; before requesting or inserting art, skip for `navigator.connection.saveData`, `effectiveType` `2g` or `slow-2g`, or `(prefers-reduced-data: reduce)`. Reserve explicit width and height to prevent CLS. Decorative original SVGs use `aria-hidden="true"` and never carry information alone. No canvas or WebGL.

### Seasonal palettes

Use optional original SVG crests under `2 KiB` each, subject to Layer 2 gates.

- `winter-yuletide`: dark evergreen pine, holly crimson, candle gold; evergreen and star.
- `autumn-harvest`: dark espresso bark, burnt sienna, marigold; maple leaf.
- `spring-blossom`: light warm ivory, sakura plum-rose, sage; blossom.
- `summer-solstice`: light sunlit limestone, twilight indigo, goldenrod; sun disk.

### Expressive skins

- **`storybook-chronicle` (light codex):** canvas `#F6EFE0`, primary ink `#1F1812`, wax accent `#9E1F28`, ornament `#A66E12`. Use serif chapter titles, illuminated `h1::first-letter` drop caps in articles and heroes, double hairlines with a centered fleuron, ribbon current-page markers, and marginalia callouts. Layer 2 adds inline archivist, dragon familiar, and compass seal vignettes.
- **`hd2d-chronicle` (dark diorama):** canvas `#14100E`, brass accent `#E6B34B`, banner ornament `#C83232`, emerald success and sapphire info. Use stepped box-shadow corners and an inset brass hairline for double-beveled command panels, dialogs, and menus. Pair serif RPG headers with Plex copy and mono stats. Mark current and focused actions with a gold `◆`. Render progress, traffic weights, and metrics as segmented gauges with numeric labels. Layer 2 adds a warm vignette, optional grain, and an original inline pixel envoy in hero, brand, or empty slots (SVG under `4 KiB`, `image-rendering: pixelated`). Disable depth effects for reduced motion or reduced data.
- **`starforge-hud` (dark terminal):** canvas `#07090F`, amber accent `#F59E0B`, cobalt focus `#4F7CFF`, alert `#F43F5E`. Apply 45° clip-path chamfers to primary panels, buttons, and dialogs, targeting brackets (`┌ ┐ └ ┘`), schematic dividers, and tabular mono indices such as `SEC-01`. Show `SYS.NOMINAL` only for healthy state. Gate `1px` CSS scanlines, reticle rules, and stepped hover/focus motion as above. Layer 2 adds an original inline wireframe crest under `5 KiB`. Use alert and ornament hues for marks; use contrast-tested text tokens for labels.

## Mapping `--vael-*` across consumers

### Tailwind v4 & `shadcn-svelte` (`ui/`)

Bind `--vael-*` once inside `src/app.css` so Tailwind utilities and `shadcn-svelte` components share one source of truth with zero cyan chart slots:

```css
@theme inline {
  --font-sans: "IBM Plex Sans", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace;

  --color-background: var(--vael-bg-canvas);
  --color-foreground: var(--vael-text-primary);
  --color-card: var(--vael-bg-surface);
  --color-card-foreground: var(--vael-text-primary);
  --color-popover: var(--vael-bg-elevated);
  --color-popover-foreground: var(--vael-text-primary);
  --color-primary: var(--vael-accent-solid);
  --color-primary-foreground: var(--vael-text-on-accent);
  --color-secondary: var(--vael-bg-elevated);
  --color-secondary-foreground: var(--vael-text-primary);
  --color-muted: var(--vael-bg-elevated);
  --color-muted-foreground: var(--vael-text-muted);
  --color-accent: var(--vael-accent-tint);
  --color-accent-foreground: var(--vael-text-primary);
  --color-destructive: var(--vael-status-danger);
  --color-border: var(--vael-border-default);
  --color-input: var(--vael-border-strong);
  --color-ring: var(--vael-focus-ring);

  /* Non-cyan shadcn chart slots (amber, emerald, royal-indigo, crimson, purple) */
  --color-chart-1: #d97706;
  --color-chart-2: #15803d;
  --color-chart-3: #4338ca;
  --color-chart-4: #be123c;
  --color-chart-5: #6d28d9;
}
```

### Astro Starlight (`*-site`)

Map Starlight semantic variables directly onto `--vael-*`:

| Starlight token                                 | `--vael-*` binding                        | Notes                                              |
| ----------------------------------------------- | ----------------------------------------- | -------------------------------------------------- |
| `--sl-font`                                     | `"IBM Plex Sans", ...`                    | Self-hosted via `@fontsource/ibm-plex-sans`        |
| `--sl-font-mono`                                | `"JetBrains Mono", ...`                   | Self-hosted via `@fontsource/jetbrains-mono`       |
| `--sl-color-bg` / `-black`                      | `var(--vael-bg-canvas)`                   | Page canvas                                        |
| `--sl-color-gray-6` / `-bg-nav` / `-bg-sidebar` | `var(--vael-bg-surface)`                  | Header, nav, cards, sidebar                        |
| `--sl-color-gray-5` / `-bg-inline-code`         | `var(--vael-bg-elevated)`                 | Hover rows and inline code                         |
| `--sl-color-hairline*`                          | `var(--vael-border-default)`              | Crisp `1px` dividers (`--sl-shadow-*: none`)       |
| `--sl-color-white`                              | `var(--vael-text-primary)`                | Headings and strong labels                         |
| `--sl-color-gray-2`                             | `var(--vael-text-secondary)`              | Body prose                                         |
| `--sl-color-gray-3`                             | `var(--vael-text-muted)`                  | Captions and TOC items                             |
| `--sl-color-accent`                             | `var(--vael-accent-solid)`                | Active badges, borders, CTAs                       |
| `--sl-color-accent-high` / `-text-accent`       | `var(--vael-accent-text)`                 | Links and high-contrast highlights (`>= 5.0:1`)    |
| `--sl-color-accent-low`                         | `var(--vael-accent-tint)`                 | Active nav item and note aside fill                |
| `--sl-color-blue*`                              | Map to indigo (`#4F46E5`) or theme accent | Override Starlight's default blue/cyan note asides |

### Rust `rune` & `rune-kit` (`apps/desktop` / `*-ui`)

Rune consumes JSON via `rune::Theme::from_json` and `rune_kit::Kit::from_palette_focus` using `PaletteSeed { bg, fg, accent }`:

| Rune JSON / `Kit` field                   | `--vael-*` source       | Notes                                                                              |
| ----------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------- |
| `bg` (`PaletteSeed.bg`)                   | `--vael-bg-canvas`      | Background base (`#rrggbbaa`)                                                      |
| `surface`                                 | `--vael-bg-surface`     | Assigned to `kit.c.layer_01` and `surface_raised`                                  |
| `border`                                  | `--vael-border-default` | Assigned to `kit.c.border_base` (`border_strong` in HC)                            |
| `text` (`PaletteSeed.fg`)                 | `--vael-text-primary`   | Foreground ink                                                                     |
| `accent` (`PaletteSeed.accent`)           | `--vael-accent-solid`   | Primary control accent (or `--vael-accent-text` on dark when solid is high-chroma) |
| `focus`                                   | `--vael-focus-ring`     | Passed as `PaletteFocus::Custom(...)`                                              |
| `success` / `warning` / `danger` / `info` | `--vael-status-*`       | Blended in OKLab via `apply_status_color` (`info` uses indigo/cobalt, never cyan)  |

---

## Distribution and non-goals

- **Static checks:** Enforce `tests/zero-cyan.test.ts` (`HSL 165°–205°` at `S >= 15%` plus banned keywords/classes and `{@html` XSS ban) in CI on every `ui/` and `*-site` repo.
- **Shared theme package trigger:** Once 3 or more `ui/` apps share the SvelteKit 3 + Tailwind v4 baseline, publish a shared CSS token + zero-cyan Vitest helper + Rune OKLCH JSON package so palettes cannot drift across repos.
- **Non-goals:** No dynamic CSS-in-JS runtime theming engines, no arbitrary user-uploaded Tailwind themes, and no decorative dark/light mismatches (`data-theme` must always match the active theme's real luminance).
