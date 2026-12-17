# AGENTS.md

Repository rules for [`neotales/docs`](https://github.com/neotales/docs).

## Scope

- **Public-only corpus:** Every file in this repository is public (`MIT`). Never commit internal notes, private hostnames, internal IP ranges, credentials, account IDs, personal paths, or private repository watchpoints.
- **Integration branch:** `dev` (`main` and `master` are not used).

## Content & Frontmatter Contract

Every `.md` document under `standards/`, `guides/`, and `research/` (excluding index `README.md` files) must carry YAML frontmatter at the top of the file with:

- `title` (non-empty string)
- `description` (one concise summary sentence)
- `visibility: public`
- `tags` (YAML list of lowercase search tags)
- `updated` (`YYYY-MM-DD` date)

Optional keys: `status` (`published` default) and `authors` (`[neotales]`).

## Quality & Verification Gates

- **Markdown formatting:** Standard GitHub-Flavored Markdown (GFM), fenced code blocks with language identifiers, and aligned Markdown tables.
- **Zero-leak & link integrity:** All internal relative links must resolve to committed files inside this repository, and the CI frontmatter + zero-leak grep gates (`.github/workflows/ci.yml`) must pass before committing or opening a PR.
