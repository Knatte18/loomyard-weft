## Goal

```markdown
## Seen (operator, 2026-12-06)

The gate is still far too slow: a landing gate of two minutes or more is common.
`internal/fabricengine` went from about two minutes to 9 s by replacing its narrow tests with a few broad flow tests
and cutting its fixture builder calls (`docs/research/speed/fabric-engine-redesign-2026-12.md`):
466 top-level tests became 24, and 2,001 fixture builder calls became 64.
The operator wants the same done to every slow package, and first a fresh measure of where test time goes.
The last measure, `docs/research/speed/test-time-measure-2026-11-27/`, is out of date and left tier2 out.

## Decision (operator, 2026-12-06)

Measure test time again, by the method of `test-time-measure-2026-11-27`, with tier2 added, and commit a report under `docs/research/speed/`.

- One call per package and tier, tier0, tier1 and tier2, for every package under `internal/`, `cmd/` and `tools/` that holds tests of that tier:
  `lym gate test --wait --no-carry --tier <n> ./<pkg> -- -count=1 -v`.
- The ten packages with the largest summed wall time run a second time, all three tiers.
  No other repeat.
- Per package and tier: test time, wall time, slot wait, build share and the three slowest top-level tests, as the earlier report gives them.
- Per package also: its top-level test count and its fixture builder calls, counted as the fabric report counted them,
  so each package can be set against `internal/fabricengine`'s figures.
- The gate's own fixed cost of a call, the part no cut inside a package removes (build, vet, the `lym` binary, the link), measured on its own,
  with where that time goes.
- The 1-minute load average at the start of each call, since other runs share the machine.
- `fae477c70` folded `internal/gatecli`'s and `internal/loomcli`'s slow tests into fewer broad ones, and the operator saw no gain.
  The report explains why, from figures: for those two packages, the time each test spends building its rig
  (a wired hub, a tmux server, a farm) against the time of its checks,
  and each package's time run alone against its time beside other gate runs.
  It states which of the two, rigs built per test or load from other runs, costs more.
- The report ends with a ranked list of the packages worth a fabricengine-style rewrite, each with its time now and a target,
  and a separate list of what in the gate's fixed cost could be cut.
- No code changes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - loomcli-quickest-tier1-run-misstated (class consistency, severity MEDIUM, open in rounds 1)
  - report-not-ending-with-rewrite-and-cut-lists (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
