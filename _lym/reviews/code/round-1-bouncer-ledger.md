---
round: 1
ledger:
  - key: held-wait-keep-across-failed-write-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: stop-reload-drops-held-wait-from-handle-copy
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: field-doc-overstates-which-writes-empty-held-list
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-whole-state-save-claim-false-after-stop
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, none seen before.
F1 (MEDIUM design) asks for a failing write while the held list is non-empty in the ended-wait test.
F2 (LOW design) covers a stop's reload dropping the held wait from the handle's copy.
F3 (LOW consistency) corrects the field doc to name the relaunch-record write.
F4 (LOW consistency) rewords the change description's whole-state-save claim.
