## Goal

```markdown
## Goal

`internal/farmlive` tests install, update, release probes and the peer service with a built `lym`.
Because its tests import `internal/testkit/lymbin`, `internal/impactset` puts it in nearly every gate's scope,
and it is the costliest package in tier 1 (128 s CPU, 77 s of it sleep).
Its tests matter when a release goes out, not on each change.

## Change

- Move farmlive's tier 1 and tier 2 tests to a tier of their own that no run's gate and no finalize runs,
  and that the deploy step runs before it sends a release, refusing the release when it fails.
- The tier also runs by hand with `lym gate test --tier <n>`.
- A diff touching `internal/farmlive` itself, or the farm, release and peer code it tests, still runs it in that run's gate,
  so a change to the farm is proved before it lands.

## Limits

- No test is dropped or replaced by recorded behaviour; they run at another time.
- State the gate tier times before and after from `lym gate report`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): The hub orch applies the tier5 gate config after landing

Decision: This run lands the code only. Once it lands, the hub orch applies the three gate.yaml changes the run named (tiers.tier5 with its watch_paths, gates.release with tiers [5] and scope all, and tier 5 added to gates.batch, webster-fix, darn-write, code-burler-fix and harden-burler-fix) from the prime, with the lym built from the landing. After figures are measured after that, outside this run.

Rationale: gate.yaml is hub-wide and a run may not write it; the installed lym may not accept watch_paths or a release gate key until the landing's build is installed, so the config follows the landing.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - crashreport-test-runs-in-task-gates (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-6e53cc -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 1 at Code-Bouncer of run farmlive-release-only: Option (a). Keep TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime in tier5 with no //lym:only marker. Reword the upkeep carve-out in pattern/PATTERN-test-speed.md to say that this tier5 .NET test runs at a task key whose change touches a gate.tiers.tier5.watch_paths path, and that this is accepted because a farm change must be proved before it lands. Replace "tier5 already keeps the test out of every task gate" in _lym/landing/summary.md with that same account.
<!-- /lym:ruling arbiter-r1-6e53cc -->
