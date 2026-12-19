```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked each claim and bound the record states, going one hop past the code it cites.

**Claims attacked**
1. D9: `ReexecLockWait`'s zero waits ten seconds. Held (`loop.go:318`, `reexecLockWait = 10 * time.Second`).
2. D9: `internal/beamcli/dobbydeps.go` is the one production builder of `Deps`. Held. The only non-test `dobbyengine.Deps{` literal outside error returns is `dobbydeps.go:445`.
3. D9: no hook marks the start of the wait. Held. `lock.go:41-45` calls `oslock.AcquireWriteWithin` straight; `Locked` runs only after the lock is taken (`loop.go:415`).
4. D9: the `loop_test.go:439-460` subtest is the one test of the suppress branch. Held. The other refused re-exec subtests (`:418`, `:534`) take the posting branch, and `:481` is a fresh start that never calls `postRefusedReexec`.
5. D9: setting the fresh-start wait below the hold catches a start misread as fresh. Held. A misread start refuses before the release, or returns before the rewrite and fails the landed-before-return assertion. The false pass when `Run` stalls past the hold before `ReadsAsReexec` (`loop.go:365`) is stated in the record.
6. D9: a 100 ms hold under a 400 ms `ReexecLockWait` runs without a timing race. Broken (F1).
7. D9 rationale: those waits and holds are the package's `tier0` sleep time, and only the fresh-start subtest waits `lock.ProbeGrace`. Broken (F2).
8. D9 criterion: no lock wait set above 500 ms. Held against the 10-minute wait at `loop_test.go:485`. The rule that subtest guards, which wait a fresh start takes, has a home as D1's "the loop's choice of lock wait" row.
9. D10: the per-row hub-copy count reaches the path D5 changes. Held. Every `copyHub`, `copyRegistered` and `beamHub` call outside `flowrig_integration_test.go` sits in a `Test` function; the only helper that wraps one is `beamHub`. No test file calls `hubforge.CopyHub` or `hubforge.CopyRegistered` directly, bypassing the helpers. The table-loop call is at `catchupflow_integration_test.go:447`.
10. D10: the count does not move with other tasks' git changes. Held, as long as the merge base is taken fresh after a merge from the parent.
11. D4: the two dobbyengine `tier1` files start no process and no git, and the package holds no other `tier1` test. Held. Only `stallchain_test.go` and `knockoff_relay_test.go` call `tiergate.Require(t, 1)`, and neither uses `exec.`, `gitkit` or `hubforge`.
12. D7: both `TestToldGeometryInvariant_AllowlistOnly` tests exist. Held (`dobbyengine/seam_enforcement_test.go:63`, `battenshed/seam_enforcement_test.go:41`).
13. Constraints: `arm.go`, `wire.go` and `innerrun.go` are on the ratchet. Held (`cmd/lym/filelength_test.go:28-30`).

**Findings**

- **F1 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md:129`. Summary: D9's 100 ms hold under a 400 ms `ReexecLockWait` leaves 300 ms of slack against a false failure, where today's 600 ms hold under 1 to 3 s waits leaves up to 2.4 s. The record names only the false-pass side of the race.
  Counterexample: in a loaded parallel `tier0` run, the release goroutine's `time.Sleep(100ms)` overruns by more than 300 ms. The re-exec step's `AcquireWriteWithin` hits its deadline and refuses, so a step that wants the lock taken fails. In the same way, a rewrite step whose `UpdateState` lands after `Run`'s 400 ms wait leaves `postRefusedReexec` reading this process's pid, so it posts the notice and the step fails. The lock poll is 10 ms (`oslock.go:20`), so the slack is the whole 300 ms.
  Evidence: `loop_test.go:442,447,465` (today's waits and holds), `loop.go:392-410`, `oslock.go:57-63`.
- **F2 — LOW, consistency.** Location: `_lym/discussion/decision-record.md:138-140`. Summary: the rationale says the lock waits and holds are the package's `tier0` sleep time, but the cost kit counts only the holds, so the new fresh-start field lowers no sleep figure.
  The lock waits poll inside flock's `tryCtx`, a `select` on a timer. `PATTERN-test-speed` (lines 364-368) says a timer wait in a `select` goes uncounted; only `time.Sleep` counts. In these tests that means `loop_test.go:447` and `:742`.
  The same passage says "only the fresh-start subtest" waits `lock.ProbeGrace`, but two subtests do: `loop_test.go:192` and `:481`.
  Evidence: `oslock.go:57-62`, flock `TryLockContext` and `tryCtx`, `pattern/PATTERN-test-speed.md:364-368`.

**Tool calls**
- Grepped `reexecLockWait`, the body of `oslock.AcquireWriteWithin`, and the `time.Sleep` calls in dobbyengine's tests: the manifest lacked the lock wait's polling and the default re-exec wait.
- Ran an awk listing of every `copyHub`, `copyRegistered` and `beamHub` call in battencli's test files by enclosing function: to check D10's count for helper indirection the manifest did not show.
- Grepped production `dobbyengine.Deps{` literals, dobbyengine's `tier1` files and their process or git use, the D7 guard tests and the ratchet entries: to check the record's claims about existing code.
- Grepped `boundedWaitRetryDelay`, `PATTERN-test-speed`'s sleep-accounting lines, direct `hubforge.Copy*` calls, and flock's `tryCtx`: to check the sleep-time claim and helper bypasses.

I created no throwaway repository.
