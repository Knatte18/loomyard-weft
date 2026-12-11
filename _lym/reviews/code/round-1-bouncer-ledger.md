---
round: 1
ledger:
    - key: wiring-go-past-file-length-ratchet
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: markers-narrow-clitree-and-overview-tests
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: pattern-test-speed-background-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: guard-fixer-note-skips-row-gate-call
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: pattern-gate-slot-misses-guard-pass-site
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: summary-claims-nothing-narrowed
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: guarded-loop-unbounded-over-interrupted-fixers
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: guards-key-refusal-blocks-darn-row-build
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: crosscompile-doc-comment-names-two-keys
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-less-than-diff
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so there is no earlier ledger. It raised ten findings: F1 to F10, in the order of the ledger keys above.

The gating ones are F1 (BLOCKING), F2 (BLOCKING), F3 (BLOCKING) and F4 (MEDIUM).

- F1 and F2 are local fixes the review spells out.
- F3 needs the `PATTERN-test-speed` background edited.
- F4 changes the guard fixer's note, so a fresh review should see it.
- F5 to F10 are consistency or LOW findings.
