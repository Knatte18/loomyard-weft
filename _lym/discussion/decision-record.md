## Goal

```markdown
## Seen

`docs/research/gate-cpu-study.md` (2026-11-30): `internal/loomcli` is tier2's wall, 81 s at the median from 11-26.
In six recent tier2 runs `TestSmokeStatusStrandAcrossDriverSeeds` took 35 s and `TestSmokeTeardown` 31 s on average.
The records hold no CPU time per test, so how much of that is waiting is not measured.

## Idea

Find the sleeps and polling waits in those two tests and replace them with waits on the event they stand for, or split them into parallel rows.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - forcekill-test-late-child-precheck-dropped (class design, severity MEDIUM, open in rounds 1)
  - forcekill-test-pid-set-from-code-under-test (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
