---
round: 1
ledger:
    - key: landing-test-fakes-heddlecli-store
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: pattern-file-target-literal-repeated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: pattern-writes-take-over-foreign-slug-entry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: committed-only-landing-opens-store
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: import-pattern-loses-wrapped-entries-and-links
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: darn-parentless-local-change-reaches-no-writer
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: raddle-docs-name-pattern-md-alone
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: heddle-background-omits-new-render-paths
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: rendered-file-format-pinned-twice
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: change-description-says-tests-not-run
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overviewmarker-comment-names-pattern-md-alone
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: changestoreandrender-doc-leans-on-changestore
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 (first round, no prior ledger): twelve findings, all open. The gating ones are F1 (landing test fakes the heddlecli store, BLOCKING design), F2 (pattern-file literal repeated, BLOCKING consistency citing a PATTERN entry) and F3 (PATTERN writes take over a foreign slug entry, MEDIUM design). The rest are LOW or NIT: two LOW design (F4, F5) and seven consistency items that are local wording or constant fixes.
