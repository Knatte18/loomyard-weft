---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F2, F4 (commit `fa3a72157`): `ListLanded`'s doc in `internal/reportengine/landed.go` now says no other tag's index row or kept records are read, and that a derived run's landing join also reads the seed and status of each tag from its floor on.
  `doc.go` and `_lym/landing/summary.md` carry the same qualification.
  `earliestLanding`'s doc states which landings its floor holds for and the two mis-joins of the unbounded join it does not reproduce.
- F3 (commit `65d61e596`): the docs of `Compute`, `readLandings` and `selectRuns` each name the `Options.joinOnly` exception.
- The `_lym/landing/summary.md` edit is not committed, as `_lym` is not mine to commit; `lym loom validate-description` returned ok.
- No test added or changed, so nothing to red-check.
  Verified with `go build` and `go vet` on `./internal/reportengine` and `lym loom lint-comments`.
  The test gate was not run, since only comments and docs changed.
- F1 is a `decision` finding held by the parent and is left out.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings; one below-LOW wording note ("its floor" has no antecedent), left as it reads.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
