---
round: 1
ledger:
    - key: duplicate-lym-prefix-constant
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: narrowed-read-drops-named-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: full-read-conditions-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: repo-handle-reuse-deferred
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: cost-not-profiled
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: board-entries-read-twice
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: watch-take-forgets-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: loop-changed-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: listing-equality-tautological
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: merge-listing-append-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: all-doc-omits-hibernate
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised eleven findings, none carried from an earlier round.
F1 (`duplicate-lym-prefix-constant`) blocks; F2 and F3 are gating design MEDIUMs.
F4 and F5 wait on a parent ruling.
The rest are local test and doc corrections.
