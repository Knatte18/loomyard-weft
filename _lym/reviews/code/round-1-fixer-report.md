---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The mismatch return and the halted exemption are as proposed, but a child part kept with no listed child status never counts as current. The proposed rule (current whenever nothing was written) would hide the pair-absent stop again from the second tick on, since a not-found read records a zero ChildSeen that the next listing matches."
  - id: F3
    disposition: fixed-differently
    reason: "The comments state the rule the code keeps, which adds to the proposed wording that the child status must be there."
  - id: F4
    disposition: fixed-differently
    reason: "A failed pair lookup or child stat leaves the run out as proposed, except an error wrapping lymcwd.ErrInvalidAnchor, which still fails the call: battenRunsWhere documents that an invalid anchor marker is not skipped like a read failure."
---

# Burler code round 1: fixer report

## Changes

Commits `00a940525` (F1 to F4) and `db29fc8ae` (self-check fixes).

- F1: `judgeRun` in `internal/battencli/dobbyreads.go` reads and judges a run between two equal child status times,
  in at most `maxJudgePasses` passes, for the first judgment and the code-tip re-judge.
  A run that never settles is left out of the tick.
  The field doc in `passes.go` says so.
  The unverified test seam: `judgeRun` takes the concrete `*pairteardown.RunListing`, so no test reaches a write between the two stats, and none was added.
- F2 (fixed differently): `readWatchedRun` returns `ok` false for any child written after the listing and reports `childCurrent`;
  `watchStop` drops a derived halted only over a current, read child.
  `childCurrent` also needs a listed child status when nothing was read this tick.
- F3 (fixed differently): the `watchStop` doc, the package doc bullet and the `ChildStatusModified` doc no longer claim "never older".
- F4 (fixed differently): a run whose pair lookup or child stat fails is left out with one Warn; an invalid anchor marker still fails the call.
- The change description in `_lym/landing/summary.md` is rewritten to match, and `lym loom validate-description` passes.

Tests added to `TestRunWatch`, each red-checked:

- `AHaltedStateOverAChildKeptFromAGoneStatusIsAStop`: with `childCurrent = !written`, it failed with no line posted.
- `AHeldStopWhoseChildDoesNotReadIsNotTold`: with the halted term removed from `arbiterHoldsStop`,
  it failed with the `halted; ... child running` line posted.

Gate: `lym gate test --tier 0 --tier 1 ./internal/dobbyengine ./internal/battencli ./internal/beamcli` passed.

## Self-check

- fix-code-correctness, LOW, fixed: a failed child read on the tick a child blocked skipped the arbiter hold.
  `arbiterHoldsStop` now counts a derived halted as the child's halt.
- fix-code-consistency, MEDIUM, fixed: the package doc bullet omitted that the child status must be there.
- fix-code-consistency, LOW, fixed: stale comments on `unreadableRunRecords`, `dobbyRunViews` and the code-tip re-judge.
- fix-proposal, MEDIUM, fixed: F4 as proposed swallowed an invalid anchor marker.
  No test reaches that path with cached parents, and none was added.
- fix-proposal, LOW, fixed: same package doc bullet as the consistency MEDIUM.

## Disputed

## Deferred

## Rulings
