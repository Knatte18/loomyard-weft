---
round: 1
ledger:
  - key: claude-config-dirs-not-granted
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: account-reservation-test-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: lym-s-over-area-hub-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: restriction-to-measure-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: areacli-doc-omits-shortcut-exemption
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: narrow-env-subtest
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, F1 to F6, in the order of the ledger.
Only `lym-s-over-area-hub-untested` (F3) is gating.
`claude-config-dirs-not-granted` (F1) is a decision for the run's parent, not a code fix.
