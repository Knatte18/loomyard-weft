---
round: 2
focus:
  - "Who may set or change a note's `recur` field: follow every write path into the board (upsert, intake add in `internal/boardengine/intakeguard.go`, replay or merge, rename) through `boardCriticalSectionRollingBack` in `internal/boardengine/board.go` and `checkRecur` in `internal/boardengine/recur.go`, and settle whether a run agent or the intake strand can cause a released task to be filed with no operator or orch act."
  - "The recurring filing in `internal/dobbyengine/recur.go#fileRecurring` creates and releases a task unattended: settle whether it asks `stopclass.Decide` for a settlement-table row in `internal/stopclass/actions.go` as `PATTERN-autonomy-table` requires, what each autonomy level and an unread level do, and whether `stopclass.RenderActions` and `beamcli`'s table renderer show the row correctly."
  - "Which state of a source note reaches the filed task, in `internal/boardengine/recur.go` (`recurringTaskFields`, `fileRecurringTask`): settle whether the outsider-text mark and every other guard-relevant field carries over, including when the board write is replayed."
  - "Which notes are due, and which due notes can never file: check `recurDue` and `checkRecur` in `internal/boardengine/recur.go` against done status, park, sketch type label, and slug length after `Store.Rename` in `internal/boardengine/rename.go`, and settle whether any accepted note files when it should not or is retried every minute forever."
  - "Docs against behaviour: the triage descriptions in `internal/beamcli/doc.go` and `internal/dobbyengine/doc.go`, and the Recurring notes section of `internal/boardengine/doc.go`, against what `triageNotes` in `dobbytriage.go` skips and what the recurring write path refuses and copies."
---

The round turns on authority over unattended filing and on how note state is handled when a task is filed.
