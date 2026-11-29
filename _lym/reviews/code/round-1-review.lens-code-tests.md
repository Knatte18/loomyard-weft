```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I named the test row that pins it, or none.

**Per behaviour, the test that pins it**

1. Resume waits for a live driver to park, then wakes it. Pinned by `TestResumeVerb_WaitsForThePark` / "a live driver that parks during the wait is woken".
2. Resume waits for a run lock held over a halted run to be released, then wakes. Pinned by the row "a run lock released during the wait lets the parked driver be woken".
3. Resume waits for a Go driver lock to be released, then spawns. Pinned by the row "a Go driver lock released during the wait gives way to a spawned Go driver".
4. Resume refuses past the cap, naming the retry, with the pause sequence 1s, 2s, 4s, 3s. Pinned by the rows "a driver that never parks is refused once the cap passes" and "a run lock held past the cap is refused naming the retry".
5. Resume refuses at once under `--no-wait`, with the flag parsed through `resumeCmd`. Pinned by the row "no-wait refuses at once".
6. Resume answers a driver with a wait record at once and fills the `waiting` field. Pinned by the row "a Go driver waiting out a network failure is answered at once". That row asserts no wake and no spawn. It does not assert that the pusher or status pane go untouched.
7. Resume's bootstrap lock is released during each pause and at the end. Pinned by the `assertBootstrapLockReleased` calls in `atPause` and after the call.
8. `spawnOrAwaitPark` covers park then resume, driver lock released then spawn, the cap, `--no-wait`, the wait-record answer with its slug, and lock release. Pinned by the `TestSpawnOrAwaitPark` rows.
9. The `start` command parses `--no-wait` and passes it to `newParkWaiter`. None: `TestSpawnOrAwaitPark` builds the waiter itself and never goes through `startCmd`.
10. `newLoomCLI` wires `parkWait`, with cap `parkWaitCap`, clock `time.Now` and pause `sleepContext`. None: `cli_test.go:110-122` asserts other `newLoomCLI` seams but not `parkWait`. If that wiring is dropped, every production wait silently becomes a refusal at once.
11. `parkWaitCap` resolves through `shuttleengines.KeepWarm` from the strand name in the environment. None (it is a thin wrapper, so this is minor).
12. A pause cut short by the context ends the wait and the next attempt refuses (`pauseBeforeRetry` sets `noWait`). None.
13. An unreadable wait record is logged at Warn and read as none (`drivingDriverWait`'s error branch). None, though the summary states it as a design decision.
14. A zero-value `parkWaitSeams` waits not at all, so `cap == nil` sets `noWait`. Pinned indirectly by the existing refusal rows at `resume_test.go:250,258-260,276`, which use hand-built receivers, and by the start tests that pass a nil waiter.
15. Batten's child start passes `--no-wait`. None: the Spawn closure in `internal/battencli/wire.go` around lines 1530-1556 has no test, and the battencli tests found never exercise its argument list. The entry's Delivers clause makes this a consumer-facing behaviour.
16. `childSpawnError` maps the not-parked refusal to `ErrChildNotParked`. Unchanged, and still pinned by `internal/battencli/wire_test.go:550-704`.
17. A start or resume that waits for a run lock or park counts as an unbounded-wait file for the guard. Pinned by `cmd/lym/daemonwakeups_test.go` through its new `unboundedWaitFiles` entry.

**Findings**

- **MEDIUM, design. No test pins that the `start` command wires `--no-wait` into its waiter or that `newLoomCLI` sets `parkWait`.**
  - Location: `internal/loomcli/start.go` (`startCmd`: the `noWait` flag, and the `newParkWaiter(c.parkWait, noWait)` call at the `spawnOrAwaitPark` site) and `internal/loomcli/cli.go` (`c.parkWait = parkWaitSeams{...}`).
  - Breaking either line, by dropping the flag binding or leaving `parkWait` unset, fails no test.
  - An unset `parkWait` turns the whole wait off in production, while every test stays green because the tests set `c.parkWait` by hand.
  - Evidence: `parkwait_test.go:567` calls `spawnOrAwaitPark` directly with `newParkWaiter(clock.seams(...), tt.noWait)`. `cli_test.go:110-122` asserts other seams only.
- **MEDIUM, design. No test pins that batten's child start passes `--no-wait`.**
  - Location: `internal/battencli/wire.go:1545`.
  - Removing the flag would make each batten or dobby tick block for up to the keep-warm cap, with no failing test. The entry names this flag as fixed for consumers.
  - Evidence: `wire.go:1545`. No battencli test references `NoWaitFlag`. The grep for `NoWaitFlag`/`no-wait` in `_test.go` files outside `parkwait_test.go` returned nothing.
- **LOW, design. Neither the context-cancelled exit of the wait nor the unreadable-record fallback has a test row.**
  - Location: `internal/loomcli/parkwait.go`, in `pauseBeforeRetry` (`w.noWait = true` on a sleep error) and in `drivingDriverWait`'s `err != nil` branch.
  - The fake clock's sleep always returns nil, and no row writes a corrupt wait record.
  - Evidence: `parkwait_test.go:306-313` (the sleep returns nil), `parkwait.go:231-233` and `parkwait.go:244-247`.

**Tool calls**

1. Ran one grep: read `bootstrapverb_test.go` and searched the battencli and loomcli tests for Spawn, `parkWaitCap`, `pauseBeforeRetry` and unreadable-record coverage. My context did not yet show whether any test goes through `startCmd` with flags, exercises batten's Spawn closure, or covers the helper error paths.
