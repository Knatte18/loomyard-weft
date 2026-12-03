---
round: 1
ledger:
    - key: diff-only-key-leaf-name
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: narrowed-diff-only-loses-guard-step
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: github-stand-ins-called-recordings
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: narrowed-run-labelled-scope-all
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: diff-only-with-no-carry-narrows-nothing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: inert-only-branch-unreachable
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: running-tests-doc-names-four-tiers
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: guard-wrong-tier-refusal-names-tier2-tier3
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised eight findings: F1 to F8, in the order of the ledger keys above.
The BLOCKING finding is the leaf-name use of `diff_only` in new docs.
The gating `design` finding is the lost guard step when a plain `--gate` call narrows a `diff_only` tier.
The rest are local doc or message corrections, plus two small `design` fixes in `scope.go` and `tiers.go`.
