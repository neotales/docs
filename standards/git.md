---
title: Git conventions
description: Commit prefixes, branch names, the release branch, worktrees, and how pull requests are used here.
visibility: public
tags: [standards, git, workflow]
updated: 2026-12-12
status: published
authors: [neotales]
---

Shared conventions across all repositories.

## Branches

**`dev` is the integration branch. `main` and `master` do not exist.**

```bash
git switch dev              # start here
git switch -c feat/ssh      # branch off dev, always
```

Branch names carry the same tag as the commit that lands on them:

```text
feat/<context>      features/<context>      wip/<context>      chore/<context>
fix/<context>       docs/<context>          refactor/<context>
test/<context>      build/<context>         perf/<context>
```

`context` is a word or two about the work, not an issue number and not a restatement of the title.
`feat/ssh`, not `feat/fix-the-ssh-key-verification-bug-that-was-breaking-clone`.

## Commits

Prefix, scope when it helps, then a subject that says **what the commit accomplishes** — not which
files it touched. The diff already lists the files.

```text
feat(ssh): verify the host key before trusting a pinned HostName
fix: stop the daemon log rotating forever
docs(proxmox): record that PVEAdmin omits Sys.Modify
chore(deps): pin workerd to the compat date
wip: checkpoint the classifier before the emitter lands
```

**A monorepo or a multi-area repo scopes the prefix.** The scope names the library or area the
change belongs to, so a log can be filtered and a revert can be reasoned about.

```text
feat(ssh): ...
fix(keepass): ...
docs(docker): ...
```

**Include a ticket number when one exists**, at the end of the subject or on its own line:

```bash
fix(keepass): derive the Argon2 key at the KeePass default cost   # TS-014
```

No ticket, no reference. Never invent one.

### The prefix set

`feat` `fix` `docs` `chore` `wip` `refactor` `test` `build` `perf`

`wip` is for a checkpoint that is not finished — a long session partway through something. It is not
a substitute for a good subject.

### When to commit

**Commit often, and only on a green tree.** The common tasks are the gate — whichever of these the
repo actually has:

```bash
pnpm lint        # also: vp lint
pnpm fmt:check   # also: vp fmt --check
pnpm build
pnpm test
```

**The bar is "no warnings or errors that are not deliberately ignored."** A warning suppressed
through the repo's own mechanism — such as a linter disable with a written reason — is a decision
someone made and is not noise. A warning nobody has looked at is not green, because nobody knows
what is in it. Suppressing one to get the commit through is the thing this rule exists to prevent;
if it was not worth reading, it was not worth silencing either.

**Commit smaller rather than less often.** A commit that does one thing is reviewable, revertable
and bisectable; a commit that does five is none of those, and a bisect lands on a commit that cannot
be reverted alone. On a branch or a worktree, several small commits are much of the point of having
one — so "commit often" and "commit small" are one rule, not two.

**A red gate is a reason to commit less, not a reason to lower the bar.** If the failure is
unrelated to this work, fix it or hold the commit. Committing through it anyway is acceptable only
when it is said out loud: which gate is red, and why the commit went ahead regardless.

### Pushing

**How often a branch is pushed is the project's or the maintainer's call.** A push is not a local
action: it runs CI, it can rewrite a remote branch, and it is visible to everyone else on the repo.
Ask, or follow what the repo already does — and do not treat a local commit as permission to push it.

**Committing and pushing are separate decisions.** Commit locally as often as the work justifies.
Pushing is a decision about shared state, made by whoever owns that state.

## Releases

**Every release has a tag, and the build comes off the tag.** Not off a branch, not off `dev`.

For binary and container releases, use the [default build matrix and artifact labels](binary-releases.md).

```bash
git switch dev
git pull
git tag -a v1.2.0 -m "1.2.0"
git push origin v1.2.0
# build from the tag
```

**If a release looks risky, take a prerelease and increment it until the problems are gone.**

```text
v1.2.0-alpha.1   v1.2.0-alpha.2   v1.2.0-beta.1   v1.2.0-rc.1   v1.2.0
```

**The code does not have to change between prereleases.** Re-tagging identical code is the right
move when the problem was in packaging, CI, or the registry — and it is the only way to know the fix
worked, because the next build is from a known state.

## Worktrees

**Keep worktrees in a dedicated sibling directory (e.g., `$WORK_DIR/trees/`).** One directory per
worktree, named for the branch.

```bash
git -C "$WORK_DIR/<repo>" worktree add "$WORK_DIR/trees/feat-ssh" feat/ssh
```

**Clean them up when the work is done.** A worktree left behind is a stale checkout someone will
eventually search by mistake. Remove the directory and prune the administrative entry:

```bash
git -C "$WORK_DIR/<repo>" worktree remove "$WORK_DIR/trees/feat-ssh"
git -C "$WORK_DIR/<repo>" worktree prune
```

**Never commit in a worktree another agent is using.** Verify a commit in a throwaway worktree
instead.

### When to use them

**A new project works on one branch until it is past the initial violation stage** — the period
where the shape is still moving and a branch is ceremony. After that, **use worktrees for batches of
work.**

The reason is contention, not tidiness: once several work streams are in flight, a shared checkout
means stashing, and stashing is how work gets lost or lands on the wrong branch.

## Pull requests

**Not required for single-maintainer changes.** Self-review is a real review when working solo.

**When a PR is opened, a human reviews and approves it.** Creating the PR is the agent's job when PR
delivery is requested, not a question to ask first. Open it, describe it properly, and let the human
decide.

A PR description says what changed and why, what it was verified against, and what was left out. It
does not restate the diff — the diff is right there.

```markdown
## What

One paragraph. The change in the terms a reader would recognise.

## Why

The problem it solves. Link the ticket if there is one.

## Verified

Commands run and their outcome. "Presumed to work" is not verification.

## Not done

What is deliberately out of scope. This is the section that stops a reviewer
guessing.
```
