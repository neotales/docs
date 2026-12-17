---
title: Frontend and desktop UI standards
description: Canonical web app (ui/), docs site (*-site), and Rust desktop (rune) stacks, pinned baseline dependencies, script contracts, and Rust embed-ui coupling.
visibility: public
tags: [standards, ui, javascript, typescript, rust, testing, tooling]
updated: 2026-12-16
status: published
authors: [neotales]
---

Canonical stack, dependency pins, directory rules, and build contracts for web UIs (`ui/`), documentation sites (`*-site`), and Rust desktop clients. Read alongside [Repository layout standards](repo-layout.md) and [Vael theme system](vael-themes.md).

Use [theme v2](vael-themes.md#theme-system-v2) in both `ui/` and `*-site`: inline Layer 0 tokens, then load selected structure and optional art within the motion and data budgets.

## Core architectural decisions

### 1. Directory settlement: `ui/` (never `web/`)

All product web frontends live at **`ui/`** (not `web/`).

- **Why:** Eliminates ambiguity across repos, prevents naming collisions with Rust `web` targets, and gives every Axum/server crate one predictable asset path (`ui/build` or `crates/<server>/assets/dist`).

### 2. Web package manager: `pnpm` (while `bun` runs `eng/`)

**Decision:** All `ui/` and `*-site` packages use **`pnpm`** with a committed **`pnpm-lock.yaml`**. Automation scripts under `eng/` use **`bun`** or VaelJS per [Scripting runtime](scripting.md).

- **Why:** SvelteKit, Astro, `shadcn-svelte`, and Cloudflare `wrangler` treat `pnpm` + Node >=22 as their primary supported path.
- **Cost accepted:** Developers and CI runners need both `pnpm` (for web/site builds) and `bun`/`vjs` (for `eng/` scripts).
- **Revisit when:** `bun` achieves full `svelte-check`, `astro check`, and `wrangler` parity across Linux/macOS/Windows CI, or `VaelJS` (`vjs`) replaces both.

### 3. TypeScript 6 (`^6.0.3`), not TypeScript 7

**Decision:** Pin **`typescript`: `^6.0.3`** across all `ui/` and `*-site` packages.

- **Why:** `@astrojs/check` (`astro check`) refuses TypeScript 7 outright, and `svelte-check` (`^4.7`) targets TypeScript 5/6 compiler APIs.
- **Cost accepted:** Web and docs repos stay on TS 6 while pure-TS libraries/tools may move ahead.
- **Revisit when:** Both `@astrojs/ts-content-mapper` and `svelte-check` pass CI cleanly under TypeScript 7.

### 4. Formatting and linting split

**Decision:** Svelte web apps (`ui/`) use **`prettier` + `prettier-plugin-svelte` + `prettier-plugin-tailwindcss` + `eslint` (`eslint-plugin-svelte` + `typescript-eslint`)**. Pure-TS `eng/` scripts and Astro/Markdown repos without `.svelte` components use `vp fmt` (`oxfmt`) + `vp lint` (`oxlint`) per [JavaScript and TypeScript standards](javascript.md).

- **Why:** `prettier-plugin-svelte` formats Svelte 5 runes cleanly, `prettier-plugin-tailwindcss` sorts Tailwind v4 utility classes against `@theme`, and `eslint-plugin-svelte` catches SvelteKit navigation and rune bugs (`svelte/no-navigation-without-resolve`, etc.). `oxfmt`/`oxlint` lack full Svelte 5 template and Tailwind v4 class-sorting parity.
- **Cost accepted:** Two formatter stacks across Svelte apps vs `eng/`/Markdown repos.
- **Revisit when:** `oxfmt` and `oxlint` ship complete Svelte 5 runes and Tailwind v4 plugin parity.

### 5. Default UI components: `shadcn-svelte` (never hand-roll generic primitives)

**Decision:** **`shadcn-svelte` is the mandatory default UI component library across Svelte/SvelteKit `ui/` apps.** Every new `ui/` app initializes `shadcn-svelte` (`components.json`, `src/lib/components/ui/`, `bits-ui`, `tailwind-variants`, `tw-animate-css`, `clsx`, `tailwind-merge`, `style: "nova"`). Use `shadcn-svelte` components by default for all standard UI primitives (buttons, inputs, forms, dialogs/modals, sheets/drawers, tabs, selects, switches, checkboxes, cards, badges, tables, tooltips, popovers, dropdowns, alerts, toasts). Only write bespoke components for genuinely domain-specific visuals (e.g., charts, canvases, custom visualizations) while keeping controls on `shadcn-svelte`.

- **Why:** Accessible `bits-ui` keyboard, focus, and ARIA behavior out of the box, full copy-in source ownership, consistent styling/a11y across repos, and stops agents from reinventing buggy ad-hoc controls.
- **Trap (`zero-cyan.test.ts`):** `shadcn-svelte init` emits starter chart tokens (e.g., `--chart-2` at `184.7°` cyan) that trip color-policy tests — immediately bind `shadcn-svelte` semantic variables to `--vael-*` (or the product theme tokens) and strip cyan starter tokens on init.

---

## Web app (`ui/`) baseline

Choose the Svelte delivery mode that matches the Rust server architecture:

- **Default — Static SPA (`@sveltejs/kit` + `@sveltejs/adapter-static`):** For Rust API servers. Configures `adapterStatic({ fallback: 'index.html', strict: false })` inside `vite.config.ts` (`sveltekit({ adapter })` — SvelteKit 3 replaces legacy `svelte.config.js` adapter wiring). Include `@sveltejs/adapter-node` (`^6.0.7`) only if external Node SSR hosting is also a target.
- **Exception — Inertia SPA (`@inertiajs/svelte`):** Only when the backend uses `laravel-rust` with `features = ["inertia"]`, emitting Vite manifest + chunks into `../crates/<server>/assets/dist`.

### Pinned `ui/` dependency baseline

| Category         | Package                                                                                                                    | Baseline pin                                                    | Notes                                                                           |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Framework        | `svelte`                                                                                                                   | `^5.60.2`                                                       | Enforce `runes: true` for project files in `vite.config.ts`                     |
| App router       | `@sveltejs/kit`                                                                                                            | `^3.5.2`                                                        | With `@sveltejs/adapter-static` `^4.0.1` (`ui/build`)                           |
| Inertia (opt-in) | `@inertiajs/svelte`                                                                                                        | `^3.11.0`                                                       | Only for `laravel-rust` Inertia backends                                        |
| Build & CSS      | `vite`, `@sveltejs/vite-plugin-svelte`, `tailwindcss`, `@tailwindcss/vite`                                                 | `^8.4.2`, `^7.3.3`, `^4.3.5` (both `^4.3.5`)                    | Tailwind CSS v4 via Vite plugin (no `tailwind.config.js`)                       |
| UI primitives    | `bits-ui`, `tailwind-variants`, `tw-animate-css`                                                                           | `^2.24.0`, `^4.1.0`, `^1.4.0`                                   | `shadcn-svelte` (`components.json`, `style: "nova"`); `clsx` + `tailwind-merge` |
| Icons            | `@lucide/svelte`                                                                                                           | `^1.89.0`                                                       | Sole standard icon set across all Svelte apps                                   |
| Typography       | `@fontsource/ibm-plex-sans`, `@fontsource/jetbrains-mono`                                                                  | `^5.3.1`                                                        | Self-hosted; never load Google Fonts CDN at runtime                             |
| Typecheck        | `svelte-check`, `typescript`                                                                                               | `^4.7.9`, `^6.0.3`                                              | TS 6 required for checker compatibility                                         |
| Lint & format    | `eslint`, `eslint-plugin-svelte`, `typescript-eslint`, `prettier`, `prettier-plugin-svelte`, `prettier-plugin-tailwindcss` | `^10.16.0`, `^3.24.1`, `^8.75.0`, `^3.10.2`, `^4.2.0`, `^0.8.1` | Standard Svelte 5 + Tailwind v4 flat ESLint + Prettier config                   |
| Test & a11y      | `vitest`, `@testing-library/svelte`, `jsdom`, `axe-core`, `vitest-axe`                                                     | `^5.1.2`, `^5.2.4`, `^31.0.1`, `^4.10.2`, `^0.1.0`              | Mandatory unit, WCAG axe, and `zero-cyan.test.ts` gates                         |

### Standard `ui/package.json` script contract

Every `ui/` workspace exposes this uniform command surface so CI and `eng/` scripts never branch per repo:

```json
{
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "preview": "vite preview",
    "prepare": "svelte-kit sync || echo ''",
    "check": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json && tsc --noEmit",
    "lint": "prettier --check . && eslint . && pnpm run lint:colors",
    "fmt": "prettier --write .",
    "fmt:check": "prettier --check .",
    "test": "vitest run",
    "lint:colors": "vitest run tests/zero-cyan.test.ts"
  }
}
```

### Rust `--features embed-ui` coupling

Embedded UI binaries couple Rust compilation directly to the frontend output directory:

- **Optional compile-time feature:** Server crates gate embedded static assets behind Cargo feature `embed-ui` (`rust-embed` or `include_dir`) so headless API/library builds succeed without Node or `pnpm`.
- **Static SPA path:** `ui/` builds into `ui/build/` (`fallback: 'index.html'`). Axum serves matching static files under `/ui/*` (or `/`) and falls back to `index.html` only for non-asset routes — **never** swallowing `/api/*` or `/feeds/*` 404s.
- **Inertia path:** `ui/` builds into `crates/<server>/assets/dist` with `.vite/manifest.json`, and `vite dev` manages a gitignored `assets/hot` file pointing at the local dev server.
- **CI build-order trap:** `cargo build --features embed-ui` and `cargo test --workspace --all-features --locked` **fail** if `ui/build/` (or `assets/dist/`) does not exist. Always build `ui/` (`pnpm --dir ui install --frozen-lockfile && pnpm --dir ui build`) before running `--all-features` Cargo checks.

---

## Docs and marketing site (`*-site`) baseline

Product docs and landing sites standardize on **Astro + Starlight** deployed to **Cloudflare Workers Static Assets**:

| Category  | Package                                                   | Baseline pin                    | Notes                                                           |
| --------- | --------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------- |
| Core      | `astro`, `@astrojs/starlight`, `sharp`                    | `^7.4.14`, `^0.43.2`, `^0.35.6` | Add `starlight-blog` `^0.31.1` only when product runs a blog    |
| Fonts     | `@fontsource/ibm-plex-sans`, `@fontsource/jetbrains-mono` | `^5.3.1`                        | Loaded in `starlight.customCss` before site theme CSS           |
| Typecheck | `@astrojs/check`, `typescript`                            | `^0.9.12`, `^6.0.3`             | TS 6 required for `astro check`                                 |
| Deploy    | `wrangler`                                                | `^4.171.1`                      | Static assets in `./dist` with `not_found_handling: "404-page"` |
| Scripts   | `eng/` TypeScript scripts via `bun`/`vjs`                 | —                               | Use `eng/` rather than `scripts/`                               |

Standard `*-site` `package.json` scripts:

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "check": "astro check",
    "preview:cf": "wrangler dev",
    "deploy": "wrangler deploy"
  }
}
```

> **TIP:** In `astro.config.mjs`, override Starlight's `expressiveCode` theme tokens (`terminal.ansiCyan`, `terminal.ansiBrightCyan`, and syntax cyan entries) to map to product accent or green/indigo hues.

---

## Desktop UI baseline

Applies to `apps/desktop` and `*-ui` packages. Native Rust desktop clients standardize on **`anomalyco/rune` + `rune-kit`** (pure Rust, `#![forbid(unsafe_code)]`, AccessKit accessibility, OKLCH themes, SVG, and embedded fonts; zero WebView/DOM/IPC attack surface).

- **Workspace isolation:** Place the desktop app in a standalone Cargo workspace (`apps/desktop/Cargo.toml` or `desktop/Cargo.toml`) or exclude it from root `default-members` so headless server/CLI builds remain GPU-free.
- **Canonical Rune pin:** Pin `rune` and `rune-kit` to **`rev = "761fd132a286b9e87756d8a0889c8957b93c86be"`**, enabling `default-features = false` with `["accessibility", "embedded-fonts", "svg"]` (plus platform features such as `"dbus"` or `"native-file-dialog"`).
- **`[patch.crates-io]` coupling:** Every desktop workspace consuming Rune must declare Rune's 8 git fork patches (`winit`, `sctk-adwaita`, `parley_engine`, `wgpu-hal`, `naga`, `accesskit_windows`, `accesskit_macos`, `accesskit_atspi_common`) at the exact matching `rev`.

---

## Explicit non-goals

- **No React, Next.js, Vue, or Bootstrap** in new web frontends, and **no hand-rolled replacements for standard `shadcn-svelte` primitives** (buttons, inputs, dialogs, tabs, selects, switches, cards, tables, popovers, etc.).
- **No Tauri, Electron, or WebView shells** around Svelte apps for Rust desktop products that already use Rune.
- **No shared Svelte UI component npm package yet.** `shadcn-svelte` primitives are intentionally copy-in; extract shared components only after 3+ `ui/` apps settle on identical SvelteKit 3 + Tailwind v4 setups.
