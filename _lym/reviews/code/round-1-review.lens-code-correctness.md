```yaml
lens: code-correctness
outcome: reported
```

Task: lens code-correctness. I ran the cases below from the context I hold and used no tool calls.

**Per function or branch: case run, verdict**
- `stopclass.Decide`, `ReadStampedLevel`, `RenderActions`: each level read and unread, stamps `""`, `on` and `maybe`, and a missing key name. Correct.
- `checkTaskSetting` for autonomy: `off`, bool `true`, text `"true"`, `unattended`, int `1`. Each is accepted, refused with the new level named, or refused generically. Correct.
- `checkTaskSetting` for the triage keys: batch_min 0 and `"30"`, count -1 and 2.5, types `" , "`. `wholeNumber` and `checkTriageValue` refuse or accept correctly.
- `renamedText`, `RenameWorktreeValues`, `RenameRunSettingsValues`, `carryAutonomyRenames`, `ReinterpretAutonomyLevels`, `ReinterpretProfileAutonomyLevels`: bool, text and other-type values. Correct; the carry ordering after the `unattended` carry holds.
- `acceptHeld`, `circlingVerb` and `finalizeCirclingVerb`: levels off, halts and full, and unread. Held only at full and unread, and the `%[1]s` and `%[2]s` format arguments line up. Correct.
- `RuleBudget`: a level at off, halts or full against the budget-accept row. Correct. Every level reaching `Decide` is a valid one, so its panic on an unknown level is not reachable.
- `sheddriver` `autonomy()`, `level()`, `acceptHeld()`: unread gives off for the halt count and held for the accept row. Correct. At an unread level the stop is classed operator-step but stamped `settle: orch`, as the added test pins.
- `ApplyAutonomy` in loomengine and driftengine, and `autonomySettingLookup`: at off the verdict is `setting`, so layered values are kept; at halts and full the keys are forced. Correct.
- `nextAutonomy`: an unknown level gives `Index` -1 and steps to off. Correct.
- boardengine `intakeText`: value `on` is guarded by `slices.Contains` before `Decide`. Correct.
- `ReadState` alias: the tick level is mapped; an unknown stamp and a nil `LastTick` are safe. Correct.
- `intakeStep`: level read error, no conclusion, conclusion at halts. An owed line is lost on a `LoadConfig` or level error, as in the old code. Correct.
- `triageLineGoes`: empty fresh set, immediate, batch past its minutes, count threshold, owed. Correct.
- `recordedTick`: unread chain with and without a previous tick. Correct per D8.
- `postTriage`: failed post at one level, orch down, owed flag, healthy episode reset. The failed level stays fresh, the owed flag stays, and a retry lists it. Correct.
- `triageStep` and `runTriage`: slice mutation by `DeleteFunc`, a failed `Level` read, an adopt hold. Correct.
- `triageNotes` and `hubTriageDeps`: unread chain, parked note, beam orch down. Correct.
- `advanceTriage`: three branches have defects, listed below.

**Findings**

1. LOW, design, `internal/dobbyengine/triage.go` `advanceTriage` (the `slices.Contains(memory.Seen, …)` skip). D8 says a pre-change record counts as no triage yet and the first tick holds every covered note.
   - What happens: the record keeps `seen` and `due_listed`, and the loop skips notes in `Seen` before the `first` check. A covered note the old prime dobby listed is therefore not held.
   - Consequence: it reappears in later lines as due at `triage_wait_h`.
   - Evidence: `triage.go` lines 237-240 of the diff; `oldTriageRecord` in `intake_test.go` seeds only `"gone"`, a note no longer on the board, so no test covers this.

2. LOW, design, `internal/dobbyengine/triage.go` `advanceTriage` with `recordedTick`. D8 holds, at the first triage, every covered note.
   - What happens: a pre-existing note whose chain does not read on the first tick is not covered, so it is not held. It enters neither `Covered` nor `Read`, and the next tick treats it as never read, hence fresh.
   - Consequence: it gets listed as new.
   - Evidence: `recordedTick` and `first` in `triage.go`.

3. LOW, design, `internal/dobbyengine/triage.go` `postTriage` (the `due` loop). D8's probe rule applies to a listed note, one a posted line already listed.
   - What happens: `due` is built from every covered, unheld note, including fresh unseen ones.
   - Consequence: on a probe tick a fresh batch note whose `triage_batch_min` exceeds `triage_wait_h` posts a line early. The line lists it as new and due.
   - Evidence: `postTriage` lines 371-384 and the `probeDue && len(due) > 0` gate in the diff.

Tool calls: none; no throwaway repositories created.
