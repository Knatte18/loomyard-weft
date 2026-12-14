---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence says the deferral passes by itself, which holds only for the held write lock. The replay also defers on an uncommitted change on a replayed path (internal/fabricengine/pushclassified.go:1015), so the comment names both causes and claims self-clearing for the lock alone."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed bullet says Finalize's done mark is now re-stepped. Finalize writes that mark only under PushSkipped (internal/landingshed/finalize_handoff.go:21); otherwise the parent's pusher writes it (internal/runpusher/parentseams.go:133), outside any row. The bullet states that."
---

# Round 1 fixer-report

## What changed

- **F1** (`internal/loomcli/readsfamily_ahead_test.go`, e4599f17e): `readsAheadCheckStep` now leaves the board one commit ahead of origin before setting an unchanged mark, and asserts nothing is left unpushed.
  This is the fallback the `fix` key allows: that no-change write pushes a standing commit.
  The routing of `aheadOfSetter` through `writeThroughDeferredPush` stays unpinned.
  Red-checked at tier1: with the `pushOwnerCommit` call in `writePushed` skipped, `TheMarkLandsOnTheRunsOwnEntry` ran and failed with `HasUnpushed() = true`.
  The break was restored before the commit.
- **F2** (`internal/shedengine/transient.go`, bc8b3355d): the `TransientBoardPush` comment says a re-step's next board write pushes the standing commit.
- **F3** (`internal/loomcli/aheadwiring.go`, 166d25200 and 20e9e4a42): the retry comment names the board write lock and the uncommitted change as causes of a deferral.
- **F4** (`internal/loomcli/aheadwiring.go`, 166d25200): no context or done channel reaches `aheadOfSetter`, since the deps are built from a location and a run id alone.
  `time.Sleep` stays, and the comment states that no cancel ends the waits.
- **F5** (`_lym/landing/summary.md`): a bullet under `## What changes` says the class follows the error.
  After the self-check the opening sentence no longer names another push as the lock's holder, and `## Tests` lists the new check and the unpinned routing.
  `lym loom validate-description` passes.

## Self-check

- fix-code-correctness, LOW, the retry wiring is still unpinned: disputed (`every fix worse`).
  A deferral arises only after a rejected push (`internal/fabricengine/pushclassified.go:1037`), and `aheadOfSetter` offers no hook before the push and passes `time.Sleep`.
  Pinning it needs a production seam that only the test uses, or a test that waits out the real retry wait.
- fix-code-consistency, LOW, the summary's opening sentence still named another board push: fixed as proposed.
- fix-code-consistency, LOW, `## Tests` omitted the new check: fixed as proposed.
- fix-proposal, MEDIUM, the F5 bullet overstated Finalize's reach: fixed.
- fix-proposal, LOW, the F3 comment dropped the uncommitted-change deferral: fixed (20e9e4a42).

## Disputed

None of the review's findings.

## Deferred

Nothing.

## Rulings

None.
