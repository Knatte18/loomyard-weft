## Goal

```markdown
## What was seen

`auto-button-inherit` landed on `main` as `2b7c69969` at 21:20:15 on 2026-12-25.
Its batten run then halted at Land at 21:20:30 with
`pull failed: fabricengine: warp remote diverged and local warp has unpushed commits; aborting, no changes`.

Another run, `several-languages-research`, had committed its landing `51b8d1cf2` to the prime's `main` at 21:20:27,
and that commit was pushed only some 20 seconds later.
Nothing had diverged: the prime's `main` was ahead of origin by one landing in progress.
Once the other push was through, `main` was level again.

The same halt hit `weave-batch-gate-parent-merge` four minutes later, at 21:24:12:
its own landing `d7b5a4c8e` was pushed at 21:23:56, and `csharp-farm-trial` committed `fce7dd22f` to `main` at 21:24:03.

## Likely cause, read from the code and not reproduced

`Fabric.Pull` reads a prime branch that is ahead of origin as level only when every commit past the tracking ref
is a landed tip whose push is owed (`primeAheadByOwedTips`, `FieldWarpOwed`).
A landing between its commit and its push is not yet recorded as owed,
so the pull falls through to `PullRefusalUnreached`.

## Workaround

`lym batten run <slug>` once the other landing has pushed.

## Expected

- A pull in the prime that meets another run's landing in progress waits for it or reads the branch as level.
  It never halts the run.
- A branch that is only ahead of origin is not reported as diverged.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - land-pull-halts-on-standing-merge-record (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
