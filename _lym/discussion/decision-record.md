## Goal

```markdown
## Seen (2026-12-04)

The prime's board tidy runs the upkeep gate (`lym gate test --gate upkeep`) on Neve after landings.
Its tier1 and tier2 runs load Neve while runs are working there.

## Operator decision (2026-12-04)

The upkeep checks stay in the board tidy, and they run on the farm, not on Neve.

## Idea

Make the upkeep gate's tiers go to the farm whenever a farm is up, whatever `beam.gate_host` and a tier's `farm: false` say, and on this machine only when no farm is reachable.
Upkeep tests that start a test farm of their own must still pass when the call itself runs on the farm; any that cannot gets a skip naming why.
Show it with an upkeep call whose placement names the farm.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): No live upkeep demonstration

Decision: Do not run a live upkeep gate call and do not build a lym of your own: the placement tests in the tree are the proof, and the change description describes the live upkeep call as a check after production carries the change. Keeping a farm pass whose tests skipped for 'dotnet is not on PATH' on an upkeep call is accepted while farm-dotnet-on-path is in flight.

Rationale: A whole upkeep run costs a long gate on the farm and a branch build of lym is outside a run's tools; the next board tidy after a production update shows the placement for free.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - F4 (class decision, severity LOW, open in rounds 1)
  - stale-host-override-statements (class consistency, severity MEDIUM, open in rounds 1)
  - upkeep-test-farm-tests-unaddressed (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
