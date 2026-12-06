---
round: 1
ledger:
  - key: disagreeing-seed-refusal-dedicated-test
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: leave-out-batch-fact-reads-uncovered
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: fixer-change-leader-no-batch-uncovered
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: bisection-unjudged-gate-halt-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: removed-landing-commit-push-uncovered
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: replaced-record-read-checks-every-commit
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: speed-targets-not-met
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: loosened-check-trailers-no-measured-cause
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: reseeded-arras-resume-left-tier2
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: llm-seeded-shed-step-check-dropped
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: loomcore-leaf-rule-only-in-doc-go
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: comments-name-renamed-tests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runshub-helper-describes-deleted-tests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beammembers-tests-repeat-tier1-beam-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: runpusher-per-refusal-and-helper-tests
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: producerrow-repeats-peersverb
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: live-refusal-row-repeats-tier0-grouping
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: expected-values-built-by-helper-under-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-narrower-than-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised nineteen findings, one BLOCKING and seven MEDIUM.
Each finding is a ledger key, in the review's order: F1 through F19.
The gating ones are the BLOCKING refusal-test finding and the MEDIUM `design` findings on the bisection halt and the replaced-record read.
The rest are coverage losses from deleted tests, loosened-check trailers without a measured cause, unmet speed targets awaiting a parent ruling, and LOW tidying.
