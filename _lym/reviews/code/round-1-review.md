---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runwatch.go:369
    summary: A run's only owed line dropped at watchLineMaxAge keeps its stop as watch.Last, so an orch absence of an hour still hides a standing stop for good, the outage the goal names.
    fix: "In postWatchLines' age-drop branch (runwatch.go:369-372), before `owed, changed = owed[1:], true`, add the same restore the failed-post branch makes: `if len(owed) == 1 { watch.Last, watch.StatusSeen, watch.ChildSeen = line.Before, time.Time{}, time.Time{} }`. Reword the postWatchLines doc line at runwatch.go:361 and the doc.go run-watch bullet (doc.go:550-551) to say a run's newest line dropped, whether for age or after its failed posts, restores the reading before it. In _lym/landing/summary.md drop the design-decision bullet that says a line dropped after an hour of awake time still leaves its reading in place, and say instead that both drops restore it. In TestRunWatch's row ALineOwedAnHourAwakeIsDropped (runwatch_test.go:704-713), add one `w.tick()` after the existing last tick, set `want: []string{blocked}`, and rename the row to say the stop is owed again after the drop. Unverified: that the extended row fails without the restore; by reading, without it watch.Last keeps the blocked reading, which compares equal on the added tick, so no line is owed."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-correctness
    location: internal/dobbyengine/runwatch_test.go:683
    summary: The run-watch regression row drops only a first reading (Before nil), so the common case of a stop after a running reading, which relies on clearing StatusSeen and ChildSeen, has no test.
    fix: "In TestRunWatch's row AFailingPostWaitsAProbeIntervalAndAStopDroppedAfterThreeFailuresIsOwedAgain (runwatch_test.go:683-702), add `w.tick()` as the first statement of act, before `w.postErr = errors.New(\"creel down\")`, so the stop's line carries the running reading as Before. That first tick reads the running child, owes nothing at stops level and posts nothing, so the postCalls counts and `want: []string{blocked}` stay as they are. Unverified by a run: that the row then fails once `watch.StatusSeen, watch.ChildSeen` are no longer cleared at runwatch.go:385; by reading, without the clearing the tick after the drop takes the child part from the restored running reading and owes no line."
---

The diff makes all three fixes the board entry asks for.
The tidy step's error is logged once per episode and holds no later step.
The owned-elsewhere landing notice is an open step, posted once per episode.
A run-watch line dropped after its failed posts restores the reading before it.
Docs, comments, commit trailers and the study's preamble and index entry agree with the code.
The two findings below are MEDIUM, so the verdict is APPROVED.

### [MEDIUM] An age-dropped run-watch line still hides its stop

**Location:** `internal/dobbyengine/runwatch.go:369`

**Issue:** The board entry's fix reads "restore the previous reading as `watch.Last` when a line is dropped", and the symptom it names is "A creel or orch outage of three probe intervals hides a halted run from the orch".
While no orch strand is recorded, `Post` answers posted false with no error (`runwatch.go:37`, `:391-392`), so the post counts no attempt and never reaches the three-failure drop.
Such a line is dropped instead at `watchLineMaxAge` (`runwatch.go:369-372`), which leaves `watch.Last` at the stop.
Every later reading of that stop compares equal and is never owed again: the fault the entry describes, reached through the orch-outage path it names.
The change description declares the choice as a design decision of its own (`_lym/landing/summary.md:40`), but no ruling or added entry narrows the fix to failed posts.

### [MEDIUM] The regression row covers only a dropped first reading

**Location:** `internal/dobbyengine/runwatch_test.go:683`

**Issue:** The row's first tick already reads the blocked child, so the dropped line's `Before` is nil.
After the restore, `readWatchedRun` sees no last reading and reads the child whatever the status times (`runwatch.go:236`).
In production a watched run almost always ran before it stopped, so `Before` holds a running reading.
Its child part then predates the stop, and only clearing `StatusSeen` and `ChildSeen` (`runwatch.go:385`) makes the next tick read the child and see the stop.
No test would catch the removal of that clearing.
The fix is a behaviour the diff adds to repair a bug, so the rubric's test-economy bullet allows this at MEDIUM.

## Rejected

- A beam left stuck by a binary from before the fix stays stuck (code-correctness, LOW): its record holds an empty closed `LandState` that cannot be told apart from an asked landing, and the board entry asks for no migration of earlier records.

## Focus

Each focus entry was driven:

- **Drop and next tick, entry 1:** after a drop, the next tick owes the stop again for a nil `Before` and for a dead-driver line.
  `WaitDied` is compared and `ChildError` is not, so the told reason makes no difference.
  `StatusSeen` and `ChildSeen` are the only other memory `watchRun` changes beside `Last`, and both are cleared.
  The test gap is F2.
- **The `len(owed) == 1` condition, entry 2:** with several lines queued, an older line's drop restores nothing, since `Last` belongs to the newest line.
  No posted line is owed twice.
  A stop superseded by a newer owed line is lost by design, since the newer line carries the run's current state.
  The age drop is F1.
- **`landBeam` transitions, entry 3:** these were walked through refused, review wait, parent owned elsewhere, closed, a reading that does not pass, and a restart through `parent_elsewhere`.
  Each notice is posted once per episode, as the comments say.
  `LandState` has no reader outside `land.go`.
- **Tidy failures, entry 4:** every error path of the tidy step retries on the next tick.
  The deadline path stops the strand again on each retry, as it did before.
  A notice that went out before a failed record write is posted again, also as before.
  No later step of the tick relies on the tidy step.
- **Comment and commit claims, entry 5:** they match the code, except where F1 applies.
- **Tests, entry 6:** each new or changed test fails without its fix.
  The rewritten run-watch row still checks the probe-interval wait and the drop after three posts.
