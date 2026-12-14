---
dispositions:
  - id: F8
    disposition: fixed
---

## Changes

All in `internal/fabricengine/broadsync_test.go`; no production code changed.

- `endedLedger.Runs` reads an optional created stamp written as `slug@<RFC3339>`.
- New row `ReplayReadsNoLedgerHistoryBehindTheLocalBoardCommits` in `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`, as the finding proposed.
- Past the proposal, after the self-check: the same row also drives `Pull` on the pair and `Pull` and `Push` on the board, the other three sites that carry the floor.
  For the board steps, `endedLedger.CommitRuns` now reports the slugs whose line a commit adds or removes; its empty answer had left those steps with no run to judge.

The two facts the `fix` key left unverified: `syncPush` leaves the board's unpushed commit in place, and the row fails once the floor is dropped from `weftEndedCandidates`' return.

Red checks, tier 1, on `ReplayReadsNoLedgerHistoryBehindTheLocalBoardCommits`, each break restored afterwards:

| Break | Failure |
|---|---|
| `weftEndedCandidates` returns no floor (push of the pair) | a `set-aside/stale/*` tag stands and `_lym/shed/stale/notes.md` is gone |
| `readWeftEnded` drops `Floor` (`pull.go`, pull of the pair) | a tag stands after the pair's pull and `later.md` is gone |
| `readEndedCandidates` drops the floor (`bolt.go`, board pull) | a tag stands after the board's pull |
| `endedByOrigin` passes no floor (`bolt.go`, board push) | a tag stands after the board's push |

## Self-check

- fix-code-correctness, LOW, pull path's floor untested: fixed.
- fix-code-correctness, LOW, test header sentence inaccurate about where the ended line lies: fixed.
- fix-code-consistency, LOW, floor untested on the pair's pull and both board paths: fixed.
- fix-proposal, MEDIUM, floor on the pull path untested: fixed.

## Disputed

## Deferred

## Rulings
