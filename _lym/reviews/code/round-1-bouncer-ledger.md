---
round: 1
ledger:
  - key: unstamped-listing-record-logs-nonsense-age
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-door-two-way-despite-record-format-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
The first: a saved listing record without a `written_at` stamp makes the `-vv` Debug line report a year-1 write time and a saturated age.
The second: the change description calls the door `two-way` while the diff adds `written_at` to the dobby listing record, which binaries of other versions read.
Both fixes are local corrections that the finding text settles.
