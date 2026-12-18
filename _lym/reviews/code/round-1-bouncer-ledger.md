---
round: 1
ledger:
  - key: summary-overstates-two-failed-reads-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one LOW consistency finding (F1). The change description claims the test checks that two failed reads in a row keep the child queued, but the test only catches a drop after one failed read. The fix is a one-sentence wording change in the summary. There was no earlier ledger.
