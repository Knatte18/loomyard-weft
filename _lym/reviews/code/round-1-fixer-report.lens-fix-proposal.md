```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1, F2, F3, F4, F5, F6, F7, F8).

No findings.

What I tried against each proposal:
- **F1 (`RowExits`).**
  - A halt, a driver failure or a same-row goto adds only Stuck or Goto entries, so `RowExits` is unchanged and the note stays open.
  - A Done, reroute or skipped entry, or a goto or bounce to another row, still closes the note, either by `RowExits` or by a different `Row`.
  - A run that resumes and later finishes its row adds a Done entry, so the note closes.
  - The `history_len` to `row_exits` rename leaves an old persisted record decoding with `RowExits` 0. The `steps` record key is new in this change, so I don't count that as a finding.
  - The red-check in the transcript shows the new blocked-state assertion failing against a broken `runMovedOn`.
- **F3.**
  - Returning the error from `takeUpStep` before `startHandOn` leaves the verdict file in place, so the next tick reads it again.
  - The retry calls `stopAnswerer` a second time. That only logs a warning on failure, so it is harmless.
- **F6.**
  - `closed` is false only when `userNoteStands` reads no note, and the dropped-step event uses the same why as the closed one, which still holds.
  - The one `closeUserNote` caller is updated.
- **F8.**
  - Stripping every backtick keeps the one code span in the note body well-formed.
  - The stripped step is also what `askedStep.Step` stores, which is consistent with the body.
- **F2, F4, F5, F7.**
  - These are wording and rename changes.
  - The `OperatorStepNote` rename affects only the parameter name, so its callers are unaffected.
  - I found no sibling the proposals contradict.

Tool calls: none. The context already held every file and the review.

Throwaway repositories created: none.
