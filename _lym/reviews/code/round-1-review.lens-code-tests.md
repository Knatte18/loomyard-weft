```yaml
lens: code-tests
outcome: reported
```

The behaviours the diff adds or changes, and the test that would fail if each broke:

1. **The loop wakes on the exit of a pass the dobby spawned** (`awaitWake` and the `sleep` change): pinned by `TestRun_PassExitWakesTheLoop`, both rows. The probe timer never fires there, so without the exit wake the loop would sit until the context times out, `len(h.ticks) != stopAt` would hold, and the test would fail.
2. **`collectExits` reads an exit the wait already received** (`f.ended` / `f.result`): pinned by `TestRun_PassExitWakesTheLoop/APassThatMovedTheRunOnStartsTheNextAtOnce`. A flight left in place would read as in flight forever, so `passes` would stop at 1. Only exit code 0 goes through this path in any test, so a wrong `f.result` handoff for a nonzero code would pass.
3. **A move seen by a producer change sets `Advanced`**: pinned by the `APassThatMovedTheRunOnStartsTheNextAtOnce` row.
4. **A move seen by history length alone sets `Advanced`**: none. That row changes the producer and history length together, and every other harness keeps `HistoryLen` at 0. Dropping `run.HistoryLen != end.historyLen` from `triggerFor`, or not recording `historyLen` in `spawn` or `parked.go`, fails no test.
5. **A pass that exits 0 where the run stood gives no pass**: pinned by the `APassThatYieldedWhereTheRunStoodStartsNone` row, and by the existing `tick(false)` sequences after an exit 0 in `passes_test.go:313-336`. The row also pins that `spawn` records the producer: a zero `producer` would read as moved.
6. **A refused continue exit (`PassExitContinueRefused`) sets `Advanced`**: none. `passes_test.go:400-413` ("a refused continue pass owes a full pass…") ticks with `h.tick(true)` both times, so the probe trigger alone gives the full pass. Removing `end.code == PassExitContinueRefused ||` from `triggerFor` fails nothing.
7. **A failed pass, or a covered, owned-elsewhere or origin-wait exit, sets no `Advanced` and waits for the probe tick**: none. Every failing-pass test ticks with `h.tick(true)` (`passes_test.go:484-500`), and no test reads a nonzero exit on a non-probe tick and asserts that no pass is spawned. This is the guard the change description names against respawning a failing pass every second. A change to `end.code != PassExitContinueRefused && moved` or `end.code != 0 || moved` fails no test.
8. **`planPass` honours `Advanced`**: pinned by `TestPlanPass` rows `AdvancedGivesContinue` and `AdvancedToAnotherProducerGivesFull`, and by the `"Advanced"` entry of the non-acting-verdict triggers map.
9. **A resumed parked run's flight records `historyLen` and `producer`** (`parked.go:147`): none. `parked_test.go` has no case where a resume exits and the next tick gives a pass on `Advanced`.
10. **A first pass's exit, whose flight records zero `historyLen` and empty `producer`, sets `Advanced` once the run is listed**: none. No test starts a task from the board and checks that its second pass comes on the exit-woken tick.
11. **An exit channel closed without a value, received inside `awaitWake`**: none. No test closes an exit channel (`close(` finds nothing in `*_test.go`), so the new `readExit(exit, ok)` branch in `awaitWake` is not driven.
12. **An exit wake waits out the one-second floor and counts as an event for `nextWait`**: none specific to an exit. `TestRun_PassExitWakesTheLoop` does not assert `h.clock.waits`, so an exit wake that skipped the floor, or did not reset the wait, would pass.
13. **The pause-lift test's new expectation** (`pauselift_test.go:158-168`): the continue pass on the tick that reads the lift's exit, then another on the probe tick. It still checks what `TestDrivePasses_PauseLiftResumesTheHandBack` names, and both assertions are tighter than before, not looser.

Findings:

- **MEDIUM, design**, `internal/dobbyengine/passes.go:413`: the refused-continue arm of `Advanced` has no test that fails when it is removed. Evidence: `passes_test.go:400-413` drives both ticks as probe ticks.
- **MEDIUM, design**, `internal/dobbyengine/passes.go:413`: nothing tests that a failed pass is not respawned on its exit-woken tick, the respawn-rate guard the change description claims. Evidence: `passes_test.go:484-500` uses only `h.tick(true)`, and no `TestRun_PassExitWakesTheLoop` row has a nonzero exit.
- **LOW, design**, `internal/dobbyengine/passes.go:412`: nothing tests a move seen by history length alone. Evidence: `loop_test.go:146-149` changes the producer with the history length, and `runningRun` (`passes_test.go:358`) has `HistoryLen` 0.
- **LOW, design**, `internal/dobbyengine/parked.go:147`: the `historyLen` and `producer` a resumed flight records, and the `Advanced` trigger after a resume, are untested. Evidence: `parked_test.go:49` and `:188` are the only `ResumePass` fakes, and no tick after them asserts a pass on the exit-woken tick.
- **LOW, design**, `internal/dobbyengine/starts.go:390` with `passes.go:412`: nothing tests that a first pass's exit gives the next pass at once through `Advanced`.
- **LOW, design**, `internal/dobbyengine/loop.go:890-896`: the closed-channel branch of `awaitWake` is untested. Evidence: no `close(` on an exit channel in any `*_test.go` of the package.
- **NIT, design**, `internal/dobbyengine/loop.go:851-854`: nothing asserts that an exit wake waits out `wakeFloor`. Evidence: `loop_test.go:155-161` records waits in `h.clock` but the test never reads them.

Tool calls:
1. `grep` of the package's tests for `PassExitContinueRefused`, closed channels, `ResumePass` and `wakeFloor` — to find the tests behind each behaviour, which the manifest did not list.
2. `sed` of `passes_test.go:385-440` and the pass harness's `tick` — to see whether the refused-continue test ticks on probe ticks.
3. `grep` for the failing-pass tests, `runningRun` and first-pass tests — to check what covers failed passes and history length.
4. `sed` of `passes_test.go:484-500` and the `tick(false)` sites — to check whether a failed exit is ever read on a non-probe tick.
