---
title: A runbook is a procedure you can follow
description: What makes a runbook worth having, and the difference between one and a note that sounds like one.
visibility: public
tags: [runbooks, writing, standards]
updated: 2026-10-10
status: published
authors: [neotales]
---

A runbook exists so someone competent but unfamiliar can fix a thing at 3am without guessing. That
goal disqualifies most of what gets written under the name.

## It must be executable

A runbook that cannot be followed is a note. The test: can someone who has never seen this system
get from "this is broken" to "this is fixed" using only what is written, plus `grep`?

Concretely that means commands you can paste, paths that exist, and the expected output shown so a
reader can tell whether it worked.

## Lead with how you know

The first section answers "am I even in the right place". The symptom, the check, and what the check
looks like when the thing is healthy. A runbook that starts with context is a runbook someone will
abandon at 3am.

## Every step needs its failure mode

A step that cannot fail is not a step. For each one, say what it looks like when it goes wrong and
what to do then. This is the part people skip, and skipping it is why runbooks are read past rather
than used.

## Record what was deliberately not done

The most useful section, and the one most often missing. A reader who does not know a decision was
made will "fix" it. If a guard is narrow on purpose, say so and say why — otherwise the next person
widens it and reopens a closed question.

## Current state is a first-class fact

A runbook that says "not done" with the gate that is still open is more useful than one that implies
everything is green. A checklist drifts toward looking complete; writing the remaining gate down is
what stops that.

## Scripts

Where a step is more than a couple of commands, it is a script. Scripts live under `eng/`, grouped
by concern, each folder with a README covering how to run and test what is in it.

They are written with `node:test` and `node:assert/strict` so the same suite runs on node, bun and
deno. Two constraints are easy to break by accident: the filename must end in `.test.ts`, and
relative imports need the `.ts` extension — node requires it, bun and deno do not, so getting it
wrong passes on two runtimes and fails on the third.

See [scripting](../../standards/scripting.md) for the runtime decision and
[JavaScript and TypeScript standards](../../standards/javascript.md) for the full set of
portability rules.
