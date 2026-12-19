# Wait on file and log events in internal/farmlive's tests

The tests of `internal/farmlive` spent most of their measured sleep time in fixed polls and one fixed sleep.
Each wait now blocks on the event it stands for, and every test still runs against a real listener, farm server or peer service.

## What changes

- **Listener state waits** (`lymnet/testkit/farmkit`).
  `WaitState`, and the bind wait behind `StartListener`, `RestartListener` and `StartOnAddressFrom`,
  used to read the state record every 5 ms.
  They now watch the record's file through `lymnet/internal/watch` and read it each time the listener replaces it.
  A one-second backstop still reads the record if the platform drops an event.
  If the directory can't be watched, the old 5 ms poll still runs.
  The lymnet tests that use these helpers get the same waits.
- **`waitUntil` in farmlive** now takes the directory where the awaited change lands, such as the directory of an installed lym, a pin directory or a kept release.
  It checks its condition on each `internal/fswatch` event there.
  If the directory doesn't exist yet, it watches the parent until the directory appears.
  It has the same one-second backstop, and it falls back to `pollkit` polling when neither directory can be watched.
  The release-probe test's own 10 ms loop now goes through `waitUntil` too.
- **Peer service link rounds.**
  The peer service tests used to sleep three rechecks (6 s) to let any further release push arrive.
  They now wait until the side that could push has weighed a push three more times.
  To make those rounds visible, `lymnet/peerservice` now logs a debug line each time it weighs pushing its release:
  once as a link opens, and again at each recheck.
  The tests run the services at debug level and count that line in standard error.
  Each write to the buffer wakes the wait.
  Each test still asserts the same push counts.

## Design decisions

- **Why a backstop.** Both watch packages drop errors reported after the watch opens, such as a kernel queue overflow, and tell callers to cover that loss.
  The one-second backstop is that cover.
  The wait itself is still driven by file events.
- **Where the fallback stays.** A wait whose directory can't be watched still polls with `time.Sleep`, so its cost stays visible in the test-cost sampling.
- **No new tests.** The change adds no test function, and no assertion changes.

## Figures

Test cost of `github.com/Knatte18/loomyard/internal/farmlive`, from the per-package cost rows:

| Tier | Run | Host | sleep_seconds | CPU (user + system) |
| --- | --- | --- | --- | --- |
| tier 1 | before | neve | 55 | 121.1 s |
| tier 1 | after | septim (farm) | 0 | 83.3 s |
| tier 2 | before | septim (farm) | 60 | 91.0 s |
| tier 2 | after | septim (farm) | 0 | 88.6 s |

Tier 2's before and after rows ran on the same host, so they compare: sleep fell from 60 s to 0 and CPU fell slightly.
Tier 1's before row ran on neve and its after row on septim, so those two rows do not compare.
Both after runs passed.
In each, the process-cap row was skipped on the farm and ran on the local machine.

## Merge danger

**Door:** two-way
**Blast radius:** tests
