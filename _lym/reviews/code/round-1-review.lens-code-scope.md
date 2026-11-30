```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Per change → decision**

- **C1 – wake the loop on a pass exit.** In `loop.go`, `sleep` and the new `awaitWake` select over the flights' exit channels. `flight.ended`/`result` keep the received exit, `collectExits` reads it, and `readExit` was extracted from it. → Goal point 1 ("When a pass dobby spawned exits, dobby wakes its own loop at once, as a watch event does").
- **C2 – that tick plans the next pass.** This covers `passTrigger.Advanced`, `daemon.exitsRead`, `passEnd`, `flight.historyLen`/`producer`, `triggerFor`'s Advanced rule, the `planPass` trigger clause, the `spawn(run RunView, …)` signature change, and `parked.go` recording `historyLen`/`producer` on a resume flight. → Goal point 2 ("That tick reads the exit and plans the run's next pass, so the next row starts at once").
  - The rule that a yield gives no pass narrows "plans the run's next pass" to exits that moved the run on or refused to continue it. This matches the goal's own aim, "so the next row starts": a yield starts no new row. It is not unrequested scope.
  - The `spawn` signature change and the `parked.go` edit are needed for C2's spawn-time snapshot.
- **C3 – package doc and `pattern/PATTERN-daemon-wakeups.md`.** C1 and C2 make the old wording stale, so these edits are forced.
- **C4 – `TestRun_PassExitWakesTheLoop`.** → Goal point 4 ("A test shows that a pass exit starts the next pass without waiting for the probe interval").
- **C5 – the new `TestPlanPass` rows (`Advanced…`, and the `Advanced` trigger in the no-act map).** Forced by C2's new trigger.
- **C6 – the `pauselift_test.go` expectation change (commit d20efbfb7).** Forced by C2: the lift's full pass moves the run on, so a continue pass now comes on the tick that reads its exit.

**Per decision → changes**

- Goal point 1 (wake on pass exit): C1, documented by C3.
- Goal point 2 (that tick reads the exit and plans the next pass): C2, with C1's kept exit read by `collectExits`.
- Goal point 3 (the probe timer stays as the fallback): no change is needed, and none removes it. `sleep` still runs the timer through `deps.Sleep(timerCtx, wait)`, and `nextWait` and the loop's `max(wait, d.probe, wakeFloor)` are untouched (`loop.go:686-691`, `loop.go:841-847`). It holds.
- Goal point 4 (a test shows it): C4.
- `Added after Discussion` entries: the record has none (`_lym/discussion/decision-record.md`).

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it or is kept by leaving the code alone.

Tool calls: none. The diff pieces, the decision record, `passes.go`, `loop.go` and `parked.go` were already in context.
