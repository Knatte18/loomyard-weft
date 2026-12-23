---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal keeps the branch when the read of the beam's record fails. An absent record reads as not found with no error, so a merge task whose beam's pair is gone kept the tree comparison. `mayBeBeamMergeTask` in internal/fabricengine/remove.go keeps the branch for a missing record too."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1 (`3561eb517`, `4464ce747`): `RemoveFacts` and `TeardownJob` carry `LandsByAncestry`.
  The local delete, the own-branch delete and the delete on origin then leave `Action.LandedOn` empty.
  The docstrings of `Action.LandedOn`, `DirtyUnlandedWork`, `DirtyUnlandedRemoteTip` and the gate's probes in `destroy.go` say so.
  Differs from the proposal as the frontmatter states.
- F2 (`59b115562`): `ownLandingCommit` tests the found commit against the landing record's kept tip.
- F3 (`59b115562`): `ChainLink` and `landingqueue.Entry` carry `MergeTask`, and `BuildLandingChain` uses ancestry for those links alone.
- F4: rewrote the change description's bullets and `## Tests`; `lym loom validate-description` passes.
  It is under `_lym`, so no commit holds it.
- F5 (`16c9d36d0`, `4464ce747`): reworded the `EmptyDiff` comment, and its twin on `RecordLanding` in `landingshed/deps.go`.

The F2, F3 and F4 commit is one because F2 and F3 share `finalize_queue.go`.

Red checks, each with the code broken and then restored:

- `TestRemoval`, both `LandsByAncestry` rows, and the new `TestTeardownChild` row failed with `LandedOn` set to the parent.
- `TestFinalize_LandingRecordAndIndexRow`, the held-landing case, failed on both of its outcomes with the current branch tip restored.
- `TestJoinQueue_WritesTheEntryALandingTakes` failed with `MergeTask` not written.
- `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` failed on both merge-task cases with `LandsByAncestry` not set,
  and on the gone-beam case alone with the not-found condition removed.
  These runs had the cases as subtests;
  they are now one loop with the same assertions, since the subtest call pushed the package past its test count.
- Not covered by a test: the `MergeTask` branch in `BuildLandingChain`, as the review's `## Rejected` section accepts.

The last gates: `lym gate test --guards` over the changed packages passed,
and `lym gate test --tier tier1` over `fabricengine`, `landingshed` and `loomcli` passed.

## Self-check

- fix-code-correctness, LOW, no test covers the `LandsByAncestry` wiring in `readUnderLock`: fixed.
- fix-code-consistency, MEDIUM, the change description overstates what keeps the local branch: fixed.
- fix-code-consistency, LOW, `RecordLanding`'s comment was left as F5's twin: fixed.
- fix-code-consistency, LOW, `destroy.go` comments on an empty `parentBranch`: fixed.
- fix-code-consistency, LOW, the `ownLandingCommit` docstring's sentence on a moved kept tip: fixed.
- fix-proposal, LOW, a merge task loses the protection once its beam's pair is gone: fixed differently from F1's proposal, as above.
- fix-proposal, LOW, the change description and the local branch: fixed, the same as the consistency finding.

Two forks also noted something outside the fix, unverified and not changed here:
the remote-only branch sweep (`internal/fabriccore/remotewarp.go`) compares a merge task's orphaned branch by tree with the default branch, not the beam.
Now that teardown keeps that branch on origin, the sweep may delete it when the default branch already holds the beam's content.
It is worth a follow-up note on the board.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
