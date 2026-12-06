---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `e7d34b10d`): in `internal/heddleengine/overview.go`, `overviewPlace.object` now holds only when every target of the place is a JSON-object target, so a mixed text and JSON-object group renders as text.
  `placeReach` and `fileReach` take the place's object flag, and a JSON-object target's reach ends after "a key the file holds that heddle never set stays." unless the place is an object place.
- No test added or changed, as the review asked; no red-check applies.
- `lym gate test ./internal/heddleengine` passed at tier0 (142 passed, 0 failed, 4 skipped); `lym loom lint-comments` was clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
