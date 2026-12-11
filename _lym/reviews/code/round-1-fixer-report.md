---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commit `1ec10c49f`, fixed as proposed; hardened in `bf7240287` after the self-check).
  `endSessionAndEmptyServerLocked` (`internal/reedengine/serverlock.go`) still takes the teardown branch when `IsNoServer` matches.
  On any other listing error it now scans the socket's processes:
  - no process on the socket: teardown, the same as a no-server error;
  - a process on the socket: the server stays up and a Warn is logged;
  - the scan itself failed: the server stays up and a Warn is logged.
  The scan is the new `socketProcesses() ([]int, error)` in `proctree_linux.go` and `proctree_windows.go`. `serverProcessesOnSocket` wraps it, so its other callers are unchanged.
  There is a new Engine test seam, `serverProcesses func() ([]int, error)`, in `lock.go`.
  The doc comment on `endSessionAndEmptyServerLocked`, `DownResult.EndedServer`, the package doc invariant (`doc.go`) and the inline comment now state the new rule.
  The stale "backstop only" sentence on the Linux `serverProcessesOnSocket` doc is gone.
  `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer`:
  - The seam is set in every row.
  - `ListingFails` was renamed `ListingFailsWithAProcessOnTheSocket` and scripts pid 5151.
  - New rows: `ServerExitsDuringTheListing` (`exit status 1: server exited unexpectedly` with no process on the socket expects the server ended and the stop written) and `ListingAndSocketScanFail` (expects the server left up).
- **F2** (commit `7bf967548`, fixed as proposed).
  The test is renamed `TestEnsureServerAndSession_HoldsTheServerLockFromItsSessionCheckThroughItsSpawn`.
  It sets `e.toldTmux = true` and scripts `new-session` to fail with `spawn refused`.
  It asserts that the error is that refusal, that no boot call ran unlocked, and that `has-session` and `new-session` both ran under the lock.
  The review's unverified fact holds: on the told path, no other fake answer was needed before `new-session`.
- **Change description** (`_lym/landing/summary.md`): updated for the new listing rule, the renamed and added rows, and the renamed lock test. `lym loom validate-description` reports ok.

Red-checks, each run through `lym gate test --tier`-default tier0 with a `-run` filter, then restored to an empty `git diff`:

- `ListingFailsWithAProcessOnTheSocket`: failed when the leave-up branch was disabled (`len(pids) > 1000`): `EndedServer = true; want false`, `kill-server calls = 1`.
- `ServerExitsDuringTheListing`: failed when every failed listing left the server up (`len(pids) >= 0`): `EndedServer = false; want true`, `kill-server calls = 0`.
- `ListingAndSocketScanFail`: failed when the scan-error branch was disabled: `EndedServer = true; want false`, `kill-server calls = 1`.
- `TestEnsureServerAndSession_HoldsTheServerLockFromItsSessionCheckThroughItsSpawn`: failed when `serverLock.Release()` ran at the top of `spawnSession`: `boot calls made without the server lock = [new-session]`.

The final gate is `lym gate test ./internal/reedengine` at tier0: 1184 passed and 0 failed.
`GOOS=windows go build ./internal/reedengine` compiles.

## Self-check

- fix-code-correctness, LOW: a failed scan reads as a free socket. Merged with the two findings below. Fixed with my own change in `bf7240287`, which the review's proposal did not cover.
- fix-proposal, MEDIUM: on Windows, a failed CIM query reads as no process, so Down can kill a live shared server. Merged and fixed in `bf7240287`: the scan reports its own error, and Down leaves the server up on it. Covered by the new `ListingAndSocketScanFail` row.
- fix-code-consistency, MEDIUM: the same scan-failure contradiction. Merged and fixed in `bf7240287`.
- fix-code-consistency, MEDIUM: `_lym/landing/summary.md` stated the old listing rule and the old test names. Fixed. The description validates.
- fix-code-correctness, LOW: a server still exiting when the scan runs is left up, so the race is narrowed, not closed. Disputed, ground `premise false`.
  - The changed doc says only that the process table decides a failed listing, and that holds. It does not claim the race is closed.
  - The residual case keeps the pre-fix outcome, so under the rubric this is a further improvement that the fix did not make worse.
  - On Linux, an exited server whose process lingers as a zombie has an empty `/proc/<pid>/cmdline`, so the scan does not match it.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
