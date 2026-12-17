---
title: How each harness defines a subagent
description: File format, location and frontmatter for OpenCode, Claude Code, Codex, Pi and Cursor — verified against current docs, and why it makes drift checkable.
visibility: public
tags: [agents, tooling, harness]
updated: 2026-10-10
status: published
authors: [neotales]
---

Companion to [how each harness finds AGENTS.md](./harness-instructions.md). That one covers
instruction files; this covers **subagent definitions**, and the two do not behave the same way.

Verified 2026-10-10 against each vendor's current documentation, against **OpenCode v2** — the docs
at `/docs/` are v1, and the agent page there describes a format v2 no longer accepts, so the two
pages disagree and only `/v2/docs/` matches an install. Formats change; re-check before relying on a
field, and state the version.

## The short version

| Harness         | Location                                          | Format    | Name comes from  | Required frontmatter                                       |
| --------------- | ------------------------------------------------- | --------- | ---------------- | ---------------------------------------------------------- |
| **OpenCode v2** | `~/.config/opencode/agents/`, `.opencode/agents/` | MD + YAML | **the filename** | `description`; `mode` must be set or it is a primary agent |
| **Claude Code** | `.claude/agents/`                                 | MD + YAML | the `name` field | `name`, `description`                                      |
| **Pi**          | `.pi/agents/**/*.md`                              | MD + YAML | the `name` field | `name`, `description`                                      |
| **Cursor**      | `.cursor/agents/`                                 | MD + YAML | the `name` field | none — everything is optional                              |
| **Codex**       | `.codex/agents/`                                  | **TOML**  | the `name` field | `name`, `description`, `developer_instructions`            |
| **Antigravity** | `~/.gemini/config/agents/`, `.agents/agents/`     | MD + YAML | the `name` field | `name`, `description`; `model` must be a tier token        |

**Four of the five are markdown with a YAML header, and the file body _is_ the system prompt.**
Codex is the exception: it is TOML, and the instructions are a string value inside it.

That single fact is what makes drift checkable — see the last section.

## OpenCode

> **Version matters here.** v2 reworked agent configuration, and the differences are not cosmetic.
> This section is **v2** (verified against `2.0.25`). The v1 shape is listed at the end so the
> difference is visible rather than something to rediscover.

`~/.config/opencode/agents/<name>.md` for all projects, `.opencode/agents/<name>.md` for one. **The
filename becomes the agent name**, so `junior-developer.md` is the agent `junior-developer`. A
nested path becomes part of the id: `.opencode/agents/team/reviewer.md` is `team/reviewer`.

```markdown
---
description: The default coder. Whole lifecycle, validates its own work.
mode: subagent
model: openai/gpt-6-luna
permissions:
  - action: shell
    resource: git push *
    effect: ask
  - action: edit
    resource: '*'
    effect: allow
---

The persona body goes here, verbatim.
```

- `description` is **required** — it is how a primary agent decides what to delegate.
- **`mode` defaults to `primary`, not `all`.** In v1 a new custom agent defaulted to `all`; in v2 it
  is primary. A persona meant to be a subagent that omits `mode: subagent` becomes a primary agent,
  and nothing complains until someone tries to launch it.
- `permissions` is an **ordered list**, not a nested object. Each rule has `action`, `resource` and
  `effect` (`allow` / `ask` / `deny`), both fields take wildcards, and **the last matching rule
  wins** — broad rules first, exceptions after. Global `permissions` apply before agent-specific
  ones, so an agent can narrow them.
- The shell action is **`shell`**, not `bash`.
- Which children an agent may launch is a permission too: `action: subagent` with the child id as
  the resource. `effect: deny` on `*` removes it from the tool description entirely, so the model
  will not attempt it.
- `model` is `provider/model` with an optional `#variant`, e.g. `anthropic/claude-sonnet-4-5#high`.
  A subagent uses its configured model, or inherits the parent's when it has none.
- `steps` caps model steps; on the last one tools are removed and a summary is requested.
- `hidden` removes it from listings and the subagent catalog. That is visibility, **not security** —
  restrict behaviour with permissions.
- In JSONC the equivalent field is `system`; in a markdown agent, the body.

### v1 → v2

| v1                                 | v2                                     |
| ---------------------------------- | -------------------------------------- |
| `permission:` — nested object      | `permissions:` — ordered list of rules |
| `bash`, `edit` as object keys      | `action:` / `resource:` / `effect:`    |
| `permission.task` for child agents | a rule with `action: subagent`         |
| `mode` defaulted to `all`          | `mode` defaults to `primary`           |
| built-in `scout` subagent          | **removed** in v2                      |

**Do not use `temperature`, `top_p`, `prompt`, `permission`, `tools`, `disable` or `maxSteps` in new
v2 agent config** — the v2 docs list them as legacy. A v1-shaped permissions block will not fail
loudly; it will simply not restrict anything, which is the dangerous direction.

Built-ins in v2 are `build`, `plan`, `general` and `explore`.

## Claude Code

`.claude/agents/*.md` for a project, `~/.claude/agents/` for all projects. Plugins can ship an
`agents/` directory too. **Identity comes from the `name` field, not the filename.**

```markdown
---
name: junior-developer
description: The default coder. Whole lifecycle, validates its own work.
tools: Read, Grep, Glob, Bash, Write, Edit
model: sonnet
effort: medium
---

The persona body goes here, verbatim.
```

- `name` and `description` are the only **required** fields.
- `model` takes an alias (`sonnet`, `opus`, `haiku`, `fable`), a full id, or `inherit`. `effort`
  takes `low`, `medium`, `high`, `xhigh`, `max`, subject to the model's support.
- `tools` is an allowlist and `disallowedTools` a denylist; denylist applies first. Both accept
  `mcp__server` and `mcp__server__*` patterns.
- `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `hooks`, `memory`, `background`,
  `omitClaudeMd` (v2.1.271+) and **`isolation: worktree`** are also available. That last one is the
  harness-native way to satisfy a worktree-per-agent rule.

### Three things that fail silently

This is the part worth knowing before generating files into it:

1. **A file with no `name` is skipped without any message in the session.** It is treated as
   documentation sitting beside the agents. If a source persona has `description` but no `name`,
   a straight copy will silently not load.
2. **An opening `---` that is not the file's first line** means the file is read as having no
   frontmatter, and is likewise skipped.
3. **Bad YAML, or a `name` with a `:`, a leading `-`, or over 256 characters** — skipped, logged
   only to the debug log. Run with `--debug` to see it.

`claude plugin validate .claude/agents` checks a directory for unparseable frontmatter without
starting a session.

### The description budget

**Combined descriptions across all custom subagents are capped at 15,000 tokens.** Past that Claude
Code warns at startup and the ones that do not fit are not registered. Descriptions load into every
session; prompt bodies do not. Cursor says the same thing from the other side and puts the detail in
the body.

## Pi

`.pi/agents/**/*.md` in standard Pi, `~/.pi/agent/agents/**/*.md` for user scope. Also MD + YAML,
body is the system prompt.

The frontmatter surface is much larger than the other harnesses — `tools`, `excludeTools`,
`allowedAgents`, `maxSubagentDepth`, `timeoutMs`, `toolTimeoutMs`, `acceptance`, `memory`,
`systemPromptMode`, `inheritProjectContext`, `inheritSkills`, `defaultContext`, `launcher`,
`machine`, and more. Two matter for a persona:

```markdown
---
name: reviewer
description: Reviews a change against the standards
advertise: true          # required for the parent to discover it at all
model: claude-haiku-4-5
thinking: high           # appended as a `:level` suffix on model
allowedAgents: scout     # restrict which agents this one may launch
---
```

- **`advertise: true` is opt-in.** Without it the agent is launchable by name but invisible to
  parent-prompt discovery. This is the single easiest thing to get wrong.
- `thinking` is appended to `model` as a `:level` suffix; a suffix already on `model` wins.
- `allowedAgents` only narrows an existing nesting grant.
- **Built-in agents are `scout`, `researcher`, `evidence-auditor`, `worker`, `reviewer`, `oracle`,
  and `delegate`.** A user or project agent with the same name shadows the built-in wholesale — it
  does not inherit the fields it omits.

`pi-subagents` is a third-party extension, not part of Pi; `tintinweb/pi-subagents` is a different
one with a different format. Anything Pi-specific is tied to whichever extension is installed.

## Cursor

`.cursor/agents/*.md`, or `~/.cursor/agents/` for user scope. MD + YAML, body is the system prompt.

```markdown
---
name: reviewer
description: Reviews a change against the standards
model: claude-opus-5[effort=high]
readonly: true
is_background: false
---
```

- **Nothing is required.** `name` defaults to the filename.
- `model` takes `inherit` or a specific id. Per-model options are appended in square brackets:
  `claude-opus-5[effort=high,context=300k]`. This is a different syntax from every other harness.
- Tool control is one boolean, `readonly` — no allowlist, no per-tool rules.
- `is_background: true` runs it without blocking the parent.

### Cursor reads the other harnesses' directories

Also scanned, as compatibility fallbacks: `.claude/agents/` and `.codex/agents/`, at both project
and user scope. **`.cursor/` wins on a name conflict**, and project scope beats user scope.

That cuts two ways. It may mean one Claude-format file serves both harnesses — or that the same
persona gets registered twice under different mechanisms and its description is paid for twice.
Worth deciding deliberately rather than discovering it.

### Its own advice, which constrains us

Cursor's docs are unusually direct about this, and the numbers are worth keeping:

- "**Don't create dozens of generic subagents.** 50+ subagents with vague instructions is
  ineffective — Agent won't know when to use them, and you will waste time maintaining them."
- "**Start with 2-3 focused subagents.** Add more only when you have clear, distinct use cases."
- "**Overly long prompts.** A 2,000-word prompt doesn't make a subagent smarter. It makes it slower
  and harder to maintain."

Focused personas with distinct responsibilities stay effective; bloated or generic prompts do not.

## Codex

**`.codex/agents/*.toml`**, or `~/.codex/agents/`. Not markdown.

```toml
name = "reviewer"
description = "Reviews a change against the standards"
model = "gpt-6.1-sol"
model_reasoning_effort = "medium"
sandbox_mode = "read-only"
developer_instructions = """
The persona body goes here, as a TOML string.
"""
```

- `name`, `description` and `developer_instructions` are all **required**.
- Other `config.toml` keys are accepted and apply as configuration layers, so `sandbox_mode`,
  `mcp_servers` and `skills.config` work here.
- Built-in agents are `default`, `worker` and `explorer`; a custom agent of the same name wins.
- Subagent workflows are **enabled by default** in current releases.

### This is the one that needs real transformation

The persona body becomes the **value of a TOML string**, not a copy of a file. That has
consequences:

- `"""` inside the body would terminate the string. Escape it or pick a different delimiter.
- The persona's own YAML frontmatter must be stripped — it is not the file's frontmatter here.
- A generated Codex file cannot be a copy; it is a re-encoding, and the check for it has to account
  for that.

One caveat: `openai/codex` issue #15250 reports custom subagents in `.codex/agents/` not being
accessible. Not verified as fixed or still open.

## Antigravity

`~/.gemini/config/agents/*.md` for user scope, `.agents/agents/*.md` (or `.agents/agents/<name>/AGENT.md`)
for project scope. Verified against `agy agents` on 2026-11-24.

```markdown
---
name: reviewer
description: Reviews a change against the standards
model: pro
mainAgent: false
subagent: true
---

The persona body goes here, verbatim.
```

- `name` and `description` are **required**.
- **`model` accepts only tier tokens: `inherit`, `flash_lite`, `flash`, or `pro`.** Passing a
  literal model id like `gemini-4-neon-high` or a display name like `Gemini 4 Neon (High)` causes
  `agy` to **silently drop the entire file** with no error.
- `mainAgent` and `subagent` control whether the agent is directly launchable via `agy --agent` /
  `/agents` and/or delegatable via `invoke_subagent`.
- **`tools` is mandatory for write, shell, and subagent access.** Omitting `tools` falls back to a
  minimal 6-tool read-only set (`read_file`, `search_web`, `generate_image`, `manage_task`,
  `send_message`, `schedule`). `enable_write_tools` / `enableWriteTools` are ignored, and
  `tools: ["*"]` fails with `unknown component: tool "*" not found in registry`. List exact tool
  registry names (`read_file`, `write_file`, `edit_file`, `run_command`, `invoke_subagent`,
  `define_subagent`, `manage_subagents`, `send_message`, `search_web`, `manage_task`, `schedule`,
  `ask_question`, `update_steps`).
- A leading YAML comment banner (`# Generated from ...`) is accepted.

## Why this makes drift checkable after all

Variant drift across harnesses cannot be checked cleanly by hand-diffing prose, because variants
legitimately differ in frontmatter. **That is only true for hand-written variants.**

For Markdown-based harnesses, the body is _identical_ — the persona, copied. Only the YAML header
differs, and the header is mechanical. So the check is not a prose comparison at all:

**Regenerate every variant and assert the tree is unchanged** — `git diff --exit-code` after the
generator runs. Body equality falls out for free. No similarity metric, no tolerance, no allowlist
of legitimate differences.

Codex needs the same treatment with one extra step: re-encoding into a TOML string is deterministic,
so the same check works, provided the generator is the only thing that writes those files.

Once a generator exists, the check is nearly free — and "a variant was edited by hand" becomes a
diff nobody can explain.
