---
round: 1
ledger:
  - key: product-fix-outside-named-packages
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: daemon-started-without-wanted-relay
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: other-relay-starts-skip-daemon
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: reach-claims-answer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-subtest-count
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unquoted-gate-script-path
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: slackcli-doc-verb-set
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: credential-helper-whitespace
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings, F1 to F9, in the order above.
None is gating: the design-class ones are LOW and NIT.
F1 and F4 are decisions for the parent or the author.
