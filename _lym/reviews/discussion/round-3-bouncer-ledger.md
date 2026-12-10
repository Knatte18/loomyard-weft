---
round: 3
ledger:
    - key: d6-template-build-outside-bounds
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d6-fold-setenv-serial-steps
      rounds:
        - 1
        - 2
      status: resolved
    - key: d6-serial-bound-no-measurement
      rounds:
        - 1
      status: resolved
    - key: d4-queue-test-count-sixteen-vs-fourteen
      rounds:
        - 1
      status: resolved
    - key: d2-landing-behind-origin-no-kept-step
      rounds:
        - 1
      status: resolved
    - key: d11-tasks-1-2-no-call-for-6s-bound
      rounds:
        - 1
      status: resolved
    - key: d7-stencil-cache-scope-too-broad
      rounds:
        - 1
      status: resolved
    - key: d1-overlap-rule-source-and-other-hubs
      rounds:
        - 1
        - 2
      status: resolved
    - key: d6-fold-cuts-no-step-vs-loomcore-moves
      rounds:
        - 1
      status: resolved
    - key: d4-failed-entry-removal-lost
      rounds:
        - 1
      status: resolved
---
Round 1 opened nine keys, and round 2 resolved seven of them.
Round 3 resolves the last two.
`d6-fold-setenv-serial-steps` is closed: D6 bounds the summed serial tier1 `--- PASS` time at 6 s, and Constraints records each serial time with its load and commit.
`d1-overlap-rule-source-and-other-hubs` is closed: the overlap and load rules cover every timed call, and held slots make a live run visible.

Round 3 opens one new key, `d6-template-build-outside-bounds` (BLOCKING, design).
D6 says pre-Parallel setup and template builds fall outside the `--- PASS`-based bounds.
They do not: go counts the time before `t.Parallel` in a test's duration, and hubforge builds a template inside its first copier.
So each D4 flow carries its registration's build within D1's 6 s alone bound, and splitting a flow does not remove that cost.
