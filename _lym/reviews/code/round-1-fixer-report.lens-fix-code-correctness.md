```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix change set for code correctness.

**LOW: `triageFilerWaitExample` way forward (`internal/dobbyengine/reinterpret.go`: `FlagTriageFilerWait`, `FlagTriageFilerWaitEntries`, `FlagProfileTriageFilerWait`).** Each line says "to shorten the wait, … `triage_batch_min=30`" without reading the place's current value, so it lengthens the wait where that value is already below 30.
- Concrete case: an entry with `run_settings.beam` `{triage_cadence: immediate, triage_batch_min: 10}` gets an upsert payload that overwrites 10 with 30. `flagNoteTriageEntries` sets the key unconditionally.
- A hub file with `triage_batch_min: 5` and `immediate` gets the same advice.
- `TestFlagTriageFilerWait` has no place with a smaller value, so it does not see this.

Otherwise I found no defect:
- The refactored `FlagTriageBatchCap`, `FlagTriageBatchCapEntries` and `FlagProfileTriageBatchCap` build the same lines as before.
- The F4/F8 branch in `triageStep` and the F7 map semantics hold for the inputs I traced, including done, unread and non-task filers.

Tool calls (2 of 6), neither of which changed the findings:
- grep for `Prune` and the callers of `filingRunsInFlight`, to check whether a landed task can leave the board before its notes are listed; my context did not show the board's prune path or the caller set.
- read `internal/landingshed/finalize_queue.go` and `Store.Prune` in `internal/boardengine/store.go`, for the same question; neither was in my context.

I created no throwaway repository.
