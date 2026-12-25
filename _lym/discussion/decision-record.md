## Goal

```markdown
## What was seen

From `docs/research/csharp-run-trial.md`, fault 2: a reviewer called `lym gate test --tier 0 --tier 1` with two .NET test projects.
tier1 exited 1 with "no failing test or error line was read from its output",
while the log held `MSB1008: Only one project can be specified`.

- Explicit targets go into one invocation for every language (`internal/gatecli/tiers.go`),
  but `dotnet test` takes one project.
  The computed scopes of a .NET hub already make one invocation per project.
- The MSBuild line never reaches the failure report:
  `vstestCounter.Unparsed` returns nil (`internal/gatecli/counters.go`),
  and `tierFailedRun` falls back to the log's last error line only for a run on the farm (`internal/gatecli/failurereport.go`).

## What to change

- A gate call naming several .NET test projects runs each of them, the way the computed scopes do, and reports them as one result.
- A tier run that fails before any test runs shows the error line of its log, on this machine as on the farm, whatever the language.
- Set the `status` and `outcome` of `docs/research/csharp-run-trial.md` to what then holds:
  its fault 1 is the task `report-subdirectory-anchor`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - error-line-fallback-misses-exception-names (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
