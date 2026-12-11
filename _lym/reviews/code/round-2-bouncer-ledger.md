---
round: 2
ledger:
  - key: runner-never-records-gate-verdict
    rounds: [1]
    status: resolved
  - key: ungated-start-relaunch-loom-recipe-check
    rounds: [1]
    status: resolved
  - key: guard-widenings-no-loosened-check-trailer
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unreadable-result-fails-every-verb
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: spawnrunner-run-root-after-start
    rounds: [1]
    status: resolved
  - key: one-broken-strand-fails-list
    rounds: [1]
    status: resolved
  - key: displayanchor-not-checked
    rounds: [1]
    status: resolved
  - key: pattern-departure-trailers-unneeded
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: strandbroker-doc-overclaims-purity
    rounds: [1]
    status: resolved
  - key: runandsync-duplicates-run-verb
    rounds: [1]
    status: resolved
---

Round 1 raised ten findings. Round 2 resolved seven: the gate verdict is now recorded, the recipe check no longer gates start and relaunch, the run root is read before start, a broken strand no longer fails list, DisplayAnchor is checked, the doc claim is scoped, and the run verb shares `runAndSync`.

Three remain open:
- N1 (MEDIUM, design) is the missing Loosened-Check trailers for the two guard exemptions. It needs a new commit.
- N2 (LOW, design) is that `runnerLive` still fails the whole verb on an unlistable owner.
- N3 (LOW, decision) is the Pattern-Departure trailers, held for the parent to record as an added entry.
