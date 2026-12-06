---
round: 2
ledger:
  - key: disagreeing-seed-refusal-dedicated-test
    rounds: [1]
    status: resolved
  - key: leave-out-batch-fact-reads-uncovered
    rounds: [1]
    status: resolved
  - key: fixer-change-leader-no-batch-uncovered
    rounds: [1]
    status: resolved
  - key: bisection-unjudged-gate-halt-unpinned
    rounds: [1]
    status: resolved
  - key: removed-landing-commit-push-uncovered
    rounds: [1]
    status: resolved
  - key: replaced-record-read-checks-every-commit
    rounds: [1]
    status: resolved
  - key: speed-targets-not-met
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: loosened-check-trailers-no-measured-cause
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: reseeded-arras-resume-left-tier2
    rounds: [1]
    status: resolved
  - key: llm-seeded-shed-step-check-dropped
    rounds: [1]
    status: resolved
  - key: loomcore-leaf-rule-only-in-doc-go
    rounds: [1]
    status: resolved
  - key: comments-name-renamed-tests
    rounds: [1]
    status: resolved
  - key: runshub-helper-describes-deleted-tests
    rounds: [1]
    status: resolved
  - key: beammembers-tests-repeat-tier1-beam-test
    rounds: [1]
    status: resolved
  - key: runpusher-per-refusal-and-helper-tests
    rounds: [1]
    status: resolved
  - key: producerrow-repeats-peersverb
    rounds: [1]
    status: resolved
  - key: live-refusal-row-repeats-tier0-grouping
    rounds: [1]
    status: resolved
  - key: expected-values-built-by-helper-under-test
    rounds: [1]
    status: resolved
  - key: blast-radius-narrower-than-diff
    rounds: [1]
    status: resolved
---

Round 1 raised nineteen findings; round 2's review resolves seventeen of them.
Two stay open, both MEDIUM and non-gating.
`speed-targets-not-met` (round 2's F1) waits on the run's parent to accept the measured figures or file the remaining speed work.
`loosened-check-trailers-no-measured-cause` (round 2's F2) covers four trailers without a measured cause and two pinning claims the tests do not bear out.
