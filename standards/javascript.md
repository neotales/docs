---
title: JavaScript and TypeScript standards
description: Runtimes, test framework choice, cross-runtime portability, and the findings that cost time.
visibility: public
tags: [standards, javascript, typescript, testing, portability]
updated: 2026-10-10
status: published
authors: [neotales]
---

Applies to `eng/`, `src/`, and any JavaScript or TypeScript code.

## Runtimes

**Tooling under `eng/` targets bun and deno. Node is not a target.**

Node is installed where web bundlers require it, so nothing is gained by pretending otherwise — but
no tooling script in `eng/` runs with node, so a node-specific habit is neither a defect nor
caught. A wrapper runtime such as VaelJS sits alongside as an automation target rather than
invalidating pure-TS portability.

Install both:

```bash
mise use -g bun@latest deno@latest
```

A missing runtime **fails** the test run rather than skipping. Portability is unverified until both
are present, and a suite that silently runs on one is the failure this exists to prevent.

## Testing

### Which framework

| What                                         | Use                                    |
| -------------------------------------------- | -------------------------------------- |
| A library that targets more than one runtime | **`node:test` + `node:assert/strict`** |
| A script with tests under `./eng`            | **`node:test` + `node:assert/strict`** |
| A webapp                                     | **vitest**                             |

The first two share a reason: the test file itself has to run unmodified on bun and deno, and
`node:test` is the only one of the three that both accept. Vitest depends on a Vite pipeline and a
bundler, which is exactly what a portable library must not require.

### `test` and `assert`, not `describe` and `expect`

**Use `test()` and `node:assert/strict`. Avoid `describe`, `it`, and `expect`.**

Bun provides `describe` and `it` as globals. Deno does not — they must be imported from `node:test`.
So a test file written the bun way passes on one runtime and fails on the other, and the failure is
`ReferenceError: describe is not defined`, which reads like a broken test runner rather than a
portability bug.

Using only `test()` removes the question. Grouping belongs in the name:

```ts
test('parseTags: rejects uppercase, because grep matching is case-sensitive', () => {
  assert.ok(tagShapeProblem('Proxmox')?.includes('not lowercase'));
});
```

`node:assert/strict` rather than `node:assert` — the non-strict version coerces, so `assert.equal`
silently accepts `'1' === 1`. The `/strict` import makes that a failure.

## Three portability rules that are not stylistic

Each one broke real cross-runtime test runs before being written down.

**Test filenames end in `.test.ts`.** `bun test` filters on the filename _before_ reading content
and refuses `probe.ts` outright.

**Relative imports carry the `.ts` extension.** Node requires it; bun and deno accept the
extensionless form. So the extensionless version looks fine everywhere it is likely to be tried and
is not portable.

**Deno needs `--no-check` plus permission flags.** `deno test` type-checks by default and rejects
`typeof Bun !== 'undefined'`, which bun executes happily — naming `Bun` directly is a type error
where the type does not exist. Runtime detection goes through a typed indirection that every
type-checker accepts and every runtime resolves:

```ts
function globals(): Record<string, unknown> {
  return globalThis as unknown as Record<string, unknown>;
}
// then: 'Bun' in globals()
```

**No TypeScript constructor parameter properties.** `constructor(readonly x: string)` compiles in
bun and deno and is rejected by a type-stripping loader that does not erase the syntax away. Assign
the field in the constructor body.

## Formatting and style

**`oxfmt` formats markdown and TypeScript, and it agrees with the bracing rule.** One-line
braceless `if` and `if`/`else` chains are left untouched across repeated runs, and braced loops stay
braced.

The rule:

1. `if` with a single-line body → braceless, on one line
2. `if` / `else if` / `else`, every body a single statement → braceless, on one line
3. everything else → braces, loops always

> **Why split-body braceless `if` statements are disallowed:** An earlier rule required a split body
> (`if (cond)\n  statement;`) for every braceless control statement including loops. That rule is
> what `oxfmt`, `prettier`, and `biome` all refuse to keep — measured on all three — so it could not
> coexist with a formatter at all. The one-line form carries the same information, is unambiguous,
> and is what the formatters already produce. Loops still take braces, which is where the ambiguity
> argument actually held.

Linting is `vp lint` (`oxlint`) over everything; markdown semantics are `markdownlint-cli2`.

## Measured cross-runtime traps

Generalisable findings from cross-runtime testing that cost debugging time:

**An unhandled rejection is not a no-op, and the runtimes disagree about it.** Deno hands an
unhandled rejection to a listener and carries on; node ends the run on it. The same source passes in
one lane and fails in another, so a cross-runtime baseline earns its keep on this specifically — not
on runtimes disagreeing about output. A connection that closes while an operation is pending must
not reject into a promise nobody awaits.

**`deno publish --dry-run` exits 0 while reporting warnings.** A build that reads only the exit
status calls a workspace clean when Deno could not fully resolve it. Several
`unanalyzable-dynamic-import` warnings can sit in a tree that way. The warning fires when a local
binding is named `require`, `module`, `exports`, `__dirname`, or `__filename` and called with a
dynamic argument — the analyzer reads the name and not the code. **Name the binding for what it
does**: `entryAt`, not `require`.

**A lane's result must not depend on which lane was selected.** With no test files, `deno test`
exits 1, `bun test` exits 1, and `node --test` exits 0. Left alone the same package is red in one
lane, green in another and silent in the rest, so "the tests passed" means something different
depending on the flag. Fix it generically rather than by naming the package, print the skip reason,
and make it narrow — only zero test files may be skipped, so a failing suite is never turned green.

**A round-trip test proves a codec is consistent, never that it is right.** Three SFTP packet
numbers derived from list position rather than protocol constants passed every test when both ends
of the round trip were the same package, leaving the surface unusable against any real server. A
client and a server that share a mistake talk to each other perfectly.

**Portability across operating systems needs a static gate.** A static source scan gives the same
verdict on every platform, which is the only kind of check that can stand in for running the suite
on a host nobody has. Four rules that matter: a literal _beginning_ `/tmp`, `/etc`, `/home` and
friends (anchored at the start, so a path in a message is not a finding); `node:path`'s `join`
written out by hand as `a + "/" + b`; `process.getuid`, `os.userInfo()` and `os.homedir()` with no
platform check — `os.userInfo()` answers `DOMAIN\user` on Windows; and file `mode:` on Windows,
where the mode is ignored and a private file inherits its directory's ACL. A platform check or an
opt-out marker anywhere up to the previous column-zero declaration counts as guarded.

**A stale committed build directory is a workspace member.** A package rename leaves committed
`node/<old>` output that still looks like a `packages: ["*"]` member and would still be published.
Only a gate asking "is this committed output still generated by something?" finds it.

**A per-test timeout must be budgeted against the sum of the test's work.** And a shared daemon is a
trap: excluding it from a lane and asserting on its state, because a suite that skips on a missing
capability proves nothing unless one leg fails outright.
