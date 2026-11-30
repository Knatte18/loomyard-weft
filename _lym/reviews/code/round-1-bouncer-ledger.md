---
round: 1
ledger:
  - key: no-recorded-snapshot-reproduction
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: loose-windows-outside-zones
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: root-cause-account-overclaims
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: desktop-capacity-count-unchecked
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: parent-title-assertion-loose
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-entry-anchor-one-desktop-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: fallback-field-doc-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (F1 to F7, in ledger order).
The diff changes the stand-in anchor used when the parent's place is unknown.
The review holds that this does not cover the board entry's asks:
no reproduction from a recorded KWin snapshot, no change that puts every lym window on a desktop in a zone,
and no change or check of how a desktop's windows are counted against its capacity.
The change description attributes more of the reported state to the fixed cause than the evidence shows.
The rest are two test gaps and one field doc.
Whether Konsole keeps a window caption fixed is unverified.
