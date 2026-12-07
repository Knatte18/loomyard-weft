## Goal

````markdown
## What was seen (board tidy upkeep, 2026-12-07)

`lym gate test --gate upkeep` failed in guard tier1 on
`TestGateRedFirst_Dotnet/OnlyTheTestThatFailsOnTheBaseIsNamedRed` (`internal/gatecli/redfirstdotnet_integration_test.go`):

```
redfirstdotnet_integration_test.go:107: red-first = exit 5, envelope "{\"error\":\"gate red-first: the run of Fixture.Tests/Fixture.Tests.csproj ended with exit 134 before any test ran, so the check cannot judge the tests on the base; ...
redfirstdotnet_integration_test.go:110: red-first printed "... Fatal error.\nInternal CLR error. (0x80131506)\nAborted (core dumped)\ngate test: build before tier0 wall 1.4s exit 134 ...; want the tier run to report "discovered 2 passed 1 failed 1"
```

The fixture's `dotnet` build on the base checkout crashed the CLR (exit 134) before any test ran, so the test saw no red test.
The run was local, on Neve, with no farm connected.

## Idea

Find whether the CLR crash is the host's `dotnet` failing under the test's parallel load or environment, or something the red-first checkout hands it.
If it is the host's, the test should tell a crashed toolchain apart from a wrong red-first verdict instead of failing as one.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - gate-wide-shared-build-rerun-unlicensed (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-6eba2d -->
- Ruled by arbiter on 2026-12-07, on finding F2, at round 1 at Code-Bouncer of run redfirst-dotnet-clr-crash: Revert the shared build's crash rerun: put runBuild in internal/gatecli/build.go back to main's single run (its doc, the runBuildOnce and buildAttempt split, the Rerun mark on the build record and the exit-code reading added for it), and drop the rerun's lines in internal/gatecli/doc.go, cli.go (the rerunDelay and defaultRerunDelay comments), run.go (the buildDone comment), internal/gateslot/config.go, runlog.go, template.yaml, tiers.go, docs/dotnet-hub.md, docs/overview.md and pattern/PATTERN-gate-slot.md, and the crash-once build step and its stand-in hook in internal/gatecli/test_integration_test.go. Keep crashSignalOf (used by noTestRanReason and tierrun.go's runnerCrash), the red-first crash wording, its row in redfirstdotnet_test.go, the crash check in TestGateRedFirst_Dotnet and the file-length ratchet entry if tierrun.go stays a line shorter, and rewrite _lym/landing/summary.md to describe only what remains.
  Follow-up work outside the run, filed as the board note redfirst-dotnet-followup-6eba2d (Rerun a crashed shared build in lym gate test).
<!-- /lym:ruling arbiter-r1-6eba2d -->
