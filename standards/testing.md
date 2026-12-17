---
title: Testing against a shared daemon
description: Excluding the shared daemon from a lane and asserting on its state, so the suite cannot pass vacuously.
visibility: public
tags: [standards, testing]
updated: 2026-10-09
status: published
authors: [neotales]
---

Never silently skip a capability. If a lane cannot run, say so and fail in at least one leg. A green
run where everything skipped proves nothing, and it looks exactly like success.

Rules that have each caught something:

- Never commit in a worktree another agent is using. Verify commits in a throwaway worktree.
- A per-test timeout must be budgeted against the _sum_ of the work the test does, not against an
  intuition of how long it "should" take.
- A guard placed where it cannot run hides by looking effective: a refusal and a crash are both a
  non-zero exit. Prove a guard is load-bearing by applying the mutation it warns about and checking
  that a test fails.
- When a test name and its assertion disagree, it still passes and still counts as coverage.
