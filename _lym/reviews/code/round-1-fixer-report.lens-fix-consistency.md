```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens, checking that the change set agrees with its surroundings.

1. **LOW.** `internal/dobbyengine/parked.go`, `resumeParkedRuns` doc. The two inserted sentences strand the following "So".
   - The doc now reads "A spawn that fails does neither and counts as a failing pass of the run. So with more runs ready than free slots, only as many as are free resume…".
   - "So" followed from "takes a slot under beam.max_runs before the next run is weighed". It now appears to follow from the failed-spawn sentence.

2. **LOW.** `internal/dobbyengine/doc.go`, "The parked runs". The F11 rule reached the function doc but not its twin in the package doc.
   - The package doc still says "Each resume spawns the run's pass through Deps.ResumePass and takes a slot before the next is weighed", and "RunState.Park counts the resumes".
   - Neither says that a failed spawn takes no slot, is not counted toward the cap, and is a failing pass. `parked.go` now states that.

3. **LOW.** `internal/dobbyengine/starts.go`, the `slotsTaken` doc (about line 367). F13 widened `NoSlot` in `passes.go` and `startReady` but left this third statement of the slot count.
   - It still says "A run takes none when the record marks it owned elsewhere or it is a pawl run without its landing hold".
   - Its body tests `!run.NoSlot`, which also covers a parked run with a dependency pending.

4. **LOW.** `internal/pairteardown/parkmark.go`, file header. F12 added `judgedParked` to this file, and the header was not updated.
   - The header still says "reads and clears a run's park mark".
   - The file now also judges whether the run is parked, reading the whole run through `ReadRun` and `runfsm.Judge`.

Tool calls (1 of 6):
- One grep for "parked", "NoSlot" and the park mark across `beamcli`, `dobbyengine`, `battencli`, the glossary and `_lym/landing/summary.md`: my context lacked those twin sites, or showed only slices of them.
