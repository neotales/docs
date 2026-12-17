---
title: How each agent harness finds AGENTS.md
description: Codex, Claude Code, OpenCode, Pi and Cursor — where each looks, in what order, and why one shared file works.
visibility: public
tags: [agents, tooling, harness]
updated: 2026-10-10
status: published
authors: [neotales]
---

All five read `AGENTS.md`. They differ in what else they load, and two of them will happily load
more than one file at the same level — which is where conflicting context comes from.

This is about **instruction files**. **Subagent definitions** are a separate mechanism with separate
formats, and OpenCode changed shape between v1 and v2 — see
[how each harness defines a subagent](./harness-subagents.md).

## What each one does

| Harness         | User-level              | Project                              | Notes                                                            |
| --------------- | ----------------------- | ------------------------------------ | ---------------------------------------------------------------- |
| **Codex**       | `~/.codex/AGENTS.md`    | root → cwd, one per directory        | `AGENTS.override.md` wins over `AGENTS.md` in the same directory |
| **Claude Code** | `~/.claude/CLAUDE.md`   | `./CLAUDE.md`, `.claude/CLAUDE.md`   | **Reads `AGENTS.md` only when no `CLAUDE.md` exists**            |
| **OpenCode**    | `~/.config/opencode/`   | `opencode.json` `instructions` array | Explicit list; no automatic discovery to rely on                 |
| **Pi**          | `<agent-dir>/AGENTS.md` | `AGENTS.md` in cwd and parents       | `AGENTS.override.md` replaces it in the same directory           |
| **Cursor**      | n/a                     | `.cursor/rules/*.mdc`                | `alwaysApply: true` rules apply to every prompt                  |

## The two that need care

**Claude Code is the trap.** By default it reads `AGENTS.md` _only if_ there is no `CLAUDE.md` or
`CLAUDE.local.md` anywhere in the working directory or above it. Adding a `CLAUDE.md` for any reason
silently stops `AGENTS.md` loading. The fix, if you want both:

```json
{
  "pluginConfigs": {
    "cc-plugin-agents-md@builtin": { "options": { "instructionFiles": "claude-md-and-agents-md" } }
  }
}
```

Requires v2.1.277+. Below that, Claude reads `CLAUDE.md` only, and the fallback is a `CLAUDE.md`
containing `@AGENTS.md`. **Use the import, not a symlink** — creating a symlink on Windows needs
Administrator or Developer Mode, and git checks one out as a plain text file unless `core.symlinks`
is on, which leaves a one-line `CLAUDE.md` where the instructions should be.

**OpenCode needs the list spelled out.** It does not auto-discover `AGENTS.md`; the `instructions`
array is what loads them. `{env:VAR}` and `{file:path}` substitutions work there, so a path can come
from the environment.

## Ordering, where it matters

Codex and Claude Code both concatenate rather than override: root first, deeper directories later,
and Claude appends `CLAUDE.local.md` after `CLAUDE.md` at the same level. Both docs are explicit
that **when two files contradict, the model may pick either one**.

That is the whole argument for one instruction file per directory rather than two that overlap. It
is not a precedence bug; there is no precedence to have. The model is left to guess.

## What this means for the setup

- One `AGENTS.md` per repo, committed. Every harness reads it without configuration.
- Do **not** add a `CLAUDE.md` alongside it unless you need Claude-specific rules, and if you do,
  use `@AGENTS.md` and set `instructionFiles` to `claude-md-and-agents-md`.
- Work-wide rules can live as a symlink at `$WORK_DIR/AGENTS.md`, installed by script. It duplicates
  nothing, because it holds only what is true in every repo under `$WORK_DIR`.
- OpenCode's `instructions` array points at both, so it does not rely on auto-discovery.

Symlink permissions are the reason a shared work-wide file works best as a symlink rather than a
copy: a copy drifts silently. On Windows a symlink needs Developer Mode or Administrator, which is
why an install script should report rather than fail silently.
