```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through it and recorded whether the result was correct.

**Cases run**

- `battenRunsWhere` / `dobbyParentRuns`: called with keep `parent == ""` for the prime and `parent == "a-beam"` for a beam. The prime's runs and the beam's runs separate correctly, and the invalid-anchor error still comes back before the filter. Correct.
- `HubSlots`, empty run list: returns `{MaxRuns: cfg, OtherRuns: 0}`. Correct.
- `HubSlots`, another dobby's first pass with a seed but no status file yet: `battenRunsWhere` drops it at `found == false` (dobbyreads.go:115), so it is not counted. The asking dobby does count its own such flights (`runsInFlight`, starts.go:351-355). The counts are asymmetric, which feeds finding 2.
- `HubSlots`, another dobby's run whose status state is `done` and whose entry is released again (the case `DobbyTasks` handles at dobbyreads.go:568): the entry is not done, so `entryEnded` is false. `runTakesNoSlot` is false, so the run is counted. The owning dobby drops it (passes.go:218-221, view.go:118). Wrong (finding 1).
- `HubSlots`, a run whose `owners.Effective` call fails while recursing to a parent beam whose parent does not read: the whole call returns an error (diff 002 lines 75-78). This breaks the per-run "left out with one Warn" contract its doc states. Wrong (finding 3).
- `HubSlots`, the prime's `beam.yaml` invalid while a beam's dobby asks: returns an error. A beam's own `LoadConfig` never read the prime's anchor layer, so this failure is new to beams (finding 4).
- `HubSlots`, a pawl run without its hold, a done or gone entry, and a run owned elsewhere: each is excluded. Correct.
- `startReady`, nil `Deps.HubSlots`: behaves as before. Correct.
- `startReady`, hub `{Max:4, Other:2}`, 3 ready tasks, `max_runs: 3`: starts a and b, then `hubCapHolds(4 >= 4)` breaks. Correct.
- `startReady`, hub `{Max:0}`: held. The log reads "0 runs in flight across the hub, at beam.hub_max_runs 0". Correct.
- `startReady`, front task open: the hub check is skipped and the front task starts. Correct, and consistent with the view.
- `startReady`, `HubSlots` read fails: the function returns the error. `tick` then returns at loop.go:762-764, so `countLandings` and `clearDoneRuns` (loop.go:766-770) are skipped on every tick with a ready task (finding 4).
- `startReady`, a hub read on several starts in one tick: the snapshot is read once and `running` increments. Correct within one dobby, but see finding 2 across dobbies.
- `hubCapHolds`: I ran hold then hold (one log line), then hold then a start let through (one resume line). The front-task path leaves `hubCapHeld` untouched. Correct.
- `BuildView`, `Hub` nil: `AtHubMaxRuns` stays false and `HubMaxRuns` nil. Correct.
- `BuildView`, `Hub {3,1}` with 1 own run and 2 ready tasks: first is free, second is `AtHubMaxRuns`. This matches `startReady`. Correct.
- `BuildView`, hub `{0,0}`: every unheld task is `AtHubMaxRuns`, which matches `startReady`. Correct.
- `BuildView`, a task in backoff (`NextTry`) or held by its entry: it takes no hub slot, as in `startReady`. Correct.
- `DobbyViewReader.Read`, `HubSlots` fails: the whole view errors and renders `dobby <label>: unreadable`, although `View.HubMaxRuns` has a nil form (finding 5).
- `DobbyLines` / `dobbyTaskWait`: alive with the hub cap set appends the cap to the header. Not alive replaces the header. With only `AtHubMaxRuns` true, the line reads "waits on beam.hub_max_runs N". With `AtHubMaxRuns` true and the cap nil, the line would read "waits on " with no reason, but that combination never occurs because `BuildView` sets both together. Correct.
- `WaitingTask.Ready`: includes `!AtHubMaxRuns`. Correct.
- `readHubSettings`: a load error marks the value unread with a Warn; otherwise the value is `strconv.Itoa(cfg.HubMaxRuns)`. Correct.
- `LoadConfig`: `hub_max_runs: -1` is refused through the existing non-negative loop. Correct.
- `BoardSettingKeys` plus `touchesBoardSetting`: `beam --set hub_max_runs=…` re-renders the board. Correct.

**Findings**

1. MEDIUM, design. `internal/battencli/dobbyreads.go:69-72` (diff 002, the `HubSlots` loop). `HubSlots` counts a batten run whose status state is `done` toward the hub cap, while the run's own dobby frees that slot. Evidence: `drivePasses` drops done runs that have no flight (`internal/dobbyengine/passes.go:218-221`), and `BuildView` drops them unless the driver lock is held (`internal/dobbyengine/view.go:118`). `HubSlots` filters only on `entryEnded` and `runTakesNoSlot`, so a done run under a released entry (`internal/battencli/dobbyreads.go:568`) holds a slot in every other dobby. That contradicts the change description's "under the same slot rule". Fix: skip `status.State == done` in `HubSlots`. The other process cannot see whether the run has a flight, so mirror `BuildView`'s driver-lock rule: a done run takes a slot only while `shedrun.DriverLock` is held.

2. MEDIUM, design. `internal/dobbyengine/doc.go:83` and `internal/dobbyengine/starts.go:166-177`. The stated overshoot bound, "the cap holds to within one start each", is false.
   - Each dobby reads `HubSlots` once per tick and then starts every task up to `MaxRuns - OtherRuns - running` against that snapshot.
   - Another dobby's first pass stays invisible until its status file exists (`internal/battencli/dobbyreads.go:115`).
   - So two idle dobbies with `hub_max_runs: 8` and `max_runs: 8` that tick together can each start 8, which is 16 in flight.
   Fix: state the real bound in the doc and the change description, or narrow the window. One option is to count other dobbies' seeded runs that have no status file yet, so the race shrinks to the spawn-to-seed gap.

3. LOW, design. `internal/battencli/dobbyreads.go` (diff 002 lines 75-78, the `owners.Effective` call in `HubSlots`). One run whose owner does not resolve, through a parent lookup that fails while `Effective` recurses to the parent beam, fails the whole hub count. That stops starts in every dobby and blanks every view. The function's own doc promises that a run whose seed, parent or status does not read is left out with one Warn. Fix: Warn and skip that run, like the other per-run read failures.

4. LOW, design. `internal/dobbyengine/starts.go:168-171` together with `internal/dobbyengine/loop.go:762-770`. A `HubSlots` read error, which is new to beams because a broken prime `beam.yaml` now reaches them, makes `startReady` return. `tick` then returns before `countLandings` and `clearDoneRuns`. Every beam's dobby therefore stops counting landings and clearing done runs while any task is ready, not only stopping its starts. Fix: hold the tick's starts on a failed hub read with one log line per episode, as `holdReadyBeam` does for its read failure, instead of returning an error.

5. LOW, design. `internal/battencli/dobbyreads.go` (diff 002 lines 101-104, `DobbyViewReader.Read`). A failed hub read turns the whole dobby view into `unreadable` even though `ViewInput.Hub` and `View.HubMaxRuns` were built to be nil. A typo in the prime's `beam.yaml`, or finding 3's owner failure, hides every beam's runs and waits from `lym beam status`. Fix: on error, Warn and pass `Hub: nil`.

Tool calls:
1. Read `internal/dobbyengine/loop.go` around the `startReady` call and `boardengine` `Owners.Effective`/`OwnedElsewhere`, to see what a `startReady` error skips and when the owner lookup fails. The manifest lacked both.
2. Read `internal/dobbyengine/loop.go` at the `d.tick` call, to see how a tick error is handled. The manifest lacked the loop's error path.
