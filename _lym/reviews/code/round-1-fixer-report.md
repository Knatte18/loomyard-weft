---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: The clean-worktree decision went into `gatecore.StillOnTree`, which takes a `dirty` fact and has a table test, instead of staying inline in `stillOnTree`.
  - id: F3
    disposition: fixed-differently
    reason: F1 makes the next call over a changed tree supersede an undelivered ended run, so the tree line's advice now holds. Dropping the line on a failed copy, as proposed, would hide that the partly printed result is for an earlier tree.
  - id: F4
    disposition: fixed-differently
    reason: Added `hasRecorded` as proposed, and `joinable` also refuses an ended run that has no recorded tree, since F1 would otherwise replay a result for an unknown tree.
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: The stencil sentence names only the stderr line, not `tree_changed` in the answer. `tree_changed` is set only on a `done` false answer, and the poll after such an answer can start a fresh run whose result is current.
---

## Changes

- F1: `joinable` joins an ended run only over the tree it recorded. The help of both verbs, the doc comments, the package doc and `docs/overview.md` say so.
  The `gate test` help is shortened and loses two examples to stay within its length cap, and `internal/gatecli/doc.go` stays within the file length cap.
- F2: a pass is recorded green only while the worktree is still clean on the start tree. The related doc comments and package doc text are updated.
  F2's unverified fact: the `internal/gatecli` tiers, including the runs that record passes, are green with the new `git status` read.
- F3: no change of its own; only the doc comments on undelivered runs now say "over the same tree".
- F4: `treeChanged` reports no change for a run with no recorded tree.
- F5: both verb forms in the package doc carry `--restart`.
- F6: the `--restart` flag texts name HEAD's tree and the dirty paths.
- F7: the four polling stencils say a result can be for the earlier tree.
- The change description under `_lym/landing/` is updated and passes its validator.

Red checks, each with the covered code broken:

- `TestJoinable`: `EndedRunUnderChangedDirtyPaths`, `EndedFixingRunUnderChangedDirtyPaths` and `EndedRunWithNoRecordedTree` failed with `joinable() = true`.
  `RunningRunWithNoRecordedTree` and `EndedRunWithNoRecordedTree` failed with `treeChanged() = true`.
- `TestStillOnTree/AnUncommittedChangeLeavesTheStartTree` failed with `true; want false`.
- `TestGreenRunRecordPass`, the uncommitted-edit row, failed with one entry in each record.

The last gate run over the whole diff, tier1 and the tier0 guards, passed.

## Self-check

- fix-code-correctness, MEDIUM, a run that dirties the tree itself is superseded once ended, and the rerun can pass: disputed, every fix worse.
  Replaying an ended run over a changed tree is the defect F1 names (`internal/gatecli/detachfront.go#joinable`).
  The recorded identity cannot tell the run's own writes from the caller's edit, and an identity taken at exit would include an edit made during the run.
  The behaviour is the same as before this branch. No test covers it.
- fix-consistency, MEDIUM, the `readStartTree` comment on `git status`: fixed.
- fix-consistency, LOW, the `gate test` help dropped two statements: fixed.
- fix-consistency, LOW, "once per call" in the package doc: fixed.
- fix-proposal, LOW, the stencil sentence names `tree_changed`: fixed.
- fix-proposal, LOW, "once per call" in the package doc: fixed, same as above.
- fix-proposal, LOW, the `gate test` help: fixed, same as above.
- fix-affected-set, LOW, the shell guard's gate rule lacks the earlier-tree clause: disputed, premise false.
  A session cannot take such a result as current unwarned, since every replay over a changed tree prints the line from `replayedTreeChangedLine` (`internal/gatecli/detachfront.go`), which names the way forward.
- fix-affected-set, LOW, the `gate test` help: fixed, same as above.
- fix-affected-set, LOW, "once per call" in the package doc: fixed, same as above.

## Disputed

None.

## Deferred

None.

## Rulings

None.
