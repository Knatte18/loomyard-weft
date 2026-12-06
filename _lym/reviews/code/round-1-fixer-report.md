---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "Kept the new cost_line sentences and restored the rule as its own sentence after the checks sentence, 'Tell the operator which edge you left out and why.', instead of the two proposed placements."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent and is left out.

## Changes

- F3, F6, F7 (commit `raddleparser: fix F3, F6, F7`, with two follow-ups):
  - `internal/loomcli/raddlecontext.go`: logs a run in flight's `Unreadable` list, fills `BoardEntry.DependsOn`, and the doc comment names the gap.
  - `internal/raddleparser/check.go`: `BoardEntry.DependsOn`; `reachable` follows a board entry's edges for a slug that names no part; `partSizes` skips `cost-line-sum` while filing; the `Filing` and `partSizes` docs say so.
  - `internal/loomshed/raddlefile.go`: `raddleBoardEntries` carries `DependsOn`, so the filing-time check sees the edges the approval saw (found by the self-check).
  - `contracts/specs/raddle-proposal-spec.md`: Raddle-File skips `cost-line-sum`; `depends-missing` counts a path through a board task's own edge.
  - Tests: new `TestCheck` row `EdgeThroughABoardTasksOwnEdgePasses`; `EdgeChecksSkippedWhileFiling` now also carries a wrong cost_line.
- F2: `contracts/stencils/raddle/raddle-template-agent.md` gains "Tell the operator which edge you left out and why."
- F4: row `SiblingRemovedInTheSameMergeHoldsNothing` in `TestMergeKeepsFiledDecisionIDs`.
- F5: `_lym/landing/summary.md` merge-rule bullet rewritten as proposed; bullets added for the filing skip, board edges and the logged gap. `lym loom validate-description` passes.

Red checks, each run through `lym gate test` with the code broken, then restored (`git diff` showed no break left):

- `TestCheck/EdgeChecksSkippedWhileFiling` failed with `c.board.Filing` removed from the `partSizes` case.
- `TestCheck/EdgeThroughABoardTasksOwnEdgePasses` failed with the board-entry branch of `reachable` disabled.
- `TestMergeKeepsFiledDecisionIDs/SiblingRemovedInTheSameMergeHoldsNothing` failed with the `holder != kept && slices.Contains(removeSlugs, holder)` branch disabled.

The gate for `raddleparser`, `loomshed` and `loomcli` passed after the last code change.

## Self-check

- fix-consistency, LOW: `Filing` doc stale — fixed.
- fix-consistency, LOW: spec `depends-missing` entry omits board edges — fixed.
- fix-consistency, LOW: summary skip bullet and missing F3/F7 bullets — fixed.
- fix-proposal, LOW: `Filing` doc stale — fixed (duplicate of the consistency finding).
- fix-proposal, LOW: spec `depends-missing` entry — fixed (duplicate).
- fix-affected-set, MEDIUM: `raddleBoardEntries` leaves `DependsOn` unset at filing — fixed; no new test, since the review asked for none and the filing context is built in the same path the existing filing tests drive.
- fix-code-correctness: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
