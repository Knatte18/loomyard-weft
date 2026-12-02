---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer-report

## Changes

F1 and F2 share `internal/kwinplace/flow.go`, so they form one group.
Commits: `6a900a05c` (F1, F2) and `772348556` (F1 follow-up from the self-check).

- F1: `StandInAnchor` takes a `countsHome func(worktree string) bool`.
  `firstHubHome` counts an entry only when its window is open on its home desktop alone and `countsHome` names its worktree.
  `Request` gains `PrimeWorktree`, set in `placementRequest` from `primeName`.
  `Request.homeIsCounted` excludes the prime and any worktree whose `ModeOf` fails or is not `next`.
  The `StandInAnchor` doc comment and the `doc.go` stand-in text say which windows count.
- F1 tests: `TestStandInAnchor` has rows for a closed window, a window that left its home, the prime's entry and a same-mode entry.
  Existing rows gained the open windows they now need.
  `TestRecordings_PlaceFillsTheHubsFirstDesktopWithRoom` sets `ModeOf` to `next`, since it models next-placed windows.
  `TestPlacementRequest` asserts `PrimeWorktree`.
- F2: `placeLocked` logs no anchor and `anchor_from` "none, the window starts at its home" for a non-prime window that has a home.

Gate repair: the gate refused the round for comments wrapped mid-sentence in `doc.go` and `planner.go`.
I rewrote them one sentence per line, under 120 characters, in a third commit.
The wording keeps its meaning, and tier0 passes again.

Red-checks, both run through `lym gate test`:
- `TestStandInAnchor`: I removed the `countsHome` check and widened the open-window check.
  The same-mode, prime and left-home rows failed with `StandInAnchor() = "d2", counted true; want "d1", counted false`, and the closed-window row sits in the same table.
- `TestPlacementRequest` (tier 1): I removed `PrimeWorktree` from `placementRequest`, and all three subtests failed with `prime worktree = ""`.
  Each break was restored, and `git diff` was empty afterwards.

Gate: tier0 for `./internal/kwinplace` and `./internal/reedcli` passes; tier 1 `TestPlacementRequest` passes.

## Self-check

All four forks returned a report.

- fix-code-correctness: no findings.
- fix-consistency, LOW: `PrimeWorktree` is not asserted in `TestPlacementRequest`. Fixed, with the assertion added and red-checked.
- fix-consistency, LOW: no test asserts the F2 log fields. No change: the rubric excludes a missing test for log-only behaviour that guards no data.
- fix-affected-set: no findings.
- fix-proposal, LOW: `countsHome` could read config from disk once per desktop per entry under the placement lock. Fixed, with `countsHome` now asked last in `firstHubHome`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
