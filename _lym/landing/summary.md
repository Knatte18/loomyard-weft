# Let the dobby file a task from a recurring note each period

A hub can now define upkeep that recurs.
A note whose new `recur` field names `daily`, `weekly` or `monthly` is a recurring note,
and the prime's dobby has the board file one released task from it for each period.
This change adds the support only and makes no note recur.

## Behaviour

- Periods are read in UTC, and a week is an ISO week.
  The task's slug is the note's with the period's key appended, such as `upkeep-2026w51`.
- A note made recurring files for the current period at the dobby's next check.
  A period the dobby was down for gets no task.
- The task takes the note's title, brief, body, labels, recipe, run_settings, profile, account, project
  and `outsider_text` mark.
- A parked or done note files nothing.
  When the board already holds the period's slug, the period is stamped and no task is filed.
- `lym board list` carries `recur`, and `--text` shows it.
- The triage leaves recurring notes out, and the board-tidy stencil tells the agent never to remove one.
- A recurring note's slug is limited so that the longest period key still fits, on writes and on `lym board rename`.
  A Sketch cannot recur.

## Design decisions

- **The task is filed and released in one write.**
  `Board.FileRecurring` judges the note due again under the board lock,
  and stamps the period on the note as `recur_filed` in that same write.
- **Making a note recur is gated, because it releases tasks with no further act.**
  Only the operator or an orch sets `recur`, reopens a done recurring note,
  or changes its period or any field the filed task takes.
  Any session may clear `recur`.
  The intake agent therefore cannot add a recurring note or fold an issue into one.
- **The settlement table gains a `file-recurring` row,** which gives the filing to lym at every autonomy level.

The `beam` and `owner_machine` lines of the `lym board upsert` help move to the `internal/boardcli` package doc
to keep the help within its length cap.

## To check by hand

- A done recurring note must not keep filing (`recurDue` and `checkRecurChanges` in `internal/boardengine/recur.go`).
- A filed task must keep its note's outsider mark (`fileRecurringTask` in `internal/boardengine/recur.go`).
  No test covers this.
- A rename must not take a recurring note past its slug limit (`Store.Rename` in `internal/boardengine/rename.go`).
- No test covers the refusal of a recurring Sketch or the intake agent's refusal of a new note with `recur`.

## Merge danger

**Door:** one-way
**Blast radius:** board
