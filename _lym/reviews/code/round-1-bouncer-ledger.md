---
round: 1
ledger:
  - key: severe-memory-wiped-without-end-event
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: stall-line-to-orch-not-retried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: absent-orch-strand-blocks-chase-and-post
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: open-question-stall-not-built
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: orch-role-notices-omit-dobby-lines
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: severe-failing-seams-and-lifetime-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: driver-stall-matched-by-row-alone
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: reach-warning-latch-kept-when-autonomy-off
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: severe-prefix-declared-twice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beamcli-severe-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: relay-mention-branches-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: child-halt-assignment-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.

The main defect is the lifetime of the dobby's severe memory: paused listings, failed reads and covering pauses clear it,
so a halt or stall can be posted and chased again.
Beside it, the stall chase has two delivery gaps (an unretried orch line, an absent orch strand),
and the open-question stall the board entry names is not built.

The rest are test coverage gaps, the orch role's notice list, the change description's merge-danger lines
and smaller state-handling and duplication points.
