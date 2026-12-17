# Neotales Public Documentation & Engineering Corpus

Public engineering standards, operational guides, and primary-source technical evaluations maintained by Neotales.

## Layout

- [`standards/`](standards/README.md) — Engineering baselines for code ergonomics, CI/CD, testing, scripting, Git, binary releases, security, cryptography/compliance, UI/themes, and repository layout.
- [`guides/`](guides/README.md) — Concise, failure-first operational notes covering agent harnesses, Docker logging, Git/SSH diagnostics, Proxmox API auth, and runbook authoring.
- [`research/`](research/README.md) — Primary-source technical evaluations covering Rust build caches and LLVM-free backends, JS sandboxes, microVM isolation, local specialist models, AI agent coordination protocols, and model subscription terms.

## Reading & Searching

- **Read directly:** Browse the index `README.md` in each top-level directory (`standards/`, `guides/`, `research/`). Every content document uses standard GitHub-Flavored Markdown with YAML frontmatter.
- **Search with `vaelgnosis`:** Index this repository directly with `vaelgnosis init-config && vaelgnosis reindex && vaelgnosis search "<query>"` (or `rg` / any FTS/grep tool) — documents are self-contained, tagged in frontmatter, and require no build or decryption step.

## License

MIT — see [LICENSE](LICENSE).
