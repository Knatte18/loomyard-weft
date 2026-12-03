---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed unconditional walk fails TestComputeTiming_WalksTheRecordsBranchOnce (internal/reportengine/timing_test.go, walks of the records branch = 5; want 1) and walks the history for every run with no implementer, darn and hardener runs included. Both histories are walked instead when the tip holds either implementer's state file, which covers a rework followed by the other implementer. A tip holding neither file still reads no waits."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1.** `readBatchWaits` ends a wait at the earlier of the state file's next commit and the start of an attempt of a waiting batch that the next copy records after the wait opened (`waitEnd`).
  The new `weaverengine.ParseState` decodes a committed copy.
  Webster's copies record no attempts here, so its close is unchanged.
  The unverified fact in the `fix` key: `_lym/weaver` has a commit path beyond the row's own (`internal/weavercli/wiring.go:115`).
  The change does not depend on there being none, since the start is read from whichever copy comes next.
- **F2.** `_lym/landing/summary.md` names `dobby` as the blast radius and says under `## What changes` that the split moves the row-overrun stall bound.
  `lym loom validate-description` passes.
- **F3, fixed differently.** `holdsImplementerState` gates the walk on the tip holding either state file, and each file's history is then walked whether or not the tip holds it.
  The unverified fact in the `fix` key: `gitrepo`'s `Log` walks every first-parent commit from the tip back to `Since` and diffs each against its first parent (`internal/gitrepo/historyreads.go:181-247`), so a path no commit touches costs the whole walk and returns nothing.
  The matching design-decision bullets in the change description are updated.
- **F4.** `websterStateRel` is deleted and its calls use `websterengine.StateRel()`.
- **F5.** The comment above `PhaseReview` names the Harden rows.

Red-checks, both in the waiting-batch row of `TestComputeTiming`, which gained the landed run `rewoven` (tier 0):

- With `waitEnd` ignoring the attempt's start, it failed: `run rewoven wait batch_waiting = 1500; want 600`.
- With the walk skipping a file the tip lacks, it failed: `run rewoven wait batch_waiting = 0; want 600`.

A comment-layout check then refused two wrapped lines in the `readBatchWaits` doc comment, which is rewritten one sentence per line.
No code changed in that repair.

The gate over `internal/reportengine` and `internal/weaverengine` passed before that repair: 379 passed, 0 failed.
The gate over `internal/reportengine` passed after it: 201 passed, 0 failed.

## Self-check

- fix-code-correctness, LOW, a running resumed attempt in a run in flight still counts as waiting: fixed. The `readBatchWaits` comment, `internal/reportengine/doc.go` and the change description state the limit, since committed history holds nothing that would close the wait.
- fix-consistency, LOW, `restorableVersion` still decodes a committed copy itself: fixed, it calls `ParseState`.
- fix-consistency, LOW, the design-decision bullet states no limit on when the start closes the wait: fixed, merged with the fix-code-correctness finding.
- fix-proposal, LOW, F1's changed texts do not say a running attempt counts as waiting: fixed, merged with the fix-code-correctness finding.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
