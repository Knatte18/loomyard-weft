---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed sentence \"bounds each lym verb a smoke test runs as a subprocess\" is false: other smoke tests in internal/loomcli run lym verbs under other limits (smoke_driverstrand_test.go:206, smoke_resumearming_test.go:37, smoke_drivingsurface_test.go:41). The comment now reads \"lymVerbTimeout is a time limit for one lym verb run as a subprocess.\", which names no consumer and claims no scope."
---

## Changes

- F1, fixed differently: the comment above `lymVerbTimeout` in `internal/loomcli/smoke_helpers_test.go` now reads
  "lymVerbTimeout is a time limit for one lym verb run as a subprocess."
  The proposed wording was not kept, because it claims a bound over every smoke-test verb that the code does not hold.
- Commits: 0f4dd48e9 applies the proposed wording; 343a7f696 replaces it after the self-check.
- No test was added or had an assertion changed, so there was nothing to red-check.
- `lym gate test --tier 2 ./internal/loomcli -- -run TestRecordSeedStuck_ResumeRunsDiscussion` passed both subtests after the final edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, the new comment claims a scope over every smoke-test verb: fixed with an own wording, not the lens's example, which keeps "a smoke test runs".
- fix-proposal, MEDIUM, the same overclaim: merged with the fix-consistency finding and fixed as proposed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
