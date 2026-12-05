---
round: 1
ledger:
  - key: lint-reads-raw-blob-filtered-notebook
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: nbformat3-passes-lint
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: strip-verb-drops-partial-list
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: not-json-way-forward-points-at-strip
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-merge-base-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-slot-bullet-contradicts-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: heddle-test-pins-prose
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: refused-strip-subtest-order
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised nine findings, each open.
The one gating finding is the raw-blob read in the lint (F1, MEDIUM design).
The rest are LOW and local: nbformat 3 handling, the partial list on a write failure, the way forward for a not-JSON finding,
stale merge-base wording, the PATTERN bullet's pairing claim, a prose-pinning test row, a test file-order weakness, and the blast radius word.
