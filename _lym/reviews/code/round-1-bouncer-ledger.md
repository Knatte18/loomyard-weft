---
round: 1
ledger:
  - key: relay-delivered-to-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: older-relay-silent-drop-undescribed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-link-commit-unrecorded
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: no-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tests-section-overstates
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: parsebridgemessage-doc-ambiguous
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

First round. Six findings, none gating. The MEDIUM one (F1) asks for test extensions on the relay paths. The rest are description, commit-trailer and doc-comment corrections.
