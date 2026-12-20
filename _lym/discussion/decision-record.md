## Goal

````markdown
Imported from [issue #515](https://github.com/Knatte18/loomyard/issues/515).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `.lym/`.

A run halted at Preflight, its first row, before any work, because the worktree-clean check counted lym's own `.lym/` directory as an uncommitted code change.

Halt note, quoted:

```
loom halted blocked at Preflight
preconditions not met: worktree-clean: uncommitted code changes: ?? .lym/; way forward: commit or stash the code changes with git, and commit the _lym changes with `lym fabric commit`, then re-step; a session lym refuses the verb from reports status: FAILED and the orch runs it
anomaly: escalation-to-human
history: Preflight / stuck
```

Why abnormal: `.lym/` holds lym's records, logs and traces, which lym itself writes into the worktree.
No agent or task change made it.
A freshly stepped run should not need a human to commit or ignore lym's own state before Preflight passes.
The way forward offered (commit code changes with git) does not fit either, since `.lym/` is not code.

What to do: have the worktree-clean check ignore `.lym/` (and the other lym-owned directories), or make lym ensure they are ignored in the worktree before the check runs.
If the directory can legitimately be untracked in some setup, make the refusal name that cause and its fix instead of the generic code-changes advice.

Provenance: frosk-c1-replica-fix/loom-halt.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - later-gates-count-untracked-dot-lym (class design, severity MEDIUM, open in rounds 1)
  - other-lym-owned-entries-still-refused (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
