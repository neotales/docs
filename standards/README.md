# Standards

Public engineering standards for code ergonomics, CI/CD, testing, scripting, Git, binary releases, documentation, security, cryptography, UI/themes, and repository layout.

## Core Engineering & Workflow

- [Code ergonomics](code-ergonomics.md) — Cross-language rules for public APIs, error handling, guards, logging, naming, and performance.
- [CI/CD, release automation, and GitHub Actions security](ci-cd.md) — Hardened permissions, SHA pinning, OIDC isolation, build budgets, and release gates.
- [Testing against a shared daemon](testing.md) — Avoiding vacuous test passes and non-load-bearing guards.
- [Scripting runtime: VaelJS](scripting.md) — Why new automation scripts default to VaelJS (`.vts`/`.ts`) and cross-runtime helper conventions.
- [JavaScript and TypeScript standards](javascript.md) — Portable test frameworks (`node:test`), runtime rules, and formatting conventions.
- [Git conventions](git.md) — Commit prefixes, `dev` integration branch, release tags, worktrees, and PR descriptions.
- [Binary release targets and artifact names](binary-releases.md) — Default target matrix, XDG user-install paths, installers, and verification.
- [Documentation standards](documentation.md) — Frontmatter schema, GitHub-Flavored Markdown prose rules, tables, and diagrams.

## Security, Infrastructure & Compliance

- [Security specifications and automated testing](security-testing.md) — Authoritative RFC/OWASP/NIST/C2SP/FIDO invariants and automated JSON/SARIF testing pipelines.
- [Cryptography, PQC, AI, robotics, IoT, and compliance](cryptography-and-compliance.md) — Verified PQC timelines, FIPS 140-3 Rust backends, hardware offload, and regulatory compliance baselines.
- [Infrastructure and cloud security benchmarks](infrastructure-benchmarks.md) — Verified CIS benchmarks, vendor baselines, and headless scanners across cloud, Linux, containers, k3s, and databases.

## UI, Design & Repository Structure

- [UI and CLI stack](ui-and-cli-stack.md) — Recommended web, desktop, and CLI framework defaults with measured Rust CLI binary-size trade-offs.
- [Frontend and desktop UI standards](frontend.md) — Canonical web app (`ui/`), docs site (`*-site`), and Rust desktop (`rune`) stacks and script contracts.
- [Vael theme system and design token contract](vael-themes.md) — Zero-cyan color invariants, `--vael-*` semantic CSS tokens, layered skins, and framework mappings.
- [Repository layout and baseline file standards](repo-layout.md) — Directory archetypes for Rust libraries, product workspaces, and documentation sites.
