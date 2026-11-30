## Goal

```markdown
## Seen

During the `weaver-tuning-bench` run, the plan-level verify failed once on an `internal/githubclient` test that passed on the rerun
(`docs/research/weaver-tuning-bench.md`, `83db39c3c`).

## Idea

Find the test and the cause of its flake, such as timing, a shared port or global state, and fix it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): No test seam: the flake was a load race inside the test itself

Decision: The red-first gate takes no failing test on the merge base: the defect was in TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease, whose held subtests left a request only a 50 ms window after the release to reach a loopback server. The fix rewrites the test to use the gate's Now clock seam, a one-hour client timeout and a recording inner transport that checks each request's exact deadline; production code is unchanged.

Rationale: The fault was load-dependent timing in the old test, so no test fails deterministically on the merge base; the transport behaves as documented.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - held-deadline-passed-rule-pinned-only-by-race (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
