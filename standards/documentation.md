---
title: Documentation standards
description: Required frontmatter, GFM prose, tag vocabulary, and what is permitted in a document.
visibility: public
tags: [standards, writing, documentation]
updated: 2026-11-11
status: published
authors: [neotales]
---

Every document in this corpus carries the same frontmatter, and the prose follows one style.

## Frontmatter

A document carries its full identity in one place.

```yaml
---
title: HTTP Basic auth is rejected by pve-manager
description: One sentence. What a reader would need to know to decide whether to read it.
visibility: public
status: published
tags: [proxmox, auth]
updated: 2026-10-10
authors: [neotales]
---
```

**Enforced by CI:** `title`, `description`, `visibility` (`public`), `updated`, `tags`.

**Optional documented fields:** `status` (defaults to `published`: `draft`, `deprecated`, `superseded`, `historical`), `authors` (a list so a document that outlives one author says so).

`status: historical` is the useful one. It marks a document that was once true and is kept because
something still links to it. Nothing should link to it as current.

## Tags

Required on every document, and an explicit `tags: []` is valid in general schemas — in this public
corpus CI requires a non-empty `tags` list so every document remains discoverable.

**Tags carry two kinds of value, and they are used differently:**

- **Topics** — the subject. `proxmox`, `ssh`, `docker`, `bun`, `rust`. This is what a reader
  searches for and what `rg -l 'tags:.*ssh'` finds.
- **Categories** — the kind of document and its standing. `standards`, `runbooks`, `research`,
  `testing`, `security`.

Both go in the one `tags` list. A flat list is what `rg` and a tag index both want, and a nested or
namespaced scheme (`topic/ssh`) makes grepping harder rather than easier — the slash turns into a
character you have to escape in a pattern.

```yaml
tags: [proxmox, auth, standards] # two topics, one category
tags: [security, standards]      # one topic, one category
```

**Tag what a reader would actually search for** — the tool, the symptom, the version, the decision.
Not categories that describe the document rather than its subject: `notes` tells a reader nothing
they could not see from the path.

**Reuse before inventing.** A tag is only useful if it is used more than once, so before adding one,
check whether an existing tag fits:

```bash
rg -o 'tags: \[[^]]*\]' --no-filename | tr ',' '\n' | tr -d ' []' | sort | uniq -c | sort -rn
```

## Prose

**GitHub-flavored markdown.** It renders identically on GitHub, in editor previews, and on static
sites, so a document written here is readable everywhere without conversion.

That means GFM's own extensions rather than asciidoc's:

- Fenced code blocks with a language, always
- Tables with a header row, formatted so a person can scan them. See [Tables](#tables).
- Task lists
- Strikethrough
- Autolinks, and footnotes

### Tables

Format tables with
[markdown-table-formatter](https://www.npmjs.com/package/markdown-table-formatter) or `oxfmt`. It
pads each cell with spaces so the pipes line up in the source. A raw read has to show the columns.
Do not hand-align, and do not leave a row as one long line.

```sh
npx markdown-table-formatter path/to/file.md
```

A header row, then a separator row. No headerless table. Do not pass `--compact-tables` or any flag
that strips the padding.

### Admonitions

There is no GFM admonition, so use a blockquote with a bold lead. It renders on every platform and
is visible while skimming, which a paragraph starting with "Be careful" is not.

```markdown
> **WARNING:** A missing frontmatter field fails the CI gate loudly.
```

Use **NOTE** for context, **TIP** for a shortcut, **WARNING** for something that will cost time,
**IMPORTANT** for something that must not be missed.

### Lead with the failure

The reader arrived because something broke and wants to know what to do about it. Context comes
after the fix, if at all.

### State the version

Most traps in a technical corpus are version-specific, and an unversioned note becomes wrong silently.

## Versioning

**Version a document only when it is tied to something that has its own version** — a product, a
protocol, a library release. A procedure that is current this month and next month is `updated:` and
nothing else.

This is the exception that matters, because getting it wrong in either direction is costly. A policy
that quietly changes when nobody re-reads it is worse than an out-of-date one that announced itself.

## What is permitted

**Emoji are fine.** Except in:

- whitepapers
- legal documents
- company policies

**Procedures may use emoji**, including as step markers, where they aid scanning.

**Images and GIFs are permitted when they are entertaining and make a point.** A screenshot of the
error you are describing saves a paragraph; a decorative image is noise. If it does not change what
the reader does, leave it out.

**Mermaid diagrams are encouraged** for anything with structure: sequences, state, flow. GitHub
renders them natively, they diff as text, and they stay readable in a terminal.

```mermaid
flowchart LR
  A[Content written] --> B{Frontmatter valid?}
  B -->|Yes| C[Zero-leak gate]
  B -->|No| D[Fail CI]
  C -->|Clean| E[Published]
```

**draw.io / `.drawio` files are fine** for diagrams too complex for Mermaid. They do not diff well,
so keep the source in the repo rather than only the export.
