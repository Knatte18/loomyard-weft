---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `d69e9b2b6`, `boardengine: fix F1 — say that a cross-machine replay releases no part whose park it lifts`):
  in the Park section of `internal/boardengine/doc.go`, the line about the replay merging a park as a field now says the replay releases nothing,
  and a new line says a part whose filing and park lift meet only in a cross-machine replay stays draft until a hand release.
  Fixed as proposed; doc only, so no test was added and no red-check applies.
  The premise holds: the replay save at `internal/boardengine/replay.go:615` calls `store.Save` and never reaches `releaseUnparkedRaddleParts`, whose only caller is `internal/boardengine/board.go:208`.
  `lym loom lint-comments --base 817786c1e` passed, and `lym gate test ./internal/boardengine` passed (1179 passed, 0 failed).

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
The fix carries out the earlier ruling arbiter-r1-51b9b4 that the review's F1 cites.
