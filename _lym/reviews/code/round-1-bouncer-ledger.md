---
round: 1
ledger:
  - key: tierrun-file-length-ratchet
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: wiring-file-length-ratchet
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: parts-spec-handle-malformed-row-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hub-language-to-parts-check-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: validate-parts-reloads-gate-config
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: testcheck-duplicate-go-row
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first review of the range.
Two ratcheted files grew (F1, F2), the parts spec row still describes the old language rule (F3),
no test pins the hub language reaching the parts check (F4),
validate-parts reloads gate.yaml (F5), and one `TestCheck` row duplicates an existing test (F6).
