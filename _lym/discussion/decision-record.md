## Goal

```markdown
## Seen (board tidy 20261205T111428Z)

`farm-shared-build-store` (`3bef79e21`) landed without the before and after farm timing its record's added entry asked for, and without a check that the cache trim leaves linked caches alone.

## Idea

Time one tier2 run of one package set on septim at the commit before `3bef79e21` and at `3bef79e21`, two repeats each, from `_bolt/.lym/gate/runs/*.json` (host, placement, wall_seconds), and check once that the trim leaves a linked cache in place.
Cap: one input, one farm host, two commits, two repeats each.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Four tier2 farm calls in two bench worktrees, and a tier0 test for the trim check

Decision: Allowed calls, one at a time in the foreground: 'lym gate test --tier tier2 --host farm ./internal/gatecli' twice in /home/knatte/Code/loomyard-LYMHUB/fbst-before and twice in /home/knatte/Code/loomyard-LYMHUB/fbst-after, read host, placement and wall_seconds from _bolt/.lym/gate/runs/*.json, and count only runs whose host is septim. The writer moves each bench worktree's own branch to its commit with git reset --hard (fbst-before to 85bfd4c7d, fbst-after to 3bef79e21), never touching the task worktree's HEAD. The trim check is settled by one tier0 test in internal/farmserve that links a cache dir, forces a trim and asserts the target files stay, run as one 'lym gate test --gate darn-write ./internal/farmserve -- -run <name>' call, with the code reading in the report. No other runs. Leave the bench worktrees in place until the run's Code-Review loop ends.

Rationale: Exact before and after commits keep later commits out of the timing; a test pins the trim claim beyond code reading.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - outlier-run-trim-hold-unstated (class design, severity MEDIUM, open in rounds 1)
  - per-test-claim-contradicted-by-two-rows (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
