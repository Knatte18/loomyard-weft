# Give recurring notes their own type, chore, with a chosen filing time

A note with `recur` kept the type label it was filed with, so it took that type's handle letter and stood in its group.
It looked like an idea nobody had triaged, though the board files a released task from it each period.
Such a note is now of the built-in type `chore`, and can name when in the period it files.

## What changes

- **Type.** `chore` is built in, with handle letter C.
  A note given `recur` becomes a chore, and its former type label moves to `recur_type`, which the tasks it files carry.
  Clearing `recur` gives the note its former type back.
- **Existing notes.** A note with `recur` under another type becomes a chore when the board loads, with no hand edit.
  It keeps its slug, body, `recur` and `recur_filed`, so the move files no extra task.
- **Listings.** Chores form their own group, last among the notes, in `lym board list --text`, the README and the hub view.
  Each line gives the period, any chosen time, the last filing and the next, such as
  `weekly on Monday 06:00, last 2026-12-26, next 2026-12-28 06:00`.
  `lym board get` returns `recur_text` and `recur_next`.
- **Filed tasks.** A filed task names its chore in a `chore` field.
- **Filing time.** The new `recur_at` field takes `06:00` for daily, `Monday 06:00` for weekly and `15 06:00` for monthly.
  A day the month lacks means its last day.
  Who may set it is the same as for `recur`.

## Design decisions

- With `recur_at`, the time and the period are local to the machine whose dobby files.
  Without it, the period is read in UTC and filed at its first check, as before.
- A chosen time that passed while the dobby was down is made up once.
  A time from before `recur_at` was set files nothing, and neither does a period that already has its task.
- A note filed before this change has no stored filing date, so its line names the period key as the last filing.
- An issue import drops the `chore` label, since an import sets no `recur`,
  and a raddle run's parts are not offered the type.
- A hub whose own type label takes the letter C is refused when the config loads, as for the other built-in types.
- A lym without this change refuses a change to a chore and files none of its tasks,
  so update every machine of the hub together.

## To check by hand

- A replayed clear of `recur`, where the other side changed the chore's labels or period,
  in `replayRun.changeEntry` in `internal/boardengine/replay.go`.
  After a label change the note gets its former type back and stops filing;
  after a period change it stays a chore with the new period and keeps its `recur_type`.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was not run, though its file-length list changed.
  Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** one-way
**Blast radius:** board
