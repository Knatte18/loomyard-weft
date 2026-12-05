---
round: 1
ledger:
  - key: turn-end-abort-guards-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: rest-after-abort-doc-overclaims
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings.
F1 (`turn-end-abort-guards-unpinned`) asks for table rows that pin the boundary-first order and the sending-second comparison in the compact tests.
F2 (`rest-after-abort-doc-overclaims`) asks for a reworded `RestAfterAbort` doc, package doc and `tickIdle` comment.
Both fixes are spelled out in the review's finding text.
