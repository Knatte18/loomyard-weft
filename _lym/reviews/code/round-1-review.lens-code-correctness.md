```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: I ran each function and branch the diff adds or changes on a concrete input.

**Function and branch list**
- **`awaitWake`, nil timer (the look-only call in `sleep`):**
  - Cases: no flights; a flight whose exit is buffered; a flight whose channel closed without a value; a nil `events` channel.
  - Results: the default case returns false. Index 1..len(slugs) maps to `slugs[chosen-1]`, since cases and slugs are appended in the same loop. A closed channel gives `ok=false`, and `readExit` turns that into the code-1 failure. A nil `events` channel is never chosen.
  - Correct.
- **`awaitWake`, timer set:**
  - Cases: the timer closes first; an exit and the timer are ready together.
  - Results: a closed timer lands at index len(slugs)+1 and returns false. When both are ready, `reflect.Select` picks one at random. If it picks the timer, the exit stays in its channel, and `collectExits`' non-blocking receive reads it on the next tick. Either way the exit reaches that tick's planning.
  - Correct.
- **`awaitWake` on ended flights:** a flight already marked ended is left out of the select, so a held exit never re-wakes the loop. On a non-scheduling tick (anchor move, adopt hold, catch-up), `collectExits` does not run and the exit stays held. No hot loop results. Correct.
- **`sleep`:**
  - An exit wake: the tick floors at `wakeFloor` measured from `lastTick` and drains watch events only. The exit is kept in its flight, and `event=true` resets `nextWait` to the probe interval.
  - The timer path: `stopTimer` is called, then `<-timerDone`.
  - Correct.
- **`collectExits`:**
  - Cases: a flight that `awaitWake` marked ended; an unended flight that has exited; an unended flight still running; a first-pass flight.
  - Each exit is read once. The flight is deleted, `exitsRead` is filled, and the exit goes to `firstPassExited` or `passExited` as it did before.
  - Correct.
- **`readExit`:** `ok=false` gives the code-1 failure text; `ok=true` returns the exit unchanged. Correct.
- **`triggerFor`, Advanced:**

  | Exit | Run afterwards | Advanced | Correct |
  | --- | --- | --- | --- |
  | 0 | producer changed | true | yes |
  | 0 | history grew, producer unchanged | true | yes |
  | 0 | same history and producer (a Yield) | false | yes |
  | `PassExitContinueRefused` (79) | any | true; `passExited` set `FullPassOwed`, so a full pass follows | yes |
  | 1, 77 or covered | any | false | yes |
  | First pass (historyLen 0, producer ""), claimed, 0 | listed with a producer | true | yes |
  | First pass, unclaimed | not listed | unused | yes |

  A Yield, per `internal/shedengine/run.go:513`, "is left exactly as it was", and only budget-exempt Stucks fold history (`run.go:775`). So a run waiting at a row neither grows its history nor changes its producer, and is not passed on every wake. Correct.
- **`planPass` with Advanced:** it sits after the verdict, cancel, in-flight and owned-elsewhere gates. A Run-Shed run with no debt gets a continue pass; any other producer gets a full one. Correct.
- **`spawn(run, …)`:** a spawn error goes to `passExited(…, 1, …)` with no flight. On success the flight records the run's history length and producer from this tick's listing. Correct.
- **`resumeParkedRuns` flight:** the flight carries the history length and producer. A resume that exits 0 with neither changed gets no immediate pass, and later passes come from child writes or the probe. Correct.
- **Failure path, `drivePasses` after `collectExits`:** `Runs()`, `recordOwed` or `ReadState` fails. The exits were already consumed and recorded, but the next tick's `collectExits` resets `exitsRead`, so the Advanced trigger is lost. Not correct: finding 1.

**Findings**

1. **LOW · design · `internal/dobbyengine/passes.go:231-251` (`drivePasses`).** If any of `deps.Runs()`, `recordOwed` or `ReadState` fails after `collectExits`, the exits are already consumed. The next tick then starts with an empty `exitsRead` (`passes.go:452`), so a pass that moved the run on gets no Advanced trigger. The run falls back to the probe tick: the idle gap returns on a tick-failure path. Evidence: `passes.go:231-251`, `passes.go:452`.

Tool calls:
- Grepped the `HistoryLen` writers: needed to know how `RunView.HistoryLen` is derived; the manifest lacked it.
- Grepped history append and fold sites: needed to know whether a yield grows the history.
- Read `internal/shedengine/run.go:720-769` (`appendOrFold`): the fold rule was not in context.
- Read `foldsInto` and the BudgetExempt sites: the fold conditions were not in context.
- Grepped Yield handling in `shedengine`/`battenshed`: needed to confirm a yield leaves the run unchanged.
