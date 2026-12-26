---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The added sentence bounds the release wait per farm-first run that may run on the sender's machine, and once per call for a finalize call. The proposed sentence was false for a kept-off row and for the per-run bound of a plain farm-first call."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: a new `case` in `runFarm` (`internal/gatecli/farmroute.go`) keeps the cause of a passing finalize rerun with skipped tests that cannot be selected, so the run is rerun on this machine. The doc comments of `runFarm` and `internal/gatecli/farmdoc.go` say so.
- F2: new row "a finalize run whose farm is lost during its run runs here" in `fallbackCases`, with the field `farmLost`.
  Red-checked: with `rerunOnPeer`'s `!e.noLocalCandidate()` branch disabled, the row ran at tier 1 and failed with a halted farm fault, 0 local attempts and one record where two were wanted.
  The branch is restored, and `git diff` was empty afterwards.
- F3: `runFarm` passes the first attempt's farm skips to the run here when they are the longer list. No test.
- F4: `moveLine` says the call prefers the farm.
- F5, F6, F7: `docs/gate-farm.md`.
- F8: comments in `farmchoice.go`, `farmroute.go`, `lymnet/farmcore/route.go` and `internal/gateslot/chooser.go`.

F1 has no test of its own: a break of it fails a run that could have passed, which the test-economy rule does not count as critical.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `farmdoc.go` left out the F1 behaviour: fixed.
- fix-code-consistency, LOW, the release-wait sentence was too broad for a kept-off row: fixed, merged with the two fix-proposal findings.
- fix-code-consistency, LOW, the `decideRoute`, `DecideRoute` and `markRerun` docs missed by F8: fixed.
- fix-proposal, MEDIUM, the F5 sentence was false for a kept-off row: fixed.
- fix-proposal, MEDIUM, the F5 sentence stated a per-call bound for a per-run one: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
