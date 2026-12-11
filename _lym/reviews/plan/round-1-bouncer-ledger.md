---
round: 1
ledger:
  - key: file-length-ratchet-no-budget
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: disallowed-override-check-never-refuses
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: cards-12-13-missing-after-edges
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: held-round-test-override-not-reaching-roundheld
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: package-docs-still-say-accept-held-at-full
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: overview-sentences-still-say-role-rules-name-levels
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: role-beams-cancel-step-no-row
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: set-autonomy-text-places-override-in-run-settings
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card8-records-row-duplicates-card10-tier1
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card8-tier0-estimate-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first review, so no earlier ledger exists. It raised ten findings (F1 to F10), each carried as an open key. F1 and F2 are BLOCKING design findings: the ratchet-listed files have no line budget, and the config check on a file already holding a disallowed override cannot refuse, because `newLoadFailure` passes when the error is the same before and after the write. F3 is a design MEDIUM about missing After edges on cards 12 and 13. F4 to F6 are consistency MEDIUMs, F7 and F8 are LOW, F9 is a LOW design finding, and F10 is a NIT.
