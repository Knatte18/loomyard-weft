```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed.

1. **MEDIUM.** Changed text: `internal/farmserve/runner_integration_linux_test.go`, row `ACPUWatchdogQuit` (F10).
   - **Summary:** the row passes on a failure that has nothing to do with the watchdog.
   - **Evidence:** `holds` is `r.ExitCode != 0 && !r.TimedOut`, and it never looks at `output` for the watchdog's line. A failing `cp "$(command -v sh)"`, or a process-cap kill (this row's `SamplePeriod` also turns the cap on), satisfies it with `Watching` dropped. F10 asked to "assert the kill in the result or output". The watchdog prints `gateslot.WatchdogLine`, which names `busy.test`.

2. **MEDIUM.** Changed text: the same row.
   - **Summary:** it depends on real CPU share, so it can fail under load.
   - **Evidence:** `watchdog.account` resets `busy` to 0 unless a sample reads at least `busyCoreFraction` (0.9) of a core. The window of 1 s needs two such 500 ms samples in a row. Gate tiers run in a scope with `cpu.weight` 1 (`internal/gatecli/doc.go`, "Child lifetime"), beside other test binaries. A starved busy loop is never quit, and the row fails after `runnerDeadline`. I built this from the code and did not reproduce it.

3. **MEDIUM.** Changed text: the rows `AMemoryGuardKill` and `ACPUWatchdogQuit` (F10).
   - **Summary:** when either row fails, it leaves `hog.test` or `busy.test` running after the test, and the busy loop spins a core indefinitely.
   - **Evidence:** this session's red-check left two of each alive, and they had to be killed by pid. `startRunner`'s cleanup ends only the runner. Runner mode run alone has no server to kill the run's processes. The rows register no cleanup of their own, such as a kill by the `LYMFARM_RUN` entry or by pid.

4. **LOW.** Changed text: `internal/farmlisten/accept.go`, `heldFarm.refused` (F4).
   - **Summary:** two refused machines that redial alternately still log a Warn at every redial.
   - **Evidence:** only the last refused machine is remembered. With A and B both refused, each redial differs from the previous one, so `log` stays `logger.Warn`. This takes three farm machines. F4's premise (a repeating failure warns once per episode) stays open for that case.

No other proposal gave me a concrete breaking case.

Tool calls:
- One grep for `slot_free` and `holders` consumers outside tests, to see whether anything needs `holders` when `slot_free` is false (F17). My context did not show other packages' readers; none turned up that does.
