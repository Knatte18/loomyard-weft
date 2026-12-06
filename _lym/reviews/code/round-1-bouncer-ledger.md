---
round: 1
ledger:
  - key: handwritten-junit-xml-stand-in
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: duplicated-venv-conftest-names
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: call-test-stands-in-fabric-export
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: green-without-every-changed-test-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: no-recording-for-class-parametrized-matching
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: verdict-test-duplicates-call-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-test-reason-drops-exit-code
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: class-decorator-not-in-test-definition
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised ten findings, none carried from an earlier round.
The blockers are the hand-written JUnit XML and the stood-in fabric base export in the red-first tests, plus the repeated `.venv` and `conftest.py` names.
A MEDIUM design finding says a green verdict never checks that each changed test ran.
