---
title: "Scripting runtime: VaelJS for all new scripts and automations"
description: Why all new scripting, ops, and utilities default to VaelJS (.vts/.ts), how legacy Bun/Deno tooling stays supported, and cross-runtime helper conventions.
visibility: public
tags: [tooling, runtimes, decision, standards, vaeljs]
updated: 2026-12-12
status: published
authors: [neotales]
---

**Decision: Default to VaelJS (`vjs` / `vjs-lite`, `.vts` / `.ts`) for all new scripting, automation, build/ops helpers, and one-off utilities**, converging off `deno`, `bun`, `uv`, and `python` onto one runtime.
Legacy Bun/Deno/Node suites remain supported and tested until migrated.

This file is the _decision_ and its reasoning. The portability rules for JS/TS modules and tests are in [`javascript.md`](javascript.md).

## Why VaelJS

VaelJS (`0.0.0-alpha.18+`, installed at `~/.local/bin/vjs` per [Binary releases](binary-releases.md)) closes the single-binary scripting gap:

- **Single binary, erasable TypeScript, zero `node_modules`:** `.vts` / `.ts` scripts run directly without a local `node_modules` tree or committed lockfile, using a shared content-addressed cache when external packages are needed.
- **Native automation stdlib (`vael:*`):** First-party built-in modules (`vael:ssh`, `vael:fs` with async-first + `*Sync` APIs and `isNotFoundError`, `vael:exec`, `vael:env`, `vael:age`, `vael:http`, `vael:fetch`, `vael:db`) plus built-in Web globals (`alpha.14+`) and `node:*` compatibility cover remote provisioning, secret-safe SSH/SFTP, encryption, HTTP, and CLI tasks in one runtime, replacing ad-hoc Python/`uv`/Deno/Bun scripts.
- **Live documentation & types:** Check **`https://vaeljs.com`** for current CLI commands, `vael:*` APIs, and `node:*` compatibility, or emit local `.d.ts` files via `vjs types --out-dir <dir>`.

## Issue reporting and workarounds

Whenever hitting a VaelJS bug, missing stdlib feature, ergonomics gap, or CLI friction while writing or running a script:

1. Record the exact failure, `vjs --version`, exact reproduction command, and operational impact in the VaelJS issue tracker.
2. Work around the gap cleanly in the script if unblocked (for example, passing `KEY=VALUE` env vars explicitly, or `--node-globals` when standard globals are desired without explicit imports).

## Canonical pattern (`lib.ts` + `.vts` entrypoints)

- **Pure helper modules (`lib.ts` + `lib.test.ts`):** Keep configuration renderers, parsers, schemas, and codecs free of `vael:*` imports so they remain cross-runtime testable across Bun, Deno, and VaelJS (`node:test` + `node:assert/strict` under `pnpm test`).
- **Operational entrypoints (`*.vts`):** Import `vael:*` directly (`vael:ssh`, `vael:fs`, `vael:env`, `vael:exec`, `vael:age`) for side-effectful provisioning, host probes, and ops automation.

## Historical context (October 2026 Bun/Deno baseline)

Deno was the original single-binary preference until Deno's 2026-10-09 transition announcement made its long-term maintenance path an external dependency. Bun (`1.4.x`) was adopted as the interim baseline for `eng/` scripts (with `package.json`, gitignored `node_modules/` and `bun.lock`, and Deno retained as a secondary test target). Existing `eng/` gate and build scripts remain supported on Bun and Deno until migrated; all new scripts and utilities use VaelJS.

## Tests for `eng/` (`bun` and `deno`)

Existing `eng/` scripts and pure helper libraries use **`node:test` with `node:assert/strict`**; node itself is not a target there (web/doc builds still run under node as their own requirement).

`pnpm test` runs the same suite on both Bun and Deno and reports each. The caveats below broke runs before being written down:

- **Filename must end in `.test.ts`.** `bun test` filters by name pattern _before_ reading content and refuses `probe.ts` outright.
- **Relative imports need the `.ts` extension.** Node requires it, and bun and deno accept the extensionless form, so the extensionless form looks fine everywhere it is likely to be tried and is not portable.
- **Deno needs `--no-check` plus permission flags.** `deno test` type-checks by default and fails on a `typeof Bun !== 'undefined'` guard that bun executes happily. Touching the filesystem needs `--allow-read --allow-write --allow-env`.
- **Runtime detection must go through a typed indirection.** `globalThis as unknown as Record<string, unknown>` and then `'Bun' in g` satisfies every type-checker and resolves at runtime.
- **No constructor parameter properties.** `constructor(readonly x: string)` compiles in bun and deno and is rejected by erasable-TypeScript / type-stripping loaders.

| Runtime | Command                                                         | Works         |
| ------- | --------------------------------------------------------------- | ------------- |
| bun     | `bun test 'eng/**/*.test.ts'`                                   | yes, no flags |
| deno    | `deno test --no-check --allow-read --allow-write --allow-env …` | yes           |

A missing runtime fails `pnpm test` rather than skipping. Portability is unverified until both are installed.

**vitest was removed for `eng/`.** It executed `node:test` files and then reported `No test suite found in file`. Webapps still use vitest — see [`javascript.md`](javascript.md#testing).

## Packages

`node_modules` and `bun.lock` are gitignored in every repo. An existing Bun/Node script that needs a dependency declares it in `package.json`; the lockfile is regenerated rather than committed. New `.vts` scripts rely on `vael:*` built-ins and VaelJS's shared cache to avoid per-repo `node_modules`.

## Runbook scripts

Automation scripts live under `eng/`, grouped by concern — each folder carries a `README.md` covering how to run and test what is in it.
