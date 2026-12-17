---
title: CI/CD, release automation, and GitHub Actions security
description: Hardened permissions, SHA pinning, OIDC isolation, <= 10 minute build budgets, VaelJS CI scripting, targetable workflow_dispatch triage, safe verbose diagnostics, and release/site gates.
visibility: public
tags: [standards, ci, cd, github-actions, security, vaeljs, release]
updated: 2026-12-15
status: published
authors: [neotales]
---

Fleet-wide invariants for GitHub Actions, VaelJS CI helpers, packaging, attestations, and deployments. Complements [`scripting.md`](scripting.md), [`binary-releases.md`](binary-releases.md), [`git.md`](git.md), and [`testing.md`](testing.md).

- **Related standard:** [Infrastructure and cloud security benchmarks](infrastructure-benchmarks.md) — verified CIS benchmarks, Cloudflare/AWS/Azure/Linux/Docker/k3s/DB hardening baselines, and agent-readable scanners.

## 1. Pipeline security and supply-chain hardening

**Lead with the failure:** Unpinned actions, writable default `GITHUB_TOKEN` permissions, cached OIDC publish jobs, and `startsWith(github.ref, 'refs/tags/v')` guards without `github.event_name == 'push'` allow `workflow_dispatch` replays or PR cache entries to tamper with signed releases or `CARGO_REGISTRY_TOKEN`.

- **Least-privilege tokens & checkout:** Declare top-level `permissions: {}` (or `contents: read` when every job needs checkout). Escalate permissions **only** on the single job requiring `id-token: write`, `contents: write`, `attestations: write`, or `packages: write`. Set `persist-credentials: false` on `actions/checkout` unless the job pushes.
- **Full 40-char SHA & image digest pinning:** Pin every third-party action and reusable workflow (`uses: owner/repo@<40-char-sha> # vX.Y.Z`) and every container image (`@sha256:<digest>`). Enforce with `actionlint`, `zizmor --min-severity medium`, and a fail-closed YAML 1.2 checker (`check-action-pins.vts` splitting on `/\r\n|[\r\n]/`, matching `[ \t]` `s-white`, rejecting anchors/aliases/explicit tags/flow mappings, and requiring explicit `&&` scoping on tag/release job `if:` conditions).
- **Egress hardening:** Run StepSecurity `harden-runner` (`egress-policy: audit` or `block`) on release, publish, deploy, and security jobs.
- **Zero untrusted expression interpolation in `run:`:** Never write `${{ github.event.* }}`, `${{ github.head_ref }}`, PR titles/bodies, or dispatch strings inside `run:` shell commands. Bind inputs through `env:` and double-quote (`"$TEST_FILTER"`).
- **No `pull_request_target` untrusted checkout & strict tag-push guard:** Never check out untrusted PR head code under `pull_request_target`. Every `version`, `audit`, `publish`, and `release` job **must** require:

```yaml
if: github.event_name == 'push' && startsWith(github.ref, 'refs/tags/v')
```

- **Zero cache on privileged or OIDC jobs:** Any job holding `id-token: write`, `contents: write`, or `attestations: write` must **omit** upstream cache steps (`Swatinem/rust-cache`, `actions/cache`, shared `gn_out`) entirely, set `package-manager-cache: false` on `actions/setup-node`, and pass `cache: "false"` when calling a repo-local `.github/actions/setup-rust` composite wrapper so an untrusted branch cache cannot poison signing or publishing. Rebuild `--locked --no-verify` from clean state and verify `.crate` / binary SHA-256 parity _before_ exchanging the OIDC token, then run `cargo publish --locked --no-verify` in topological order so `build.rs` and proc-macros never run with `CARGO_REGISTRY_TOKEN` set.
- **Crates.io Trusted Publishing bootstrap:** `trustpub_only: true` OIDC publishes return **HTTP 404** on a brand-new crate name until version `0.0.0` / `0.1.0` is published once manually by an authorized maintainer and Trusted Publisher is configured on crates.io.
- **Comprehensive security & lockfile audits:** Run `gitleaks` (commit range on PR, full history on push/cron), `cargo-audit --deny yanked`, and `cargo-deny --locked check` across **every** workspace lockfile (`Cargo.lock`, `e2e/Cargo.lock`, `examples/*/Cargo.lock`, `*-wasm/Cargo.lock`), plus `CodeQL` (`security-extended,security-and-quality`), `cargo-geiger`, and Dependabot covering `github-actions` and all Cargo/npm manifests.

## 2. `<= 10 minute` build and release wall-clock budget

- **Explicit timeouts:** Set `timeout-minutes` on every job (`<= 10` for PR/CI lanes, `<= 15` hard ceiling for multi-target release fan-out). Never leave GitHub's 360-minute default.
- **Concurrency:** Set `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true }` on branch/PR CI. **Never** cancel in-progress release tag runs (`cancel-in-progress: false`).
- **Triggers & crons:** Trigger `ci.yml` on all branches (`paths-ignore` allowed for docs-only edits; no branch allowlists). Offset scheduled crons off `:00` (e.g., `38 3 * * *` UTC) to avoid runner queue spikes.
- **Parallel fan-out:** Use `fail-fast: false` on release matrices so one failing target never masks the other lanes; shard `pre-publish` checks into parallel jobs (fmt/clippy/doc, unit+interop, package-preflight).
- **Rust CI speed levers:**
  - Share `Swatinem/rust-cache` (`save-if: ${{ github.ref == 'refs/heads/dev' && !inputs.skip_cache }}`) across read-only `ci` and `pre-publish` jobs, while keeping `publish` cold.
  - Run `cargo-nextest` (routing `harness = false` and `0`-test targets that exit `104`/`4` to `cargo test --locked`).
  - Set `CARGO_INCREMENTAL: "0"` in workflow `env:`, `[profile.dev] debug = "line-tables-only"`, and `[profile.dev.package."*"] debug = 0`; reserve fat LTO for release builds.
  - On Linux only (excluding `wasm32` and size gates), pass `RUSTFLAGS="-C link-arg=-fuse-ld=lld"` when not already default; use prebuilt tools (`cargo-binstall` / pinned archives) rather than compiling CLI utilities from source on every run; compress release archives in parallel (`zstd -T0`, `pigz`, `7z`).
  - For V8 builds, cache `target/debug/build/gn_out` by pinned `v8` version after `rust-cache` on non-release lanes only, and **never** point `RUSTY_V8_ARCHIVE` inside `target/debug/build/gn_out/obj/` (truncated by `build.rs`).
  - Use targeted CI routing when self-hosted runners cover specific OS/arch lanes.
- **Local pre-push gate:** Run a deterministic local gate script (`vjs eng/rs-gate.vts` or equivalent `fmt` + `clippy` + `test`) before pushing so GitHub Actions stays a verification gate rather than a remote compiler.

## 3. VaelJS (`vjs`) for CI/CD and repo scripting

- **Thin YAML, testable `.vts`:** Replace inline Python and multi-line bash/PowerShell workflow slabs with versioned `.vts` scripts under `eng/` invoked by 1–3 line workflow steps (`check-action-pins.vts`, `package-preflight.vts`, etc.).
- **Pinned toolchain download:** Provision `vjs` from a pinned version manifest with verified SHA-256 checksums (`XDG_BIN_HOME` per [`binary-releases.md`](binary-releases.md)) — never unverified `curl | sh`.
- **Structured metadata over regexes:** Query workspace crates and versions via `cargo metadata --format-version 1` and `version.workspace = true` instead of hand-rolled TOML parsers.
- **Cross-runtime helper split:** Keep pure logic in `lib.ts` (no `vael:*` imports) so tests pass locally and in CI ([`scripting.md`](scripting.md)), while `.vts` entrypoints drive `vael:*` process/filesystem/HTTP steps identically across workstations and runners:

```yaml
- name: Run repository package preflight
  shell: bash
  run: vjs eng/package-preflight.vts
```

## 4. Targetable on-the-fly `workflow_dispatch` for triage

Every non-trivial CI and Release workflow **must** expose typed `workflow_dispatch` inputs so operators and agents can isolate a single lane, crate, or test without waiting on the full matrix:

| Input         | Type      | Default  | Purpose                                             |
| ------------- | --------- | -------- | --------------------------------------------------- |
| `target`      | `choice`  | `all`    | Run `all` or one specific OS/arch lane              |
| `package`     | `string`  | `""`     | Optional single crate / workspace member (`-p`)     |
| `test_filter` | `string`  | `""`     | Optional test filter, bound strictly via `env:`     |
| `skip_cache`  | `boolean` | `false`  | Bypass/bust stale or corrupt cache during triage    |
| `dry_run`     | `boolean` | `true`   | Safe rehearsal mode on release/deploy dispatches    |
| `log_level`   | `choice`  | `normal` | Diagnostic verbosity (`normal`, `verbose`, `trace`) |

Canonical dispatch header and safe execution wiring (watch single dispatched runs via `gh run watch <id>` or a bounded helper instead of polling `gh run list`):

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
    inputs:
      target:
        type: choice
        default: all
        options: [all, linux-amd64, linux-arm64, macos-arm64, windows-amd64]
      package:
        type: string
        default: ""
      test_filter:
        type: string
        default: ""
      skip_cache:
        type: boolean
        default: false
      dry_run:
        type: boolean
        default: true
      log_level:
        type: choice
        default: normal
        options: [normal, verbose, trace]

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ !startsWith(github.ref, 'refs/tags/v') }}

jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    permissions:
      contents: read
    if: inputs.target == 'all' || inputs.target == 'linux-amd64' || github.event_name != 'workflow_dispatch'
    env:
      CARGO_INCREMENTAL: "0"
      PKG_INPUT: ${{ inputs.package }}
      TEST_FILTER: ${{ inputs.test_filter }}
      LOG_LEVEL: ${{ inputs.log_level }}
    steps:
      - uses: actions/checkout@<40-char-sha> # v4
        with:
          persist-credentials: false
      - name: Run targeted tests
        shell: bash
        run: |
          args=(--locked)
          if [ -n "$PKG_INPUT" ]; then args+=(-p "$PKG_INPUT"); fi
          if [ -n "$TEST_FILTER" ]; then args+=(-- "$TEST_FILTER"); fi
          cargo test "${args[@]}"

  publish:
    needs: [test]
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    if: github.event_name == 'push' && startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: step-security/harden-runner@<40-char-sha> # v2.x
        with:
          egress-policy: audit
      - uses: actions/checkout@<40-char-sha> # v4
        with:
          persist-credentials: false
```

## 5. Deliberate debug and verbose diagnostics (off by default, safe when on)

- **Quiet default:** Normal CI runs set `CARGO_TERM_COLOR=never` before `grep -Fx` checks, `RUST_BACKTRACE=1` on test failures, and `RUSTDOCFLAGS="-D warnings"`.
- **Dual activation (`log_level` or `runner.debug`):** Trigger verbose diagnostics when `inputs.log_level == 'verbose'` / `'trace'` **or** GitHub's native `runner.debug == '1'` (`ACTIONS_STEP_DEBUG` / `ACTIONS_RUNNER_DEBUG`):
  - **`verbose` / `runner.debug == '1'`:** Set `RUST_BACKTRACE=full`, `CARGO_LOG=debug` (`--verbose`), and `RUST_LOG=debug`; print non-secret toolchain versions (`rustc --version`, `cargo --version`, `vjs --version`) and runner CPU/RAM/disk capacity; upload failure-only logs (`if: failure()`, `retention-days: 7`).
  - **`trace`:** Add `RUST_LOG=trace` and `set -x` **only on non-secret diagnostic steps**.

> **WARNING:** Never enable `set -x`, `env`, `printenv`, or HTTP header dumps in any job or step that holds secrets, OIDC tokens, signing keys, or publish credentials. Mask any dynamically minted token via `::add-mask::` and keep failure artifact uploads strictly free of `.env` or credential files.

## 6. Packaging, attestations, release, and site deploy rules

- **Cargo `include` & `package-preflight.vts`:** Define explicit `[package] include` lists (excluding `.github/`, `tools/`, `deny.toml`, internal docs). Verify every `cargo package --locked` tarball includes `LICENSE*` and `README.md`, contains zero `include_str!`/`include_bytes!` escapes or workstation paths, and compiles/passes standalone unpacked tests and doctests.
- **Docs.rs feature pinning:** Configure `[package.metadata.docs.rs]` with explicit production `features = [...]` — never `all-features = true` when `test-support` or mock features exist.
- **Deterministic builds & CycloneDX attestations:** Export `SOURCE_DATE_EPOCH`. Because `cargo-cyclonedx` omits `serialNumber` when `SOURCE_DATE_EPOCH` is set while `actions/attest@v4.2.2` (`checkIsCycloneDX`) requires `bomFormat && specVersion && serialNumber`, patch a deterministic RFC 4122 UUIDv5 `urn:uuid:...` `serialNumber` and validate with `jq -e`.
- **Tag ancestry & draft-then-promote Releases:** Verify `git cat-file -t "$TAG" == tag`, exact TOCTOU match against `origin`, and `git merge-base --is-ancestor "$TAG^{commit}" origin/dev`. Upload all shipped target archives ([`binary-releases.md`](binary-releases.md)), `SHA256SUMS.txt`, and SBOMs to a **draft** GitHub Release, run `gh release download` + `gh attestation verify` + live smoke checks, then promote. After `cargo publish`, verify crates.io HTTP `200`, `"yanked": false`, and sparse-index `cksum` matching the built `.crate` SHA-256.
- **Toolchain & service strictness:** Never place `[env]` in `rust-toolchain.toml`. Fail loudly if required Docker, `sshd`, or slow-lane services are absent ([`testing.md`](testing.md)).
- **Cloudflare Workers/Pages sites:** Split a read-only `build` job (checksum-verified toolchain, artifact excluding `node_modules`) from an `environment: production` `deploy` job (`harden-runner`, pinned `wrangler`, `workers_dev: false`, post-deploy HTTP `200` probe).
