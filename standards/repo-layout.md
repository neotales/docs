---
title: Repository layout and baseline file standards
description: Canonical directory structure, Rust toolchain floor, README requirements, and baseline file matrix across library crates, product applications, and docs sites.
visibility: public
tags: [standards, rust, architecture, tooling, documentation]
updated: 2026-12-15
status: published
authors: [neotales]
---

One canonical shape per repository archetype. Without a locked layout, repositories accumulate competing top-level directories (`web/` vs `ui/`, `scripts/` vs `eng/`, flat crates vs `crates/`) and every build script or subagent has to guess paths before doing real work.

Repositories follow one of three archetypes:

1. **Library crate repositories (`rs-*`)** — reusable Rust crates published to crates.io.
2. **Product repositories** — shipped CLI, server, desktop, and web applications.
3. **Documentation and marketing site repositories (`*-site`)** — Astro + Starlight sites deployed to Cloudflare.

## Explicit non-goals

- **No single monorepo merging unrelated products.** Each product and library crate group stays in its own repository, linked via versioned crates or explicit protocol/API boundaries.
- **No `crates/` directory inside `rs-*` library repositories.** Multi-crate library repos use sibling top-level crate directories directly at the workspace root.
- **No permanent `web/` or `scripts/` directories in product or site repos.** Standardize on `ui/` and `eng/`.
- **No `main` or `master` integration branch.** Repositories integrate on `dev` (unless an existing brand-asset repo requires `main` for stable raw asset URLs).

---

## 1. `rs-*` library repositories

### Crate layout

- **Single-crate repository:** The package lives directly at repository root (`Cargo.toml`, `src/`, `tests/`, `docs/`, `tools/`). Do not nest a single crate inside a subdirectory or `crates/`.
- **Multi-crate group repository:** Root `Cargo.toml` is a **virtual Cargo workspace** (`resolver = "3"`), and each shippable crate sits in its own **sibling top-level directory** (for example `keepass/` + `keepass-platform/`, or `gotmpl/` + `sprig/`). **Never wrap `rs-*` crates under `crates/`.**
- **Non-shipped helpers:** Local verification crates such as `e2e` sit beside the sibling crates with `publish = false`.

```text
<group>/
├── Cargo.toml            # virtual workspace (or root package for single-crate repos)
├── rust-toolchain.toml   # channel = "1.100.0"
├── README.md
├── AGENTS.md
├── CHANGELOG.md
├── LICENSE.md
├── .github/workflows/
├── <crate-a>/
│   ├── Cargo.toml
│   ├── README.md
│   └── src/
└── <crate-b>/
    ├── Cargo.toml
    ├── README.md
    └── src/
```

### Three-layer crate dependency architecture

Every library crate belongs to one strict layer. Dependencies flow **downward only**:

| Layer | Category            | Scope                                                          | Forbidden dependencies               |
| ----- | ------------------- | -------------------------------------------------------------- | ------------------------------------ |
| L1    | Low-level libraries | Protocol, codec, OS, DB, and crypto crates                     | Any web framework or app assumptions |
| L2    | Mid-level modules   | Framework-independent domain modules (auth, cache, resilience) | HTTP servers / web frameworks        |
| L3    | Framework adapters  | Thin adapters (`ServiceProvider`, guards, routers) over L1/L2  | Re-implementing L1/L2 domain logic   |

### Rust manifest, CI, and crate README contract

- **Toolchain & MSRV:** `edition = "2024"`, `rust-version = "1.100"`, and `rust-toolchain.toml` pinned to `channel = "1.100.0"`. Never float CI to `stable`.
- **First publish & OIDC:** First crates.io upload is seeded manually (`0.0.0-alpha.0`) before OIDC Trusted Publishing takes over on `v*` tags (`trustpub_only: true`).
- **CI triggers:** Default branch `dev`; CI workflows run on **every branch** (path filters allowed, branch filters forbidden); daily scheduled jobs use off-hour cron `38 3 * * *`.
- **Crate README rules:**
  1. `# <crate-name>` H1 + single-sentence summary.
  2. Badge line (crates.io, docs.rs, CI) or placeholder comment before first release.
  3. `## Install` with `cargo add <crate>` (plus non-default features if needed).
  4. `## What you can do` with bold capability lead-ins, pasteable Rust samples (full import, call, and check — never `...` elisions), and clear error handling.
  5. `## Licence` linking `LICENSE.md`. No "what this is not" essays; sentence-case headings.

---

## 2. Product repositories

Product repositories unify CLI tools, daemons, HTTP servers, desktop apps, and embedded web UIs under one predictable tree.

### Canonical layout

```text
<product>/
├── Cargo.toml            # virtual Cargo workspace, resolver = "3"
├── rust-toolchain.toml   # channel = "1.100.0"
├── README.md
├── AGENTS.md
├── CHANGELOG.md
├── LICENSE               # or LICENSE.md
├── .github/workflows/
├── apps/                 # shipped binaries (server, cli, runner, desktop)
├── crates/               # workspace library crates
├── ui/                   # web frontend (NEVER web/)
├── eng/                  # repo automation, build, check scripts (NEVER scripts/)
├── docs/                 # co-located product docs (when not split to *-site)
├── examples/             # runnable integration examples
├── fuzz/                 # standalone cargo-fuzz workspace for untrusted parsers
└── deploy/               # containers, systemd units, Cloudflare, or Nomad/K8s manifests
```

### Rust workspace contract

- **Workspace manifest:** `[workspace]` with `resolver = "3"`, `edition = "2024"`, and **`rust-version = "1.100"`** matching `rust-toolchain.toml` (`channel = "1.100.0"`). Normalize away three-part patch strings such as `rust-version = "1.100.0"` in `Cargo.toml`, stale floors, or omitted `rust-version` keys.
- **Shipped binaries:** Use the [binary release standard](binary-releases.md) for Rust targets, download labels, and container platforms.
- **Workspace lints:** Enforce `[workspace.lints.rust]` `unsafe_code = "forbid"` alongside `[workspace.lints.clippy]` `all = "warn"` (and `pedantic = "warn"` on security/core crates).
- **Desktop isolation:** Native Rune desktop apps (`apps/desktop` or `*-ui`) keep their own standalone `Cargo.toml` workspace (or stay excluded from root `default-members`) so headless CLI/server CI does not pull `wgpu`, `winit`, and `accesskit`. See [Frontend and desktop UI standards](frontend.md#desktop-ui-baseline).
- **Shared server stack:** New Rust HTTP web servers build on the shared web framework, DB API, migration, auth, config, and audit crates rather than starting each server from bare `axum` + ad-hoc SQLite/SQLx wiring unless an explicit architectural exception is documented.
- **Flat CLI exception:** A 2–3 crate CLI with no web frontend may stay flat only if its root `AGENTS.md` documents the layout explicitly. The moment a repo adds a web `ui/`, a server binary, or a 4th shippable crate, migrate to `apps/` + `crates/` + `ui/` + `eng/`.

---

## 3. `*-site` documentation and marketing repositories

Public documentation and marketing sites live in sibling repositories (`<product>-site/`) so docs deploys on Cloudflare do not trigger or block Rust release builds.

```text
<product>-site/
├── package.json          # pnpm scripts: dev, build, preview, check, preview:cf, deploy
├── pnpm-lock.yaml        # committed lockfile (NEVER bun.lock)
├── astro.config.mjs      # Astro 7 + Starlight + @fontsource + expressiveCode cyan overrides
├── wrangler.jsonc        # Cloudflare Workers Static Assets (directory: "./dist")
├── tsconfig.json         # TypeScript 6 (^6.0.3)
├── README.md
├── AGENTS.md
├── eng/                  # docs/API generators & brand asset scripts (NEVER scripts/)
├── public/               # favicons, OG images, static SVGs
└── src/
    ├── components/
    ├── content/docs/
    └── styles/           # imports shared --vael-* theme CSS (zero cyan)
```

---

## Enforced README and baseline file matrix

Every repository carries the files marked **Required** below before a feature branch or release is treated as compliant:

| Artifact                 | `rs-*` library                              | Product repository                                                      | `*-site` docs                       |
| ------------------------ | ------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------- |
| Root `README.md`         | **Required**                                | **Required**                                                            | **Required**                        |
| Root `AGENTS.md`         | **Required**                                | **Required**                                                            | **Required**                        |
| `LICENSE` / `LICENSE.md` | **Required**                                | **Required**                                                            | **Required**                        |
| `CHANGELOG.md`           | **Required**                                | **Required** (from first tagged alpha)                                  | Optional                            |
| `rust-toolchain.toml`    | **Required** (`1.100.0`)                    | **Required** (`1.100.0`)                                                | N/A                                 |
| Per-crate `README.md`    | **Required**                                | **Required** for libraries/apps (`publish != false` or workspace crate) | N/A                                 |
| Non-shipped fixtures     | Short purpose `README.md` (`e2e/`, `fuzz/`) | Short purpose `README.md` (`e2e/`, `fuzz/`, `examples/`)                | N/A                                 |
| `ui/README.md`           | N/A                                         | **Required** whenever `ui/` exists                                      | N/A                                 |
| `eng/README.md`          | Required if `eng/` exists                   | **Required** whenever `eng/` exists                                     | **Required** whenever `eng/` exists |
| `.github/workflows/`     | **Required** (all branches)                 | **Required** (all branches)                                             | **Required** (Cloudflare/check)     |

Automated repository layout checks should verify:

- No `web/` or `scripts/` directories in product or `*-site` repos.
- No `crates/` wrappers inside `rs-*` library repos.
- `rust-toolchain.toml` (`1.100.0`), `Cargo.toml` `edition = "2024"`, and `rust-version = "1.100"`.
- Presence of root `README.md`, `AGENTS.md`, `LICENSE*`, `ui/README.md`, `eng/README.md`, and per-crate `README.md` files (exempting only explicitly non-shipped fixture paths).
