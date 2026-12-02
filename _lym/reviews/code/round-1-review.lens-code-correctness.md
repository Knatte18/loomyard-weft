```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes on concrete inputs, including failure paths. I found no defects.

**Per function or branch: the case I ran, and the result**

- **`parkedHoldsNoSlot` (`internal/battencli/dobbyreads.go:210`), not-parked run.** Running run with no park mark: `Judge` gives Running, so the function returns `ParkedHoldsNoSlot`, which is false, and the run is counted. Correct.
- **Same function, `listing.Read` fails.** It returns `(false, err)`. At `HubSlots:196-201`, `free` is false, one Warn is logged and the run is counted, so no slot is freed wrongly. Correct.
- **Same function, record does not decode.** `runread.go:299` swallows `ErrDecode` and leaves `ParkedAt` empty, so the run reads not-parked and is counted. Correct, on the safe side.
- **Same function, parked with a dependency pending.** It returns at line 218 without reading any lock, and `parked && pending` is true, so the run is left out. This matches the dobby's own view, which sets `NoSlot` at `dobbyreads.go:424`. Correct.
- **Same function, parked with nothing pending, no lock dir.** `lockHeld` returns false when the directory is missing (`dobbyreads.go:588`). With both locks free the result is true and the run is left out. Correct.
- **Same function, parked with nothing pending, child driver lock held.** `resuming` is true, so the result is false and the run counts. Correct.
- **Same function, `NamedWorktree` or `lockHeld` fails.** It returns `(false, err)` and the run is counted. Correct.
- **`HubSlots` (`dobbyreads.go:196`), run not on the board.** `entryEnded` filters it out before `Pending(entry)` reads a zero entry. Correct.
- **`ParkedHoldsNoSlot` (`parked.go:48`).** I checked all four combinations of parked, pending and lock held. Only "parked, nothing pending, a lock held" and "not parked" give false. This matches what `slotsTaken` and `awaitingResume` imply, with `inFlight` forced false because an outside reader cannot see it. Correct.
- **`resumeParkedRuns` (`parked.go:149-165`), `HubSlots` seam nil.** No hub check runs, so behaviour is unchanged. Correct.
- **Same function, `HubSlots` returns MaxRuns 2 and OtherRuns 1, two runs ready, local `running` 0.**
  - Awaiting-resume runs are left out of `runsInFlight`.
  - First run: 1 + 0 < 2, so it resumes and `running` becomes 1. The hub is read only once, because `hub` is cached.
  - Second run: 1 + 1 ≥ 2, so `hubCapHolds` breaks the loop.

  Correct, and `TestParkedRuns` pins it.
- **Same function, `HubSlots` fails.** `hubRead.Fail` and `break`; nothing is resumed.
  - The start step re-reads the hub into its own `hub` variable and fails into the same episode, so only one log is written.
  - On success, `Recover` is shared, and the start step's re-read counts the resumed pass in its own `running` (via `flights` in `runsInFlight`).
  - `OtherRuns` excludes this dobby's runs (`parent != geom.Slug`), so nothing is double-counted.

  Correct.
- **Same function, `beam.max_runs` already full.** It breaks before any hub read, so no read is wasted. Correct.
- **`resumeVerdict` (`runintents.go:42`), parked run with a pause intent.**
  - The `Pause` aside clears the intent, and `Park` clears `ParkedAt`.
  - `Derive` then gives Running because `BattenStarted` is set, so the answer is act.
  - `Resume` then clears the intent and lifts the entries, and does not restart the run (`tenderengine/resume.go:130-181`).
  - The committed mark is untouched, so the run reads Parked with reason parked, and the dobby's `resumeParkedRuns` filter at `parked.go:133` takes it.

  Correct.
- **Same function, parked run with only `PauseCovers`, no intent.** `Park` is set aside, so the answer is act. Correct.
- **Same function, parked run with no pause.** `Park` is not set aside, so the run reads Parked and the answer is wait with reason parked. Correct.
- **Same function, run not parked but with an intent.** The `Park` aside does nothing because `ParkedAt` is already empty, so the verdict is the same as before. Correct.
- **Same function, nil `PauseIntent` with `BattenFound` false.** The guard holds and there is no nil dereference. Correct.
- **`clearParkMarkAfterGoto` (`gotoresume.go:66-80`), working record does not decode.** `ReadPlanAhead` goes through `state.ReadJSON`, which wraps `ErrDecode` (`state.go:143`). `errors.Is` matches, so the new way forward is returned. Correct.
- **Same function, working record clean, committed copy does not decode.** `committedPlanAhead` goes through `ParsePlanAhead`, which wraps `ErrDecode` (`dependencyawait.go:33`), and the same branch is taken. Correct.
- **Same function, following the way forward: remove, commit, goto Ahead-Check.**
  - `ReadPlanAhead` finds no record, and `committedPlanAhead` finds nothing at HEAD.
  - So `committed.Parked` is empty and `ClearParkMark` returns nil at `parkmark.go:111`; the goto succeeds.
  - `lym fabric commit` stages the durable `_lym` directory (`weft_verbs.go` Long text), and the record lives under `LoomDurableDirRel`.

  Correct.
- **Same function, a commit failure or a failure of any other kind.** These errors do not wrap `ErrDecode`, so the old way forward is kept. Correct.

**Findings**

None.

**Tool calls**

1. `internal/fabriccli/weft_verbs.go:175-240`: checked that `lym fabric commit` stages the durable `_lym` directory where the record's removal lands. My context did not have the verb's body.
2. A grep for `StatePaused` writers in shed and battencli: checked whether a pause writes a shed-paused state that would strand a parked run after the resume. My context did not have those writers.
3. A grep of the parked test harness and `LoomDurableDirRel`: checked the harness's resume-hold seam and where the record path sits. My context did not have the harness.

I created no throwaway repositories.
