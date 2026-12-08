## Goal

```markdown
## What was seen

Since 2026-12-06 the SDK's `dotnet` process has crashed with `Internal CLR error. (0x80131506)` (exit 134, `ExecutionEngineException`, in JIT frames while MSBuild evaluates a project)
in lym's own .NET fixture tests, about six times:
`TestGateRedFirst_Dotnet` locally on Neve with no farm (2026-12-07),
and `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` on the farm, among others.
The .NET runtime on Neve (10.0.15, `/usr/lib/dotnet`) has not changed since 2026-11-12,
so something else changed around 2026-12-06.
Crash output and `createdump` reports sit in the hub's gate logs, under `.lym/gate/detach/*/*/stdout` and `stderr` (grep `0x80131506`),
and the crash reports were written to the test's `ram` temp folders, which may be gone.
`farm-dotnet-fixture-clr-crash` (00c04d2fe) made the farm tests tolerate the crash; it did not find the cause.

## Task

A study, no fix: find what makes `dotnet` crash, and commit a report.

- Gather every occurrence from the hub's gate logs and the run logs: time, test, host, the crashed command, its stack, memory limits and load.
- Compare with what landed in lym around 2026-12-06 that changes the environment a gate test hands `dotnet`:
  memory caps and cgroups, RAM-backed temp folders, the environment it clears or sets, the core-dump limit, test parallelism.
- Try to reproduce, capped at two inputs: the red-first .NET fixture test and the farm .NET fixture test,
  each run at most five times in its package through `lym gate test`, plus at most five direct `dotnet build` runs of one fixture
  with and without the suspected setting.
- The report names the cause, or the strongest candidate with its evidence, and the change it would take.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-08): No bug fixed: a study that commits only its report

Decision: No bug fixed: this run studies the dotnet CLR crash and commits only a report, so red-first has no test to judge. The direct dotnet build runs (at most five, one fixture) run from the writer's own pane, in a fixture under its session scratchpad, removed afterwards, with -nodeReuse:false.

Rationale: The entry says a study, no fix; the scratchpad is the session's own temp space, outside the repository and the hub.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - change-description-repeats-wrong-claims (class consistency, severity MEDIUM, open in rounds 1)
  - history-misses-farm-environment-commits (class scope, severity MEDIUM, open in rounds 1)
  - rate-numerator-denominator-mismatch (class consistency, severity MEDIUM, open in rounds 1)
  - sentinel-atime-guess-as-fact (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
