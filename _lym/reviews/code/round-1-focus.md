---
round: 1
focus:
  - "In `readBatchWaits` (internal/reportengine/timingwaits.go), do the wait boundaries match how the implementer state file is committed and rewritten? Settle what closes a wait when the next commit still holds a waiting batch, does not decode, or deletes the file, and when the tip lacks the file but earlier commits held it."
  - "Check the history walk's inputs against how the records are written: whether the anchor-relative `StateRel` paths match the tree paths read at a run tag and at a live branch tip, whether the `Since` seed-stamp bound with `FirstParent` and `PathPrefix` can drop or admit commits wrongly, and what a missing or unparsed `startedAt` or a state file inherited from the parent does."
  - "Check that every consumer of run waits gets the new `batch_waiting` kind, for both run-selection paths in timing.go: crediting order against other kinds, netting against active time, attempt and bucket figures, medians, markdown output, and an open wait in a run in flight or already finished."
  - "Does the phase split cover every row the recipes can record after the implementer row, including row families, Drift rows and legacy names in the tapestry and jacquard tables, while leaving the darn and hardener tables unchanged? Settle also whether every consumer of the phase list handles `describe`."
  - "Do the repository's own rules and the docs it names for this kind of change hold in the diff: the new imports allowed in reportengine's seam test, any other docs or specs describing `lym report timing` phases or wait kinds, and the changed doc comments and change description against the code?"
---
Seed focus from the decision record's goal and the committed diff.
