---
round: 1
ledger:
  - key: node-dist-send-not-confirmed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: study-indexed-under-languages-not-gate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: septim-name-lowercase-in-prose
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 reviewed one docs commit and raised three findings, none gating.

- `node-dist-send-not-confirmed` (F1): the farm already held the Node version, so the send was never exercised.
  The report says so, and the review asks for no wording change unless `ly:orch` authorises a run that forces the send.
- `study-indexed-under-languages-not-gate` (F2): the index entry belongs with the other farm trials under the gate heading.
- `septim-name-lowercase-in-prose` (F3): capitalise the machine name in the report's prose.
