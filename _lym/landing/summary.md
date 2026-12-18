# Cut gatecli test sleep with file-event waits and drop covered steps

`internal/gatecli`'s tests spent most of their sleep in poll loops that read a file, slept and read it again.
These loops were in the farm tests and the detached-run tests.
They now wake on the file's change.
Five flow-test steps whose behaviour other tests already assert are removed.

## Result

The whole package's test binary was run up to `tier2`, which covers every test of the package, on one host.
The figures come from the binary's own cost line:

| | Git calls | Processes | Sleep seconds |
|---|---|---|---|
| Before, on the parent tip after the farm moved into `lymnet` | 4 111 | 4 255 | 30 |
| After | 4 025 | 4 170 | 4 to 5 |

The aim was the sleep first, then git calls and processes.
The sleep falls by about 85 %, and git calls and processes by about 2 % each.
A git census of the non-farm tests shows the remaining calls sit in flow steps that are each the only live test of what they assert.
`TestGateTest_ScopeFlows` holds 662 of them, and no step of it is covered elsewhere, so it is unchanged.

## What changed

- **Event waits.** `awaitChange` in `test_integration_test.go` watches a directory through `internal/fswatch`.
  It reads its condition again on each change to the named entries, and on a one-second backstop tick.
  The backstop covers a change no file event shows, such as a lock released by its holder's exit.
  While the directory does not yet exist, it watches the nearest existing ancestor and moves down as directories appear.
  `eventuallyAt` wraps it for one file.
- These waits use it:
  - in the farm tests: the listener's state record (`awaitListenerState`, which `awaitState` and `awaitProvisioned` use), `awaitFile`, `waitFarmStatus` and the runner's pid file;
  - in the detached-run tests: a run's phase, current-run, process, exit, line and pid files.
- `waitFarmStatus` takes the listener's paths and runs `lym gate status` again only when the state record or socket changes.
  It no longer starts one every 250 ms.
- `eventually` stays for waits no file change shows, such as a process's end.
- **Dropped steps:**
  - `TestGateTest_DetachedRun_FrontLifeCycle`'s "a SIGTERM to the runner…" and "a passed lease ends the tier…" steps.
    `TestGateRunner`'s two subtests assert the same exit files, ended tier trees and free slots.
    The `TestJoinable` rows and gatecore's replay rows assert the going answer and that an ended run is not joined.
  - `TestGateTest_DetachedRun_FrontLifeCycle`'s "a runner that never starts…" step.
    `TestFrontStartRun`'s rows assert the failed call, its lines and the front's claim.
    `TestGateRunner_Refusals`' `PassedLease` row asserts the hand-call refusal.
    The helper's `none` launch mode, which only this step used, goes with it.
  - `TestGateTest_LiveFlowsOverOneHub`'s "inside a hub the env module loads the hub file…" step.
    `envconfig`'s rows assert the machine-over-hub layering, and the shared-build env step asserts the env module's variables reaching a live tier.
  - `TestGateTest_DotnetBuildStep`'s "a dotnet scope that selected no test class…" step.
    `LiveFlowsOverOneHub`'s shared-build step asserts the build running once in a slot and its exit failing the call.
    `TestPlanTierRuns`' dotnet row asserts tier1 running whole.
    The commit message of this cut names that test `TestPlan` by mistake.

## Design decisions

- An event wait keeps a one-second backstop rather than a pure event wait.
  A listener's liveness is its lock, and a lock released by a process's exit writes no file.
- No test is replaced by a recording or a stand-in of git, a hub or a repository.
- No test moves to a later tier.
  Every heavy flow step left is the only test of a behaviour that needs a live hub, live processes or real git.

## Merge danger

**Door:** two-way
**Blast radius:** tests
