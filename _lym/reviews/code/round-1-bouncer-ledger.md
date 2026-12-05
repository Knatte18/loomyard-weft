---
round: 1
ledger:
  - key: core-glossary-test-asserts-static-prose
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: core-not-kept-in-step-with-full-glossary
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: glossary-exception-keyed-on-leaf-name
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: core-autonomy-line-banned-words
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four findings, all LOW or NIT, none gating at MEDIUM or worse.
F1 maps to `core-glossary-test-asserts-static-prose`, F2 to `core-not-kept-in-step-with-full-glossary`, F3 to `glossary-exception-keyed-on-leaf-name`, F4 to `core-autonomy-line-banned-words`.
