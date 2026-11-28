# Gate reuse names its source run; billed, manual, opted-out tiers rerun

A run often gates the same tree twice, such as a review fix's gate followed by the landing gate, or a batch gate followed by the plan-level verify.
`lym gate test` already skips such a tier through its green record (`internal/gatecli/green.go`).
That record is keyed by the clean worktree's tree, the tier's fingerprint (command, env, targets and the rest of its declaration), the module and the args.
This change closes the gaps between that record and what a reused tier must guarantee.

## What changes

- **A reused tier names the run it reuses.**
  Each green entry now keeps the log path of the run that passed (`run` in `green.json`).
  A carried tier's run record lists those paths as `reused_from`, and a stderr line before its summary line names them.
  An entry carried over inert-only history keeps the ancestor entry's run.
  An entry written before this change names no run, and the line says so.
- **The billed tier and manual tiers are never reused.**
  `gateslot.BilledTier` and a tier marked `manual` run only when a call names them, so a call that names one wants it run.
  Their passes are still recorded, so one can still serve as the base of a computed scope.
- **A gate key can opt out.**
  `gate.gates.<key>.reuse: false` keeps the key's call from carrying any tier, the inert-history carry included.
  The call still records its own passes, so a later call of another key can reuse them.
  This key is separate from `--no-carry` and a tier's `carry: false`, which also widen the tier to a whole run.
  An opted-out key keeps its scope.

## Design decisions

- The record stays per worktree, in the worktree's never-tracked gate directory.
  That is already machine-local, so no pass crosses machines.
  The repeated gates the change targets both run in the same worktree:
  a review fix's gate and the landing gate run in the task worktree,
  and the landing batch gate checks its chain commit out in the leader's own task worktree.
- An exact match for the landing gate after its merge and for the batch gate's chain commit comes from the tree key:
  a pass is reused only on the same tree hash.
  The existing carry over inert-only history from an ancestor stays as it was, gated by `gate.inert_paths`.
- A dirty worktree, an untracked non-ignored file, a changed tier declaration or build step, and a failed or abandoned run already took no reuse.
  `lym gate report` already counts carried tiers apart from tier runs in its `carried` column, and that column now counts every reused tier.

## Tests

- `TestGreenRecord` gains rows for the billed tier, a manual tier and an opted-out key, each keeping its invocation despite a whole entry.
  It also checks that a carried whole entry reports the run it names.
- `TestGateTest_Scenario` checks that a second call's carried record names the first call's run log.
  A new case runs `tier0`, `tier3` and a manual tier twice under one key, and only `tier0` is carried.
  A key with `reuse: false` then runs `tier0` again and records a whole entry naming its own run.

## Merge danger

**Door:** two-way
**Blast radius:** gate
