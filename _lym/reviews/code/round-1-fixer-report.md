---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, commit `09d27fb29`: `settleExisting` in `internal/shedarbiter/call.go` passes `markerFound && marker.Attempt == attempt.Number` to `extendDeadline` as `writeMarker`, so an extension rewrites a strandless marker of the same attempt with the attempt's strand and the new deadline. `markerOwned` still drives the strand choice and the switch.
- F1 test: a `TestCall_Rerun` row writes a strandless marker over an attempt record with a strand, a 5m usage-limit wait and a deadline 1m past, and expects the marker to carry the extended deadline at the attach.
  Red-checked: with the call's argument changed to `markerOfAttempt && markerOwned`, the row failed at `call_test.go:936` (`marker at the attach = {Attempt:1 StrandGUID: Deadline:...11:59:00}; want ...12:04:00`), and the other `TestCall_Rerun` rows still passed.
  The break was restored by editing; `git diff` showed only the intended change and the package gate then passed.
- F3, commit `538f6debe`: `internal/shedarbiter/doc.go` now says the marker stands until the call settles the stop, that a failed start or a failed record of a stopped strand removes it, and that a call that cannot stop its arbiter leaves it until its deadline.

F2 is a `decision`-class finding held by the parent and is not in this report.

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
