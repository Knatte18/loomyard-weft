---
round: 1
ledger:
  - key: lock-only-ignored-directory-refuses-reset
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: nested-lock-base-name-match-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: lock-skip-applies-to-prime-code-store
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: ignored-directory-guard-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: doc-summary-sentence-omits-lock-exception
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key is new.
The open work centres on the skip of earlier layouts' lock files in `internal/fabricengine/clone.go`:
a shape it misses (a directory holding only such files), a reach the answer key may not license (the prime code store),
two behaviours no test pins (the match below a store's root, and the directory guard),
and a package doc sentence whose exception list is out of date.
