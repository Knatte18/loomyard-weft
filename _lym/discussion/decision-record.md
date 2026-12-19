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

## Acceptance criteria
