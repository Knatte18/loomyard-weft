---
round: 1
ledger:
  - key: farm-language-map-keyed-by-language-literals
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: farm-language-assertions-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-names-less-than-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: languages-doc-describes-unread-fact-as-behaviour
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-keeps-old-red-first-wording
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: parse-ignores-later-yaml-documents
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: config-language-row-test-repeats-langtable-pins
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised seven findings.
F1 (BLOCKING, design) is the farm-language map keyed by language literals; its fix moves the fact onto the language row, which changes an interface, so a fresh review should see it.
F2 depends on F1's outcome for where the farm-language assertion lands.
F3 to F7 are local corrections whose text fixes the result.
