# Run internal/farmlive at release, not in every gate

`farmlive-release-only` · Task · enhancement, gate, farm, deploy · starting · Worktree-Create

Depends on: [`gatecli-test-cost-cut`](design-gatecli-test-cost-cut.md)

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
