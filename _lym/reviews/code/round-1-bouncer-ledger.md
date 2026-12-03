---
round: 1
ledger:
  - key: call-doc-respawn-never-stacks-driver
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: driver-starting-kind-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: spawn-field-doc-idempotent-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: driver-starting-kind-doc-claims-resume
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: driver-starting-undocumented-in-package-doc-and-overview
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: late-driver-test-narrow-redundant
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: late-driver-yield-skips-cancel-check
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised seven findings, all open.
F2 (`driver-starting-kind-untested`) is the only gating one: a MEDIUM design finding about a missing test that would catch the fixed bug returning.
F1 to F5 are stale or missing text about the new late-driver path.
F6 asks for the late-driver test to merge into the spawn-confirmation table, and F7 asks for a cancel check on the new yield branch.
