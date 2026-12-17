# Guides

Failure-first operational notes for AI agent harnesses, Docker, Git/SSH, Proxmox, and runbook authoring.

## Agent Harnesses

- [How each agent harness finds `AGENTS.md`](agents/harness-instructions.md) — Codex, Claude Code, OpenCode, Pi, and Cursor instruction-file precedence and pitfalls.
- [How each harness defines a subagent](agents/harness-subagents.md) — Subagent frontmatter, TOML vs Markdown formats, and silent-drop traps across harnesses.
- [OpenCode 2 schema mismatch (`v1` vs `v2`)](agents/opencode-v2-config.md) — Why `$schema` flags valid v2 `permissions` configs and how to verify loaded config.

## Infrastructure & Tooling

- [Docker Compose `json-file` log rotation](docker/log-rotation.md) — Explicit `max-size` / `max-file` limits and systemd `Before=docker.service` deadlock prevention.
- [SSH retry deadlocks (`MaxAuthTries` & `PerSourcePenalties`)](git/ssh-auth-failures.md) — Why scripted retries lock out the source IP before key exchange.
- [Proxmox VE API authentication (`pve-manager` 9.2.20)](proxmox/api-auth.md) — Why HTTP Basic auth returns `401` and how API token ACL intersections work.

## Documentation & Operations

- [A runbook is a procedure you can follow](runbooks/writing-a-runbook.md) — Executable, failure-first runbook standards.
