## Goal

````markdown
## What was seen

`dotnet test` of the C# fixture in `internal/gatecli`'s farm tests, run on a test farm, ended with:

```
Fatal error.
Internal CLR error. (0x80131506)
Aborted
```

The gate reads exit 134 as a runner crash on the farm and reruns the tier on this machine, where it passes, so the farm test fails on the run's host.

## How it was reached

- `lym gate test --wait --no-carry --host local --tier <1|2> ./internal/gatecli -- -count=1 -v`, which runs the `//lym:only upkeep` .NET farm tests since it names no gate key.
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks/TheFarmGetsWhatItLacksOnce...`: the second of its two farm runs, on a farm whose caches the first run filled, crashed in two of the five calls that reached it on the ts-gatecli-farm branch (once with that farm started under umask 077, once without); its first run passed each time.
- ts-gatecli saw the same CLR crash in a tier2 .NET farm run.
- No crash showed in four calls on main at e7e532502.

## Open

Whether the cause is the farm's handling of the kept .NET toolchain, two .NET farms of one test binary sharing the toolchain parent, or load on the host.
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-07): No test seam

Decision: No test seam: the crash is intermittent with an unknown cause. Scope the task to diagnostics: a .NET farm run that ends on exit 134 keeps the runtime crash output and names it in its result, so the next crash shows its cause. No repro calls.

Rationale: Under full autonomy the narrower reading wins; a repro loop spends gate time on a cause that may not show, while diagnostics catch it on its next natural occurrence

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - crash-report-test-ignores-report-text (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
