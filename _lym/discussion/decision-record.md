## Goal

```markdown
## Seen

`docs/research/gate-cpu-study.md` (2026-11-30) ran one tier1 package set (`fabricengine`, `loomcli`, `reedcli`, `webstercli`, `pairteardown`) six times.
With `-parallel=12` both runs (74 and 98 s) beat both runs without it (121 and 112 s), about a 26 % cut; the spread within each pair is large.
`GOMAXPROCS=4` since 11-29 also caps how many tests of a package run at once, since `-parallel` defaults to it.
Applied to the 54 slot-hours of tier1 runs holding `fabricengine` over 11-26 to 11-30, that is up to about 14 slot-hours.

## Idea

Add `-parallel=12` to the tier1 and tier2 commands in the hub's gate config.
Check first: flaky tests under more parallelism, tier2 on its own, and the effect on gate runs beside it, since total CPU per run was not measured.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): Measurement calls and who applies the config

Decision: The run may make the 7 measurement calls it proposed, one at a time in the foreground, and no more: tier1 over internal/fabricengine, internal/loomcli, internal/reedcli, internal/webstercli and internal/pairteardown with -- -parallel=12, three times; tier2 over every package with tier2 tests, twice with -- -parallel=12 and twice without. It records slot wait, wall, per-package time and any failure of each call. If no call shows a failure that the flag causes, the run applies -parallel=12 to tiers.tier1.env.GOFLAGS and tiers.tier2.env.GOFLAGS itself with lym config gate --set, keeping the existing flags, and names the change in its change description. If a call shows such a failure, it applies nothing to that tier and names the failing tests. The branch lands the measurements as a report under docs/research/speed/. Total CPU per run is left out and stated as an open risk.

Rationale: Parent decision, 2026-11-30: the operator set cutting gate cost as the goal and released this task; the config verb is the only route to the tier flags, and applying it only after clean runs keeps a flaky flag off every other run.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - tier2-flag-withheld-against-decision (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
