---
title: "Rust build caches, LLVM-free backends, and developer tooling (2026)"
description: Evaluation of mr-boxington (mbx v2.2.0), indexable-inc/blaze, 0xtlt/forge v0.2.2, Ataraxy-Labs/flint, and highest-ROI Rust build/test/quality/profiling tools.
visibility: public
tags: [research, rust, cargo, build-cache, tooling, performance, testing]
updated: 2026-12-17
status: published
authors: [neotales]
---

# Rust build caches, LLVM-free backends, and developer tooling (`2026-12-17`)

> **Lead with the decision:** Pilot **`mr-boxington` (`mbx v2.2.0`)** + a fast linker (`mold`/`wild` or `rust-lld`) alongside `cargo-nextest`, `cargo-hack`, `cargo-semver-checks`, and `cargo-machete` immediately; keep **`0xtlt/forge` (`v0.2.2`)** as an optional dev-only inner-loop experiment; keep **`indexable-inc/blaze`** and **`Ataraxy-Labs/flint`** on watch-only (`blaze` lacks Linux `x86_64` binaries as of `2026-12-17`).

---

## 1. Workstation baseline and bottleneck context (`2026-12-17`)

- **Representative host baseline:** Fedora Linux on **Btrfs**, **`mise 2026.12.5`**, **Rust `1.100.1`** (edition `2024`), `clippy`, `rustfmt`, `miri`, and **`cargo-deny 0.22.1`**.
- **Common concurrency workaround:** Throttling global `~/.cargo/config.toml` to `[build] jobs = 2` prevents CPU/RAM thrash when multiple agent worktrees compile concurrently, at the cost of slowing every single-repo build.
- **High-leverage gaps:** Missing a fast linker (`mold`, `wild`, or `lld`), a cross-worktree build cache (`mbx` or `sccache`), and standard quality/test speed multipliers (`cargo-nextest`, `cargo-hack`, `cargo-semver-checks`, `cargo-machete`, `cargo-llvm-cov`).

---

## 2. `mr-boxington` (`mbx v2.2.0`) — Verdict: `Adopt / Pilot Now`

- **Source & license:** <https://mr-boxington.jdx.dev/> · <https://github.com/jdx/mr-boxington> (**`MIT`**)
- **Snapshot verified `2026-12-17`:** **`v2.2.0`** (published `2026-12-16`), **`968` stars**, **`2` open issues** (`#1107` test-lock scheduler slot starvation, `#1194` release chore).
- **Zero-daemon `mise` integration (`mise 2026.9.2+`):**

```bash
mise use --global --tool-option mr_boxington=true rust mr-boxington
```

### Why `mbx` fits multi-repo / multi-worktree / parallel-agent Rust setups

1. **Cross-repo & cross-worktree content-addressed store:** Normalizes paths with placeholders so builds across multiple repositories and parallel git worktrees share compiled artifacts. Uses instant zero-copy **Btrfs reflinks** on Fedora (hardlinks elsewhere; copy on Windows).
2. **Global CPU/RAM permit pool + in-flight deduplication:** Coordinates concurrent `rustc` invocations across parallel builds and deduplicates identical in-flight crate compiles—eliminating the need to cripple single-repo builds with `[build] jobs = 2` in `~/.cargo/config.toml`.
3. **Separate check lanes:** `cargo check` and `cargo clippy` run in separate lanes instead of blocking on Cargo's `target/` directory lock against `cargo build` or `cargo test`.
4. **Automatic disk-budget `target/` GC:** Prunes deleted worktrees, `>30d` stale targets, and LRU entries over budget (`mbx gc --dry-run`, `mbx adopt --recursive`).
5. **Per-checkout incremental compilation + `build.rs` / C/C++ caching:** Keeps private per-checkout incremental state for edited crates while sharing dependencies; caches `build.rs` executions (honoring `rerun-if-changed` / `rerun-if-env-changed` and safely handling `git rev-parse HEAD` outputs and `env!` inputs) as well as C/C++ object compiles.
6. **Built-in SHA-256-pinned managed linkers:** Supports `MBX_LINKER=mold@<ver>`, `wild@<ver>`, `rust-lld`, `system`, and `path:<exe>` (non-`system` linkers route through `clang` on Linux; pinned downloads verified via SHA-256).
7. **CI cache backends:** Integrates via `jdx/mr-boxington-action`, `jdx/mr-boxington-cache`, GitHub Actions cache, S3-compatible buckets (e.g., Cloudflare R2), or OCI registries—using **read-only restore on PRs** and **push on protected branches**.

### Guardrails, security boundaries, and pilot plan

> **IMPORTANT:** Per [`standards/ci-cd.md`](../standards/ci-cd.md), keep `mbx` **OFF** on OIDC, release, and publish CI jobs, and **never** feed secret environment variables into cached `build.rs` steps (`OUT_DIR` outputs are stored verbatim and short env digests can be dictionary-tested).

- **Single `RUSTC_WRAPPER`:** `mbx` replaces `sccache` for Rust; do not stack both wrappers.
- **Debuginfo path caveat:** Restored debuginfo can retain original checkout paths from the build that populated the store.
- **Pilot step:** Run a controlled pilot on a repository with non-trivial `build.rs` / embedded-asset features (such as `--features embed-ui`) and inspect `mbx explain --last` to confirm cache hits versus bypass reasons before rolling out globally.

---

## 3. Next-gen LLVM-free Rust compilers and backends

| Project                                                         | Architecture & Frontend                                                                      | Linux `x86_64` Status (`2026-12-17`)                                                | License & Traction                                  | Verdict (`2026-12-17`)                      |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------- |
| [`indexable-inc/blaze`](https://github.com/indexable-inc/blaze) | Clean-slate frontend (no `rustc`/Cargo/LLVM) + per-item store + lazy JIT                     | **Broken** — zero `x86_64-unknown-linux-gnu` release binaries since `v0.20261122.0` | `Apache-2.0` (`3,371` stars, YC F26)                | **`Watch Only`**                            |
| [`0xtlt/forge`](https://github.com/0xtlt/forge) (`v0.2.2`)      | Real `rustc` (`-Zcodegen-backend` + `RUSTC_WRAPPER`) + SSA backend + per-crate LLVM fallback | **Supported** — signed prebuilt binaries for stable Rust `1.100.1`                  | `MIT OR Apache-2.0` (`590` stars, `42` open issues) | **`Watch / Optional Dev Inner-Loop Pilot`** |
| [`Ataraxy-Labs/flint`](https://github.com/Ataraxy-Labs/flint)   | `-Zcodegen-backend` zero-LLVM backend + shared store                                         | Nightly-pinned only; very early stage                                               | `MIT` (`78` stars, created `2026-12-07`)            | **`Watch`**                                 |

### `indexable-inc/blaze` — Verdict: `Watch Only (Broken on Linux x86_64 as of 2026-12-17)`

- **Design:** Clean-slate Rust frontend (parse, typeck, borrowck implemented from scratch without `rustc`, Cargo, or LLVM), per-item content-addressed cache, and lazy JIT (`43–884ms` warm rebuild benchmarks on ARM64 Linux).
- **Verified Linux `amd64` blocker:** Despite the README listing `Linux x86-64 · Supported`, both `https://blaze-releases.ix.dev/channels/stable` and `/channels/canary` resolve to `0.20261203.1` (and latest prerelease `v0.20261208.0`), which ship **only** `aarch64-apple-darwin` and `aarch64-unknown-linux-gnu`. No `x86_64-unknown-linux-gnu` binary exists since `v0.20261122.0`, so installing on Linux x64 fails immediately (`#3781`), blocked by an x86_64 LTO export failure (`#3407`) and an unrun bootstrap seed (`#3588`).
- **Active upstream risk:** Open PR `#3795` (`fix(mblaze,ci,ladder): unblock x86_64 Linux`) is in progress, alongside open stability bugs including `#3757` (`u128::rotate_left` crashing proc-macros), `#3634` (`SIGTRAP` / 64-worker hang), and `#4407`/`#4373` (cache corruption on power cut / GC race).

> **WARNING:** Even after `x86_64` binaries resume shipping, **never** use a clean-slate frontend as a release or CI gate. Always validate against real `rustc` and `cargo test`.

### `0xtlt/forge` (`v0.2.2`) — Verdict: `Watch / Optional Dev Inner-Loop Pilot`

- **Release & architecture (`2026-12-16`):** Real `rustc` frontend (`-Zcodegen-backend` + `RUSTC_WRAPPER`) paired with a custom zero-LLVM SSA backend (`x86_64`, `aarch64`, `wasm32`), **automatic per-crate LLVM fallback**, and a shared CoW store (`~/.forge/store`).
- **Toolchain & platform parity:** Ships signed prebuilt **`x86_64-unknown-linux-gnu`** binaries (plus `aarch64-linux`, `aarch64-darwin`, and experimental `x86_64-windows-msvc`) targeting **stable Rust `1.100.1`**.
- **Scope limit:** At `v0.2.2` with `42` open issues, restrict any evaluation strictly to local dev inner-loop iteration—never release artifacts.

### `Ataraxy-Labs/flint` — Verdict: `Watch`

- Created `2026-12-07` (`MIT`, `78` stars). Uses a similar `-Zcodegen-backend` zero-LLVM + shared store design, but requires a pinned nightly toolchain and is substantially earlier than `0xtlt/forge`.

---

## 4. Complementary high-ROI Rust developer tooling

| Phase       | Tool                                                                | Role                                                            | High-ROI Payoff & Workspace Fit                                                              |
| ----------- | ------------------------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Phase 1** | `mr-boxington` (`mbx`) + fast linker (`mold` / `wild` / `rust-lld`) | Cross-worktree cache, permit pool, link speedup                 | Zero-copy Btrfs reflinks, separate check lanes, removes `jobs = 2` throttle                  |
| **Phase 1** | `cargo-nextest`                                                     | Process-per-test parallel runner                                | Per-test timeouts/retries, JUnit/JSON output for agents, catches test-order coupling         |
| **Phase 1** | `cargo-hack`                                                        | Feature-matrix runner (`--feature-powerset` / `--each-feature`) | Tests multi-DB matrices (`sqlite`/`postgres`/`libsql`/`d1`) and `--features embed-ui`        |
| **Phase 1** | `cargo-semver-checks`                                               | Public API semver gate                                          | Catches breaking changes before crates.io publishes on public library crates                 |
| **Phase 1** | `cargo-machete`                                                     | Unused dependency detector                                      | Instant on stable Rust (vs slow nightly-only `cargo-udeps`)                                  |
| **Phase 2** | `cargo-hakari`                                                      | `workspace-hack` generator                                      | Eliminates duplicate dependency feature-unification rebuilds in large workspaces             |
| **Phase 2** | `cargo-llvm-cov`                                                    | Source-based LLVM coverage                                      | Accurate JSON, HTML, and `lcov` coverage reports                                             |
| **Phase 2** | `cargo-vet`                                                         | Supply-chain audit ledger                                       | Complements `cargo-deny` and `cargo-audit` on security-critical services and vaults          |
| **Phase 3** | `cargo-llvm-lines` & `cargo-bloat`                                  | Monomorphization & binary-size profiler                         | Pinpoints generic instantiation compile-time and binary-size hotspots                        |
| **Phase 3** | `cargo-mutants`                                                     | Mutation testing                                                | Verifies test strength on critical business/security logic                                   |
| **Phase 3** | `loom` / `shuttle`                                                  | Deterministic concurrency/async testing                         | Explores thread/task interleavings deterministically                                         |
| **Phase 3** | `insta`                                                             | Snapshot testing                                                | Structured reviewable diffs for parser, CLI, and API output                                  |
| **Phase 3** | `proptest` / `bolero`                                               | Property-based & unified fuzz testing                           | Boundary and parser fuzzing on untrusted inputs                                              |
| **Phase 3** | `samply`                                                            | Low-overhead CPU profiler                                       | Captures profiles directly for Firefox Profiler                                              |
| **Phase 3** | `iai-callgrind` / `divan`                                           | Deterministic & wall-clock microbenchmarks                      | Instruction-count CI regression checks (`iai-callgrind`) + ergonomic local benches (`divan`) |

### Rollout phases

1. **Phase 1 — Immediate daily speed & CI quality wins:**
   - Adopt **`mr-boxington` (`mbx`)** via `mise` and enable a fast linker (`mold` or `wild` via `mbx` managed linkers, or zero-download `rust-lld`).
   - Install **`cargo-nextest`**, **`cargo-hack`** (specifically for `sqlite`/`postgres`/`libsql`/`d1` DB feature matrices and `embed-ui` permutations), **`cargo-semver-checks`** (pre-publish gate for public library crates), and **`cargo-machete`**.
2. **Phase 2 — Workspace scale, coverage & supply chain:**
   - Add **`cargo-hakari`** where multi-crate workspaces suffer feature-unification rebuild cascades.
   - Standardize coverage exports on **`cargo-llvm-cov`** (`JSON`/`HTML`/`lcov`).
   - Pilot **`cargo-vet`** alongside existing `cargo-deny` / `cargo-audit` checks on security-critical crates.
3. **Phase 3 — Periodic deep QA, bloat & performance:**
   - Run **`cargo-llvm-lines`** and **`cargo-bloat`** during compile-time/footprint audits; apply **`cargo-mutants`**, **`loom`** / **`shuttle`**, **`insta`**, and **`proptest`** / **`bolero`** selectively to high-risk crates; profile hotspots with **`samply`** and track deterministic CI microbenchmarks with **`iai-callgrind`** (alongside **`divan`** locally).
