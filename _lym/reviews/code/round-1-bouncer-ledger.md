---
round: 1
ledger:
  - key: node-dist-resolved-npm-npx-cannot-load
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: node-dist-dependency-program-not-npm
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: importimpact-missing-from-literal-scan-exempt-set
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: debian-system-node-refused-as-shim
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: importimpact-tests-repeat-pythonimpact-coverage
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: node-stream-subtest-outside-broad-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shared-seed-fallback-uses-python-word
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised its findings on the node-dist toolchain (`internal/farmlisten/node.go`),
the shared import closure (`internal/importimpact`) and the literal scan's exempt set.
The npm/npx send and the exempt-set omission await the parent's choice.
