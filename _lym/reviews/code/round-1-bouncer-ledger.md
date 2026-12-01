---
round: 1
ledger:
  - key: listing-record-not-tied-to-live-dobby
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: read-only-path-acts-on-no-run-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: codetip-verdict-judged-before-settle
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dobbyengine-doc-bullet-misplaced-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: driver-lock-reprobe-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: reader-fallbacks-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: recordlisting-skip-and-retry-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pattern-lym-files-omits-listing-cache
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger to carry forward.
It raised nine findings.
F1 (the listing record is not stamped with the live dobby) and F2 (the read-only path is unpinned) gate the loop.
F1 changes the record's contract and needs a fresh review of its fix.
The rest are local corrections: three test gaps, two untested reader paths, one verdict-ordering fix, one doc move, one commit trailer and one PATTERN background line.
