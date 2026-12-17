---
title: OpenCode 2 tells you to validate against its v1 schema
description: The v2 docs point `$schema` at a file that only knows v1 key names, so a correct v2 config is flagged as wrong. What breaks, what does not, and why the obvious fix is the dangerous one.
visibility: public
tags: [opencode, config, schema, tooling]
updated: 2026-10-12
status: published
authors: [neotales]
---

OpenCode 2 renames its config keys. The schema the v2 docs tell you to validate against still has
the old names. A **correct** v2 config therefore lights up with errors in any editor with JSON
Schema support, and the obvious fix — changing the keys until the errors stop — produces a config
that parses, loads, and silently enforces nothing.

Verified at `opencode v2.0.26`, 2026-10-12. Both halves of this will eventually be stale; the
version is the thing to check.

## The two shapes

|                 | v1                     | v2                         |
| --------------- | ---------------------- | -------------------------- |
| Key             | `permission`           | `permissions`              |
| Plugins key     | `plugin`               | `plugins`                  |
| Shape           | object keyed by action | **ordered array** of rules |
| Shell action    | `bash`                 | `shell`                    |
| Subagent action | `task`                 | `subagent`                 |

A v2 rule is `{action, resource, effect}`:

```json
{ "action": "read", "resource": "~/projects/*", "effect": "allow" }
```

Order is the semantics — **the last matching rule wins** — so `permissions` is an ordered document,
not a set.

## What is actually inconsistent

`https://opencode.ai/config.json` has `permission` and `plugin` at its root. It does **not** define
`permissions` or `plugins`. There is no v2 schema published at any of the obvious alternatives
(`/v2/config.json`, `/schema/config.json`, `/v2/schema.json` — all 404).

Meanwhile [the v2 config docs](https://opencode.ai/v2/docs/config/) say:

> The complete OpenCode configuration schema is available at opencode.ai/config.json
>
> Use the schema as the source of truth for available fields, accepted values, and nested
> configuration shapes.

And [the v2 permissions docs](https://opencode.ai/v2/docs/permissions/) state the opposite of what
that schema encodes:

> V1 uses different field and action names. In V2, use `permissions`, `shell`, and `subagent`
> instead of `permission`, `bash`, and `task`.

So the docs are internally consistent and the schema is simply behind. "Source of truth" is the part
that does not hold.

## What breaks

**Editor validation, and only editor validation.** `$schema` is an editor hint; OpenCode does not
fetch or enforce it. Two `opencode serve` runs confirm it — one with no `$schema` at all and a key
invented for the test, one with `$schema` present, both accepted and started with no warning:

```json
{ "permissions": [{ "action": "read", "resource": "*", "effect": "allow" }], "totally_bogus_key": 123 }
```

That is the good news and the bad news. Nothing rejects a wrong key, so the failure is always silent
— a v1 rule under a v2 binary is parsed, ignored, and reported as success.

Concretely, with the schema wired up you get:

- `permissions` and `plugins` underlined as unknown properties
- completion that offers only v1 names
- no warning that the file you are being nudged toward is inert

## The dangerous fix

The tempting move is to satisfy the validator: rename `permissions` back to `permission`, rename
`plugins` to `plugin`. The squiggles go away. The config still loads. **The permissions stop
applying**, and nothing anywhere says so — you find out when a path that is plainly allowed starts
prompting, or worse, never does.

Do not change a config to satisfy this schema. If a key is underlined, check the v2 docs and the
installed binary, not the schema.

## Working with it

Keep the `$schema` line and ignore the two false errors, or drop the line if the errors are worse
than the completion is good. Either beats editing the keys.

`opencode debug config` is the way to see what was actually loaded, with a caveat: it queries the
**running server**, which read the config at startup. It goes through `service.ensure` and attaches
to the managed service on port 49374. So it shows a stale config after an edit, and
`OPENCODE_SERVICE_PORT` does not redirect it — a running service wins and the command fails with
`Managed service port ... already in use`. `opencode service restart` is what makes an edit real.
Reading `~/.config/opencode/opencode.json` directly is the only way to see the file as it is on
disk.

The binary is the reliable authority in between schema updates. `permissions` resolves to a
`Permission.Rule` of `{action, resource, effect}` and a `Permission.Ruleset` array, matched with
last-wins:

```bash
strings -n 6 $(command -v opencode) | grep -o 'GW=[^;]*'   # Permission.Rule
```

Ugly, and the shape it prints has agreed with the v2 docs every time so far.
