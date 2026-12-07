---
round: 1
ledger:
  - key: unobserved-npm-vitest-facts
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: no-local-node-modules-install
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: npm-dependency-digest-on-wire
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: vitest-load-failure-reads-unjudged
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: red-first-shared-build-changes-python
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: counter-farm-placement-facts-hard-coded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: parse-minted-csharp-id-callers
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: ts-test-helper-dirs-false-red
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: vitest-root-mismatch-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: nested-tsconfig-alias-underselects
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: narrowed-vitest-no-test-files-fails
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: nested-workspace-lock-entries-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unpinned-resolution-layout-cache-facts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: node-layout-check-not-self-contained
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: per-run-npm-cache-link-seam
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: kept-tree-stores-node-modules
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: old-wheel-dirs-orphaned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: usage-marker-not-trim-guard
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: authenticated-registry-no-local-cause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: quarry-claim-covers-other-commit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d3-farm-test-needs-later-parts
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The open findings cluster in the vitest red-first and selection rules, the npm-lock farm design, and the refactor of language branches into declared kinds.
One BLOCKING question, whether to get Node onto the machine or accept the facts as unpinned, belongs to the run's parent.
