```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, one case run through each function and branch the diff adds or changes. I ran the cases by hand against the source and ran no tests.

**List (function or branch, case run, result)**

`recurschedule.go`
- `parseRecurAt`:
  - `monday 6:00` weekly, `06:00` daily and `31 06:00` monthly are read. Correct.
  - Empty text, empty period, `24:00`, `32 06:00` and `06:00` under weekly are refused. Correct.
- `recurTime.text`: `monday 6:00` becomes `Monday 06:00`. Correct.
- `recurTime.in`: day 31 in February gives the 28th, and a weekly Friday lands in the right week. Correct.
- `recurPeriodStart`:
  - A Sunday gives the Monday before, and an unknown period gives the zero time. Correct.
  - A day whose midnight a clock change skips gives 23:00 of the day before. **Wrong (F1).**
- `nextRecurPeriodStart`: December to January. Correct.
- `recurKeyStart`: `2026w53`, `20261214`, `202612`, the empty key and `xw1`. Correct.
- `lastRecurPeriodStart`: no key, same period, changed period with and without `recur_filed_at`. Correct.
- `recurClock`: with and without `recur_at`. Correct.
- `recurOwed`:
  - Before, at and after the chosen time, a missed time in the week before, a time set after the filing time passed, and local to UTC and back. Correct.
  - The skipped midnight is wrong through F1.
- `nextRecurFiling`: owed gives now, a set period skips to the next, and an unreadable value gives the zero time. Correct, and the loop always ends.
- `recurrenceOf`:
  - Held, never filed, key-only last filing, and all three periods. Correct.
  - A zero next time. **Wrong (F3).**
- `Board.Recurrence`: a load failure is returned, and an absent slug gives the zero value. Correct.
- `stampRecurSet`: new entry, changed time, cleared time, rename. Correct.
- `checkRecurAt`: a wrong form is refused with the forms. Correct.

`recur.go`
- `recurDue`, `recurHeld`: done, parked, goal not reached, a task. Correct.
- `fileRecurringTask`: not due, note gone, slug taken, missing motif reason, refused upsert (nothing saved), success. Correct.
- `recurringTaskFields`, `checkRecur`, `checkRecurChanges`: correct.
- `recurPeriodKey`: correct, since `recurClock` now does the UTC conversion.

`chore.go`
- `settleChore`:
  - Old type moved, type replaced, only the chore label, recur cleared, Sketch, dossier, task kind, empty vocabulary. Correct.
  - Cleared recur with the chore label and no `recur_type` leaves the label in place. This matters in a replay **(F2)**.
- `choreTaskType`, `choreTaskLabels`, `checkChoreLabel`, `patchedEntry`, `newEntry`: correct, and errors pass through.

Other files
- `Store.Load`, `UpsertTask`, `UpsertTasksBatch`, `MergeTasks`, `checkNotePayload`, `normalizeTask`, `renameSlug`: correct.
- `parseReplayBoard`, `Runs`: correct with an empty vocabulary.
- `changeEntry`: recur set on one side and labels changed on the other merges correctly. Recur cleared against a label change is **wrong (F2)**.
- `notesTypeOrder`, `entryCell`, `runFieldLines`, `viewEntry`, `ListTasksBrief`, `RenderCompact`: correct.
- `outputGetTask`: nil task, held chore, a failing `Recurrence`. Correct.
- hubview `section`, `recurrenceCell`, `detail`: correct.
- `LoadConfig`: a type starting with C is refused, and a listed `chore` is kept. Correct.

**Findings**

**F1. LOW, design, `internal/boardengine/recurschedule.go` `recurPeriodStart` (also `nextRecurPeriodStart`)**
- **Summary:** where daylight saving skips midnight, as in Chile, a daily chore with `recur_at` files nothing that day and rewrites the board at each check.
- **Case:** America/Santiago, 2026-09-06, where 00:00 to 01:00 does not exist. The chore is `daily`, `06:00`, last filed `20260905`.
  1. At 06:00, `time.Date(2026, 9, 6, 0, 0, …)` returns 2026-09-05 23:00.
  2. `at.in` takes that date and gives 5 September 06:00, which is not after now.
  3. `lastRecurPeriodStart` gives 5 September 00:00, so `start.After(last)` holds and `recurOwed` returns the key `20260905` as owed.
  4. `fileRecurringTask` finds that slug taken, stamps the same key and returns `nil, nil`, which is a write. It repeats at every check, once a minute, for the rest of the day. If the 5 September task is no longer on the board, it is filed again.
  5. The task for 6 September is never filed: on the 7th, the step back to the previous day lands on the 5th.
- **Evidence:** `recurschedule.go:96-108`, `170-189`; `recur.go:213-217`; `dobbyengine/recur.go:8`; Go's `time.Date` offset lookup (`time/time.go:1759-1768`); `zdump` for America/Santiago.
- **Fix direction:** compare and step periods as calendar dates, for example at noon or in UTC, and use the location only for the filing time.

**F2. MEDIUM, design, `internal/boardengine/replay.go` `changeEntry` with `chore.go` `settleChore`**
- **Summary:** a local clear of `recur` is refused in replay when origin changed the chore's labels meanwhile, so the chore keeps filing.
- **Case:** base and parent hold labels `[chore]`, `recur` weekly, `recur_type` bug. Origin adds the module label `board`. The commit clears `recur`, so it holds `[bug]`, no `recur` and no `recur_type`.
  1. `labels` changed on both sides, so origin's `[chore, board]` is kept and the change is reported lost.
  2. `recur` and `recur_type` are applied as empty.
  3. `settleChore` sees the chore label with an empty `RecurType`, so it restores nothing.
  4. `checkChoreLabel` refuses the merged entry, and the whole change is dropped.
- **Why it matters:** before this change `recur` merged as a field of its own, so the clear landed. The comment at `replay.go:886` says the second settle covers labels and recur from two sides, but this case is not covered.
- **Evidence:** `replay.go:190`, `236-241`, `869-896`; `chore.go:47-57`, `102-111`; `entrymerge.go` `Change`.
- **Fix direction:** when the merged entry has no `recur`, settle it with the `RecurType` origin or the commit's parent held.

**F3. LOW, design, `internal/boardengine/recurschedule.go` `recurrenceOf`**
- **Summary:** a chore whose stored `recur` or `recur_at` this build cannot read is shown as `next 0001-01-01`.
- **Case:** a stored `recur` of `hourly`, written by a newer build. `nextRecurFiling` returns the zero time, as its doc comment says, and `recurrenceOf` formats it without a check. The listing, README and hub view all print the false date, while `get` leaves out `recur_next`.
- **Evidence:** `recurschedule.go:191-203`, `254-259`.
- **Fix direction:** give the zero time its own wording, such as `next unknown`.

**Tool calls**
1. Go's `time.Date` source, the `labels` merge field, the dobby's clock wiring and `Store{` literals: my context lacked how Go resolves a skipped midnight, and whether the dobby passes local time (it does, `beamcli/dobbydeps.go:441`).
2. `entrymerge.go` and `zdump` for America/Santiago: my context lacked the three-way merge rules and a real zone that skips midnight.

I created no throwaway repository.
