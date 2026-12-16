---
round: 1
ledger:
  - key: step6-green-on-relayed-exchange
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: precondition-tented-local-tier-unrecorded
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: landing-summary-overstates-step6
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three consistency findings: step 6 is called green on a relayed exchange, the report never states whether the tented local gate tier precondition held, and the landing summary overstates step 6. All three are wording fixes whose text the review already fixes.
