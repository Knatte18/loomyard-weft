## Goal

```markdown
## Seen (2026-12-04, gatecli-farm-tests-cost Code-Bouncer round 1, F1)

`gatecli-farm-tests-cost` merged the farm flows of `internal/gatecli` onto one live farm, so the module fetch runs once per package.
The tests that keep a farm of their own (life cycle, authentication, stalled client, farm status, .NET) each still pay the toolchain send and a cold build.
`internal/gatecli/farmrun_integration_linux_test.go` notes that a second server on the first server's test root would sweep the Go distribution that server is still unpacking.

## Idea

Let the farm servers one test binary starts share one toolchain and build store, made once per binary, with a farmserve guarantee that one server never sweeps a distribution another is unpacking.
Measure the own-farm tests before and after in one whole tier2 run of `./internal/gatecli` each.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Measurement calls on the farm

Decision: Two calls, one at a time in the foreground: lym gate test --tier 2 --host farm ./internal/gatecli, once on the base before any edit and once after the change is committed. Read the own-farm tests' times from each report.

Rationale: The operator wants every tier but tier0 tested on Septim; the own-farm tests run there since upkeep-farm-skip-end.

### Added after Discussion (parent, 2026-12-04): Repeat the base call on the farm

Decision: The base call fell back to Neve; septim is connected again. Make the base call once more with --host farm before the change is measured, so both figures come from septim. If either call falls back again, report the hosts beside the figures and make no further call.

Rationale: Times from different hosts do not compare.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
