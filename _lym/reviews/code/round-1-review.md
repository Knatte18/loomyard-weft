---
verdict: APPROVED
---

No finding is kept. The review range is `83bdab2c1..HEAD`: commits `caa0e882a` and `559ba6702`.

## Focus entries

- `StartOnAddressFrom` (`internal/testkit/farmkit/farmkit.go:209-226`):
  a non-EADDRINUSE failure still ends the test on the first attempt,
  and five EADDRINUSE binds in a row end it at `attempt == 5`.
  `StartOnFreePort` hands `FreeAddress` to it, which keeps the base loop's behaviour.
- `addressBelowEphemeralPorts` as the drawer: `lowPortsHandedOut.LoadOrStore` skips every port handed out before, so each retry draws a new port below the ephemeral range.
  The returned options carry that address, and `RestartListener` reuses it, as the comments at `update_integration_linux_test.go:277` and `:399` say.
- `busyspin` and the `ACPUWatchdogQuit` row: the watchdog's `sampled.CPU` is utime+stime from `/proc/<pid>/stat`, which sums every thread of the process (`internal/proc/proc_linux.go:142`, `internal/gaterun/watchdog.go:121`).
  So the spinner's threads count together toward 90 percent of a core.
  The binary path ends in `.test`, and the quit line names `busyspin.test`, which matches the row's `quits`.
- `buildTestdataCommand`: the source path, the `CGO_ENABLED=0` static build and the output path match the base's inline seccomp-probe build.
  The row registers `killExecutablesUnder(t, runDir)` before it builds, and the spinner lives under `runDir`, so a leftover spinner is still killed.
- Commit trailers: `caa0e882a`'s `Root-Cause:` names the single-bind start of a probed low port, which the diff replaces with a retrying start.
  `559ba6702`'s names the single-threaded shell loop, which the diff replaces with the spinner.
  Neither commit message claims agreement or improvement with figures, and the change description's figures are reports of past runs, not measurements of the change.

## Substrate run

`lym gate test --tier 1 ./internal/farmserve -- -run 'TestRunnerMode/TheResultCarriesWhatTheAttemptFound/ACPUWatchdogQuit|TestRunnerMode/TheFilterAndTheCoreLimitBoundEveryCommand|TestUpdate/(ACallerOfAnotherBuild|AnUpdatedServerWhoseStartProbesFail)' -count=1`:
8 discovered, 8 passed, exit 0 (log `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261205T191747Z-tier1-4080334.log`).
`ACPUWatchdogQuit` passed in 2.19s, well under the runner's deadline, so the watchdog quit the spinner.

## Rejected

- Under a cgroup CPU quota of one core or less, Go sets `GOMAXPROCS` to 1 and the spinner runs one thread, as the old shell loop did (code-correctness's observation): nothing read shows that the farm runner sets such a quota on a run, and the case would be no worse than the base.
- `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md:130` still names `busy.test`: it is a dated measurement report, which the rules exempt from going stale.
- The diff also changes `AnUpdatedServerWhoseStartProbesFail…`, which the board entry does not name: it has the same probe-then-bind race in the same test function, so the change falls under the entry's "make it hold".
