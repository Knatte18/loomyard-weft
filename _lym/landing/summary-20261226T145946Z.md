# Make recurring notes chores, with a chosen filing time

A note that files a task each day, week or month stood among the ordinary bug and enhancement notes,
and nothing showed when it last filed or would file next.
Such a note is now a `chore`: a built-in note type with handle letter C, beside `user` and `dossier`.
Its filing time can also be chosen.

## What changes

- **Type.** A note with `recur` is always a chore, and a chore always has a `recur`.
  Setting `recur` turns a note into a chore, and clearing it gives the note its former type back.
  A hub whose own type label begins with C is refused when its config loads, as for the other built-in types.
- **Existing notes.** A stored note with `recur` under another type reads as a chore and is saved as one at the next write.
  It keeps its slug, body, `recur` and `recur_filed`, so the move files no extra task. Its handle changes to a C one.
- **Filing time.** The new upsert key `recur_at` takes `06:00` for daily, `Monday 06:00` for weekly and `15 06:00` for monthly.
  A day the month lacks is its last day.
  Time and period are read in the local time of the machine that files.
  A chore without `recur_at` files at the first check of each UTC period, as before.
- **Display.** Chores stand last among the notes in `lym board list --text`, the README and the hub view.
  Each shows a line such as `weekly on Monday 06:00, last 2026-12-26, next 2026-12-28 06:00`.
  `lym board get` returns that line as `recur_text` and the next filing as `recur_next`.
- **Filed tasks.** Each names its chore in a new `chore` field, which a rename of the chore follows.

## Design decisions

- The note's former type is stored as `recur_type`, and the filed tasks carry it.
  The rules that depend on a task's type, such as the one asking a bug on the `motif` recipe for a reason, so apply as before.
- A period files one task at most.
  After a change of period, day or time, the next filing is the chosen time in the next period that has no task yet.
- Of the filing times that passed while nothing checked, only the latest is made up.
  `recur_set` records when the time was chosen, so a time from before that files nothing.
- `recur_filed_at` stores the date of a filing.
  A chore whose last task predates that field shows the period's key instead, such as `last 2026w51`, until it files again.
- A done, parked or goal-waiting chore shows why it has no next filing.
- Only the operator or an orch may set `recur_at`, as with `recur`.
- The replay of a local board commit reads all its sides under the new rule, so an old and a new form of the same note merge.

Some helpers moved unchanged out of `render.go` and `store.go` into `runlines.go`, `labels.go` and `brieftask.go`.
Both files are now under the file length cap, and their exceptions are gone.

## Tests

The recurrence tests in `internal/boardengine/recur_test.go` now run as one table of dated steps.
It covers the UTC periods, chosen times, downtime, changed times, short months and a note stored under its old type.
Existing tables for config, replay, the board view, the hub view and the command line got rows or assertions.

The changed packages build and pass `go vet`, but none of these tests has been run yet.
Nobody has looked at the Chores section in a browser, in the hub view or on the board page.

An older binary does not know the type: it refuses a change to a chore and files none of its tasks.
Update every machine of a hub together.

## Merge danger

**Door:** one-way
**Blast radius:** board
