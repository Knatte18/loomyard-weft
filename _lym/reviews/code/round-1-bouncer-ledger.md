---
round: 1
ledger:
    - key: vitest-junit-contract-test-missing
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: narrowed-share-marking-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: loadconfig-decode-rows-removed
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: farmdoc-omits-vitest
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: languages-kinds-table-lacks-counter
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-blast-radius-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: vstest-junit-refusal-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pattern-index-language-table-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-partial-counter-list
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: results-words-test-redundant-rows
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first round.
The gating findings are the missing vitest JUnit contract test and the unpinned share marking of narrowed invocations.
The rest are a removed set of config decode assertions, stale or incomplete docs and change description,
one refusal's way forward, and redundant test rows.
