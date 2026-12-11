---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: deferred
    reason: F3 applies only if the parent settles the decision-class F1 by choice (a), keeping the up-to-date --diff branch; under choice (b) its claims already hold. The parent's ruling on F1 closes it, and until then the reword would be wrong under (b).
---

# Round 1 fixer-report

## Changes

- F2 (commit 050323adb): declared `AdoptGateKey = "adopt"` in `internal/gateslot/tiers.go` after `FinalizeGateKey`, with the doc comment the review gave.
  `goReadGates` and `checkGateKey` in `internal/adoptcli/check.go` now use it.
  `go build` and `go vet` of both packages passed, and `lym loom lint-comments` reported ok.
  The change adds and moves no test, so no red-check applies.
- F1 is `decision`-class and went to the parent; it is neither fixed nor reported here.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

- F3: see the reason in the frontmatter.

## Rulings

None reached this round.
