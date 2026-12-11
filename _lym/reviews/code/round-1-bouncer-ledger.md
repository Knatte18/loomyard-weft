---
round: 1
ledger:
  - key: session-bus-open-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: journal-unreadable-path-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: bus-back-channel-unproven-live
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: timeout-hides-journal-cause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: bus-standin-reuses-journal-recording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unrelated-shedverbs-test-fix
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings: F1 to session-bus-open-unbounded, F2 to journal-unreadable-path-untested, F3 to bus-back-channel-unproven-live, F4 to timeout-hides-journal-cause, F5 to bus-standin-reuses-journal-recording and F6 to unrelated-shedverbs-test-fix. Only F1 gates. Its fix changes the openReports seam signature, so it is design-wrong. F3 is left to the operator's call on running tier 3.
