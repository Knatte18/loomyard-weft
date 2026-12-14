```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, ran one concrete case through each, and judged the result.

**Functions and branches traced:**
- `recurPeriodKey`:
  - Daily on 2026-12-14 gives `20261214`. Correct.
  - Weekly on 2026-12-28 gives `2026w53`, and on 2027-01-04 gives `2027w01`, using the ISO year. Correct.
  - Monthly gives `202612`. Correct.
  - An unknown period gives `""`. Correct.
- `recurSuffixLength`: the zero time's daily key `00010101` has 8 characters, so the suffix is 9 and the slug limit is 32−9=23. The longest key, `YYYYMMDD`, fits. Correct.
- `checkRecur`:
  - Empty recur passes. Correct.
  - Recur on a task is refused. Correct.
  - `hourly` is refused. Correct.
  - A 23-character slug passes and a 24-character slug is refused. Correct.
  - It only runs inside `validateWrite`. `Store.Rename` never calls `validateWrite`, so a rename skips the check. **Not correct** (F1).
- `recurDue`:
  - A note never stamped, in a known period, with no park, is due. Correct.
  - An already-stamped period is not due. Correct.
  - A parked note, or a note whose project is parked, is not due. Correct.
  - A note with status `done` is still due. **Not correct** (F2).
- `FileRecurring`:
  - An empty board returns `nil, nil`, since `errors.Join()` of nothing is nil. Correct.
  - When one note's write fails, the other notes still run and the errors are joined. Correct.
  - A `ListTasksFull` failure is returned. Correct.
- `fileRecurringTask`:
  - A note removed since the outer read: `noWrite`. Correct.
  - A note no longer due under the lock: `noWrite`. Correct.
  - A taken slug: the note is stamped, nothing is filed, and `""` is returned. Correct.
  - An `UpsertTask` failure: the in-memory stamp is dropped because the error is returned before the save. Correct.
  - A filed task that a later check in the critical section refuses (slug length, Sketch label) leaves the note owed. It is retried every minute and never succeeds (F1, F3).
- `recurringTaskFields`:
  - `run_settings` and labels are deep-cloned, and empty strings are left out. Correct.
  - Labels are copied as they stand, including the sketch type label (F3).
- `normalizeTask`: clearing `recur` also clears `recur_filed`. Correct.
- Replay rows: `recur` and `recur_filed` merge as independent fields. If one side clears `recur` while the other side stamps, the merge holds `recur=""` with `recur_filed` still set. That is harmless, because the next write normalizes it away. Correct enough.
- `releasedFiling` in the critical section: the filed slug skips the draft rule, and `stampReleases` stamps `Released` because the entry did not exist before. Correct.
- Upsert payload: `recur_filed` is refused by `validateUpsertFields`. `recur: ""` clears the field through `ApplyPatch`'s JSON overlay. Correct.
- `ListTasksBrief` and `RenderCompact` carry `Recur` through. Correct.
- `daemon.fileRecurring`:
  - A nil seam returns nil. Correct.
  - Calls at t, t+59s and t+60s produce two calls. Correct.
  - On an error, `lastRecurCheck` is already set, so the retry comes a minute later. Correct.
  - If the clock steps back, `now.Sub` is negative and filing waits until the gap passes. Minor and not filed.
- Tick placement: the filing is skipped on any tick where `drivePasses`, `tearDownLeftovers`, `settleParkedRuns` or `resumeParkedRuns` returns early. This matches the doc's "a tick that schedules". Correct.
- `hubFileRecurring`: an `OpenHub` error is returned and logged once per episode. Correct.
- `triageNotes`: notes with `Recur != ""` are skipped. Correct.

**Findings:**

**F1 — MEDIUM, design.** Location: `internal/boardengine/rename.go:80-99` and `internal/boardengine/recur.go:51-68`.
A recurring note can be renamed to a slug longer than 23 characters. After that, every filing is refused, every minute, indefinitely.
- `Store.Rename` checks only `validateSlugLength(to)` against 32 and never calls `validateWrite`, so `checkRecur`'s 23-character limit is never applied.
- Example: a 30-character note name plus `-20261214` makes a 39-character slug. `fileRecurringTask` then calls `store.UpsertTask`, `NewTask` calls `ValidateEntrySlug`, and that refuses the slug.
- The note stays owed and the refusal is logged once per episode. No task is ever filed.
- `checkRecur`'s own way forward sends the user to `lym board rename`, which is the path that skips the check.

**F2 — MEDIUM, design.** Location: `internal/boardengine/recur.go:73-85` (`recurDue`).
A recurring note marked done keeps filing a released task every period.
- `recurDue` checks the kind, the period and the park, but never `isDone(note)`. A note does carry a done status: `triageNotes` already skips `IsDoneStatus` notes (`internal/beamcli/dobbytriage.go:81`).
- So a recurring note marked done keeps producing released tasks until a prune removes it, even though done means its work is finished.

**F3 — LOW, design.** Location: `internal/boardengine/recur.go:150-163` (`recurringTaskFields`) and `labels.go:72-79` (`checkSketchLabel`).
A recurring Sketch note is accepted, but it can never file.
- The filed task copies the note's sketch type label without the raddle recipe.
- `checkSketchLabel(task, prior=nil)` refuses a new task carrying that label unless its recipe is raddle. The write therefore fails every minute and no task is filed.
- `checkRecur` accepts the note, so the failure only shows up as a dobby log episode.

**Tool calls:**
1. `rename.go` lines 80–140 and `task.go` lines 560–691: the manifest held neither the rest of `Store.Rename` nor `NewTask`/`ApplyPatch`, which I needed to see whether rename and decoding run `checkRecur` and the slug checks.
2. `store.go` lines 336–402 and `Store.MergeTasks`'s write path: the manifest held only the head of `validateWrite`, not the label and kind rules that a filed task meets.
3. `validateLabels`, `checkSketchLabel` and `IsSketch`: these give the label rules a filed task carrying a note's labels must pass; the manifest did not hold them.

I created no throwaway repositories.
