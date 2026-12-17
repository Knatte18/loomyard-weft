---
round: 1
ledger:
  - key: refusal-recorded-when-run-finishes-between-liveness-reads
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: live-run-landing-seam-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1 opened two keys.

- `refusal-recorded-when-run-finishes-between-liveness-reads` (F1): `unrecordedBlockers` in `internal/runpusher/parent.go` reads `RunPastFinalize` and `RunLanding` at separate moments, so a run that finishes in between still gets a refusal recorded.
  The review's fix is a second `RunPastFinalize` read after `RunLanding` answers false, with a test row.
- `live-run-landing-seam-untested` (F2): the real `RunLanding` seam in `internal/runpusher/parentseams.go` is run by no test.
  The review's fix is one table test over status state, held and free locks, and an absent scratch directory.
