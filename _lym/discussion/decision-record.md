## Goal

```markdown
## Seen (board tidy 20261205T182936Z)

The upkeep gate's tier1 run on the farm (septim) skipped `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`.
`dotnet nuget locals` exited 1 there: creating the `NuGet-Migrations` mutex, `mkdirat` on
`/srv/lf/v8fg/home/.dotnet/corefx/Runtime/SharedMemory/.dotnet/shm/session0` returned `ENOENT` (`farmdotnet_integration_linux_test.go:245`).
The program ran and failed, yet the test skipped and the gate reported no failure.

## Idea

Make the farm's dotnet home hold what `dotnet` needs to create its shared-memory folders, so the test runs on the farm.
And let a skip cover only a missing program: a program that runs and errors fails the test.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dotnet-target-framework-skips-on-error (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
