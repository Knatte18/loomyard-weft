# gatecli tests: wait on file events and drop repeat flow steps

The goal is to lower what `internal/gatecli`'s tests cost in git calls, processes and sleep seconds,
the sleep first, as PATTERN-test-speed asks.
The change is test-only.
At tier 2, `lym gate report` put the package at about 4 100 git calls, 4 200 processes and 23 s of sleep on 2026-12-17.
That reading included farm tests that were due to move out, so it is not a like-for-like baseline for this change.

## Waits follow file events

Waits of the farm, detached-run and shared gate tests that slept between reads of a file
now read it again when it changes, through `internal/fswatch`.
That includes the waits for the stand-in's tier record and the gate's wait record.
The main helpers are `awaitChange` and `eventuallyAt` in `test_integration_test.go`.
Helper processes that a test holds on a release file still poll it.

- A wait also reads once a second with no event, for changes no file event shows, such as a released lock.
- While a directory does not exist yet, the wait watches its nearest existing ancestor and moves down.
  Falling back to the one-second read instead was too late for the edited-plan step of `FrontLifeCycle`,
  which races the runner.
- While no watch can be set, the wait polls every 10 ms.
- `waitFarmStatus` runs `lym gate status` again on each change to the listener's state record or socket,
  and once a second with no change, where it ran it every 250 ms.
- `eventually` remains for states no single watched file shows, such as a process's end or an in-memory buffer.

## Dropped flow steps

Each dropped step repeated coverage that stays:

- SIGTERM to the runner, and a passed lease: `TestGateRunner`'s subtests and `TestJoinable`'s rows.
- A runner that never starts: `TestFrontStartRun`'s rows and `TestGateRunner_Refusals`' `PassedLease` row.
  The helper's `none` launch mode, used by that step alone, goes too.
- The hub and machine env files: `envconfig`'s rows cover the layering,
  and the shared-build env step of `LiveFlowsOverOneHub` covers the variables reaching a live tier.

## To check by hand

- The result in git calls, processes and sleep seconds is not stated:
  there is no before and after pair measured on the current code.
  To get one, measure the package's tier 2 tests at the merge base and at the branch head.
- When comparing sleep, note that the counter samples `time.Sleep` only (`internal/testkit/costkit/costkit.go`).
  A wait in `awaitChange` blocks in `select`, so its one-second and 10 ms timer waits are not counted.
  Part of any fall is therefore uncounted waiting rather than less waiting.
- Losing the only live test of a build-only run would not be a repeat-coverage drop.
  That test is the step "a dotnet scope that selected no test class" of `TestGateTest_DotnetBuildStep`,
  in `scopes_integration_test.go`; confirm that it stays.
- The waits still on `eventually` in `internal/gatecli`:
  confirm none reads a state that one watched file would show.
  "The run directory is gone" in `farmrun_integration_linux_test.go` globs across peer directories and stays polled.

## Merge danger

**Door:** two-way
**Blast radius:** tests
