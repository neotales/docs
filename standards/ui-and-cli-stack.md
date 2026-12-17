---
title: UI and CLI framework stack
description: Recommended frameworks by platform — Astro and SvelteKit on the web, rune/gpui/egui in Rust, Avalonia in C# — and the CLI stack per language, with measured Rust binary-size trade-offs.
visibility: public
tags: [standards, ui, cli, frameworks]
updated: 2026-12-16
status: published
authors: [neotales]
---

Pick from this list before reaching for anything else. Where a row notes a custom/house option, build against explicit project requirements rather than pulling in heavy wrappers.

## Web

**`shadcn-svelte` is the recommended default component library across Svelte/SvelteKit web UIs**: it delivers accessible `bits-ui` keyboard, focus, and ARIA behavior out of the box with full copy-in source ownership, zero upstream lock-in, and stops agents from hand-rolling inconsistent controls — reserve bespoke components for genuinely domain-specific surfaces (canvases, charts, or specialized layouts) while composing `shadcn-svelte` controls around them.

| Concern                   | Default            | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Site and app framework    | **Astro**          | Content and mostly-static sites. Islands, so a page ships JS only where it needs it                                                                                                                                                                                                                                                                                                                                                   |
| Interactive app framework | **SvelteKit**      | Product UIs under **`ui/`** (never `web/`), using `pnpm`, TypeScript 6, and `adapter-static`                                                                                                                                                                                                                                                                                                                                          |
| Components                | **shadcn-svelte**  | Default component library for Svelte/SvelteKit web UIs: copy-in primitives over `bits-ui` + `tailwind-variants` + `tw-animate-css` (`clsx` + `tailwind-merge`), scaffolded via `components.json` (`src/lib/components/ui/`). Use `shadcn-svelte` primitives first for all standard controls (buttons, inputs, forms, dialogs, sheets, tabs, selects, switches, checkboxes, cards, badges, tables, tooltips, popovers, alerts, toasts) |
| Icons                     | **@lucide/svelte** | Sole standard icon set across Svelte apps                                                                                                                                                                                                                                                                                                                                                                                             |
| Styling                   | **Tailwind**       | Utility-first v4 (`@tailwindcss/vite`), bound to the `--vael-*` design tokens                                                                                                                                                                                                                                                                                                                                                         |

**Astro and SvelteKit are not alternatives to each other.** Astro renders content sites and can host
Svelte islands; SvelteKit is for an app with routing, state and authenticated interaction
throughout. Choosing wrong in either direction is expensive: an app in Astro fights the router, and
a documentation site in SvelteKit ships a runtime it does not need.

## Desktop

| Platform         | Default                                  | Notes                                                                                                        |
| ---------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Rust (primary)   | **rune** (`anomalyco/rune` + `rune-kit`) | Primary native Rust desktop toolkit: `#![forbid(unsafe_code)]`, OKLCH themes, AccessKit, SVG, embedded fonts |
| Rust (secondary) | **gpui**                                 | GPU-accelerated, used by Zed. Reach for it only when custom rendering cannot fit Rune                        |
| Rust (tools)     | **egui**                                 | Immediate-mode. Reach for it for tools, inspectors, and internal UIs where iteration speed beats polish      |
| C#               | **Avalonia UI**                          | Cross-platform XAML. The default C# desktop choice                                                           |

## Command line

| Language                  | Stack                                    | Notes                                                                                        |
| ------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Rust**                  | **clap**, or **lexopt** for a small tool | Measured, not guessed — see below                                                            |
| **C#**                    | **System.CommandLine**                   | The platform's own; no third-party parser                                                    |
| **JavaScript/TypeScript** | **Minimal / spec-driven parser**         | Lightweight flag parsing plus completions; command handlers can follow cliffy-style patterns |

**The Rust constraint was the load-bearing one, and it turns out not to bind.** Cobra adds roughly
10 MB to a Go binary, which is the failure to avoid rather than the feature set to match. The same
CLI built seven ways, measured on `rustc 1.98.1` — identical behaviour, `--name`, `--count`,
`--verbose`, `--help`:

| Parser                          | release  | size-tuned | vs baseline    |
| ------------------------------- | -------- | ---------- | -------------- |
| none (hand-rolled)              | 468 KB   | 300 KB     | —              |
| clap, default features          | 1,070 KB | 494 KB     | +602 / +194 KB |
| clap, trimmed features          | 1,070 KB | 494 KB     | +602 / +194 KB |
| clap, help/usage/error stripped | 1,029 KB | 485 KB     | +560 / +185 KB |
| lexopt                          | 485 KB   | 309 KB     | +17 / +10 KB   |
| pico-args                       | 474 KB   | 302 KB     | +5 / +2 KB     |
| argh                            | 486 KB   | 307 KB     | +18 / +7 KB    |

Size-tuned is `opt-level = "z"`, `lto`, `codegen-units = 1`, `panic = "abort"`, `strip`.

**clap costs 0.2–0.6 MB where Cobra costs 10 MB**, so the constraint that motivated checking size
does not bind on it. That makes clap the default rather than a compromise.

**Two things that sound like they should help and do not.** Trimming clap's feature flags saves **32
bytes**. Stripping its help, usage and error-context machinery saves 38 KB of 602. The cost is the
parser core, so there is no clap configuration that makes clap small — "use clap with minimal
features" is doing nothing.

**The break-even is the CLI's own size.** On a 300 KB tool clap nearly doubles it; on a 3 MB tool it
is four percent. Decide per tool, not once. `lexopt` is the answer for a small tool shipped widely.

`pico-args` is the smallest at 2 KB and `blessed.rs` calls it "more lax about correctness", which is
the wrong trade for a parser reading untrusted arguments.

**`mise` does not use clap.** It uses `usage` (`jdx/usage`), the maintainer's own spec-based parser,
which is evidence that rolling your own is viable for a large CLI — but that is a design choice
about shared usage specs, not a size argument. **`blessed.rs`** recommends clap as the
fully-featured choice and lexopt or pico-args as the minimal ones; neither `argh` nor `bpaf`
appears.

## Design tokens and cross-repo standards

Colour, typography, and spacing are set once and consumed everywhere — one `--vael-*` token source
mapped to Tailwind v4 / `shadcn-svelte`, Astro Starlight, and `rune` OKLCH presets, with **strictly
zero cyan** (`HSL 165°–205°` banned). A palette defined in three places is three palettes.

- [Frontend and desktop UI standards](frontend.md) — `ui/` directory settlement, pinned `pnpm` / SvelteKit 3 / Vite 8 / TS 6 / `rune` baseline, script contract, and `--features embed-ui` coupling.
- [Vael theme system](vael-themes.md) — `--vael-*` token contract, canonical themes, self-hosted `IBM Plex Sans` + `JetBrains Mono`, and zero-cyan verification.
- [Repository layout standards](repo-layout.md) — canonical layouts and README gates across library, product, and docs-site repositories.

## Accessibility

**WCAG is the floor, not the goal**, and it applies to desktop as much as web. Every interactive
element is reachable and operable by keyboard, focus is visible and ordered sensibly, and semantics
are correct before ARIA is added — the first rule of ARIA is not to use ARIA when an element already
means the right thing.
