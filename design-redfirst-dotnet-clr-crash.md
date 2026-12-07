# TestGateRedFirst_Dotnet fails on an Internal CLR error in the fixture build

`redfirst-dotnet-clr-crash` · Task · bug, gate, dotnet · running · Code-Burler-Review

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
