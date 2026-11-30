```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

One finding:

- **LOW**: `internal/dobbyengine/passes.go`, the `d.exitsRead = nil` clear in `drivePasses` and its comment "so a tick that fails before this keeps the exits for the next one" (F3).
  - **Summary:** The exit is now kept, but nothing brings the next tick forward, so after a failed tick the moved-on run usually still waits the full probe interval.
  - **Evidence:** Take a pass that exits and wakes the loop, with `deps.Runs` failing on that tick. `collectExits` has already removed the flight and kept the exit. In `loop`, `woke` is true, so `wait` is `d.probe`. `sleep` then finds no flight for that slug in `awaitWake`. Unless a watch event or another pass exit arrives, the next tick is a full probe interval later. By then `ProbeDue` is true and `planPass` gives the pass whether or not `Advanced` is set. The retained exit only helps when another wake comes first. The comment is accurate, and this is no worse than before the fix.

Everything else held when traced:

- **Kept exits:** no new flight for a slug can be spawned before its kept exit is planned. A failed `drivePasses` returns from `tick` before the resume and start steps, and a held tick spawns nothing. A nil `exitsRead` is safe to read in `triggerFor`, and `collectExits` creates it before writing.
- **`nextWait`:** the parameter and local renames change no behaviour, and the one caller and the test agree.
- **New tests:** each new case in `loop_test.go`, `parked_test.go` and `passes_test.go` failed against its own break in the red-check runs. The wait assertion failed in every row with the one-second floor removed. All the breaks are restored in the code as last shown, and the package gate passed afterwards.
- **F3 has no test:** this is not a finding, since F3 is not a coverage gap.

Further tool calls: none.
