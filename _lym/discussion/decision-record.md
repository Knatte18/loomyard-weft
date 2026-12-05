## Goal

```markdown
## Seen (board tidy, 2026-12-05)

`gatecli-farm-shared-toolchain` (`d300ca2e2`) landed a shared toolchain parent only.
The shared build store its goal asked for is not built: its Code-Review left the finding `shared-build-store-not-built` open,
and the run took no timing before and after.
`lym report landed --slug gatecli-farm-shared-toolchain --extract` prints its record and landing summary.

## Idea

Build the shared build store on the farm, so farm tier runs of different tasks reuse one another's build output,
and record the before and after time of one farm tier run beside it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Shared caches for test farms only

Decision: Production already shares GOCACHE and GOMODCACHE in the farm's RAM root, and the per-call kept build stays per tree. The change adds a test flag -test-caches <dir> beside -test-toolchains, through which the non-root farm servers one gatecli test binary starts share one directory per language's caches (Go build and module cache, NuGet folder), made once per binary as sharedFarmToolchains is. Production code is unchanged.

Rationale: The finding shared-build-store-not-built from gatecli-farm-shared-toolchain meant the test farms, whose own RAM roots make every own-farm test build cold; production already shares the caches, so the narrower reading is the right one under full autonomy.

### Added after Discussion (parent, 2026-12-05): Two farm measurement calls

Decision: Two calls, one at a time in the foreground: lym gate test --tier 2 --host farm ./internal/gatecli, once on the base before any edit and once after the change is committed; read the own-farm tests' times from each report. If either falls back off the farm, report the hosts beside the figures and make no further call.

Rationale: Same measurement leave as the earlier task's record; two calls bound the cost and show the gain.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - lymtemp-production-remove-out-of-scope (class scope, severity MEDIUM, open in rounds 1)
  - timing-figures-no-path-sign (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
