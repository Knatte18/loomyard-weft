## Goal

```markdown
## Seen (2026-12-03, landing queue on main)

Eleven runs stood at Finalize at once, and each waited on the parent lock for up to 30 minutes.
`farm-dotnet-exec-denied` held the lock from 19:51 to 20:12 UTC+1 on one failure, from its trace:

- Its batch gate failed at 20:01 on `cmd/lym` `TestTierTags_OneTierPerTestFile`:
  `internal/gatecli/farmdotnet_integration_linux_test.go` named tier1 and tier2 after the merge with main.
- landingshed logged "the verify failed in its test runs; it runs once more on the same head before any fixer"
  and ran the whole finalize verify again, ten more minutes under the lock, to the same deterministic failure.
- Only then did it free the lock for the fixer.

`TestTierTags_OneTierPerTestFile` checks every test file of the repository, but it lives in `cmd/lym`,
so a run's own diff-scoped gates before Finalize never run it unless the diff reaches `cmd/lym`;
the run met it first at landing, under the lock.

## Idea

- Before the same-head rerun, rerun only the failed tests, not the whole verify;
  free the lock for the fixer at once when they fail again.
- Run the repository-wide pattern tests, such as `TestTierTags_OneTierPerTestFile`,
  in a run's own gate whatever packages its diff reaches, so they fail before Finalize takes the lock.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Bisection probes each prefix with the chain's failed tests first

Decision: The batch bisection probes each prefix with the chain's failed tests first: a repeat failure marks the prefix failing at once, and only a passing probe runs the whole gate. The same-head rerun drops its whole-verify fallback when the failed tests cannot be named.

Rationale: The trace shows the same-head rerun already ran only the failed tests; the ten minutes under the lock were the bisection's whole gate of the leader's prefix.

### Added after Discussion (parent, 2026-12-03): The tiers lint runs in darn task gates

Decision: Option A: gates.darn-write and gates.code-burler-fix carry lints: [tiers], set on the hub by the orch and as the default in internal/gateslot/template.yaml. The //lym:only markers of cmd/lym's whole-repo guards stay as PATTERN-test-speed sets them.

Rationale: The tiers lint catches a test file naming two tiers at no build cost; widening the guards would add a cmd/lym test-binary build and the slow guards to every task gate call.

### Added after Discussion (parent, 2026-12-03): No tiers-lint default in the template

Decision: internal/gateslot/template.yaml stays unchanged; the tiers lint on gates.darn-write and gates.code-burler-fix is this hub's own setting, written by the orch. This narrows the entry 'The tiers lint runs in darn task gates'.

Rationale: The template ships to every hub, and tierlint fails any changed Go test function that does not open with tiergate.Require, so the default would fail every darn gate on a hub that does not use tiergate.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - bisection-probe-no-flow-test (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
