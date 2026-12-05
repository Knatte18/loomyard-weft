---
round: 1
ledger:
  - key: narrowing-source-undefined
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: build-config-union-two-sites
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: mergerecord-overlap-no-reading
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-exempt-set-misses-kind-packages
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: test-patterns-read-by-landing-fixer-cap
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: citation-check-has-no-plan-row
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: formatter-reading-contradicts-d3
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-cache-dirs-vs-langtable-imports
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d1-bound-unstated-against-fed-guards
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pytest-counter-running-peer-conflict
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: plan-no-change-claim-misses-new-languages
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d3-value-handoff-misfits-farm-and-guard
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d6-scan-bound-understated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: open-risk-1-is-writer-choice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

First round; no earlier ledger.
Two BLOCKING design gaps: the narrowing-trust source is undefined (F1), and one build-config union cannot reproduce both the shell guard and the fixer cap (F2).
Six MEDIUM design findings concern readers the record misses or misdescribes: mergerecord, kind-implementation packages in D6, the fixer cap's test-file union, the citation check, farm cache directories, and D1's unstated bound.
F10 is a `decision` for the parent: the order against the running `pytest-counter` run.
The remaining consistency findings are local corrections.
