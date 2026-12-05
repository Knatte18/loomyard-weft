---
round: 1
ledger:
  - key: pytest-junit-farm-return
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: red-first-collection-error-exit-2
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: red-first-kept-source-module
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: red-first-py-only-checkout-false-red
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: red-first-shared-build-in-checkout
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: farm-lock-platform-packages
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-wheel-abi3-filter
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-listener-toolchain-resolution
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: scope-deleted-module-importers
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: uv-venv-facts-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: red-first-conftest-import-exit-4
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-python-programs-list
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: scope-inert-undefined
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-criterion-second-call-kept-build
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d9-criteria-in-this-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round: fifteen findings, none carried from an earlier ledger.
The five BLOCKING findings all sit in D4 (red-first) except the JUnit farm return in D3.
The MEDIUM findings cluster in D6 and D7 (farm toolchain and lock filtering), D2 (deleted modules) and unpinned uv facts.
