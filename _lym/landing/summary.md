# Let the prime's dobby file a task from each recurring note once a period

A note can now carry a period, and the prime's dobby files one released task from it each period, such as a weekly upkeep task.
Until now every recurring piece of work was filed by hand each time.
This adds the support only; no recurring note is filed with it.

## What changes

- **`boardengine`:** a note takes a new `recur` field naming `daily`, `weekly` or `monthly`.
  `Board.FileRecurring(now)` files, for each recurring note, the task it owes the period that holds at `now`, read in UTC with ISO weeks.
  The task's slug is the note's with the period's key appended (`-20261214`, `-2026w51`, `-202612`),
  and it carries the note's title, brief, body, labels, recipe, run_settings, profile, account and project.
  One write files and releases the task and stamps the period's key on the note as `recur_filed`, an output-only field.
  A write refuses `recur` on any entry but a note, an unknown period, and a note slug longer than 23 characters,
  which leaves room for the longest key within the 32-character slug limit.
  Promoting a recurring note is refused the same way, so the recurrence is never dropped silently.
- **`dobbyengine`:** a new `Deps.FileRecurring` seam runs right before the start step on each tick that schedules,
  at most once a minute, and logs one line per task filed.
  A failure is logged once per episode and holds no other step.
- **`beamcli`:** the hub wiring gives that seam to the prime's dobby alone,
  and the triage note listing leaves out recurring notes, since their work is the tasks they file.
- **`boardcli`:** `upsert` takes `recur`, and `list` carries it, `--text` showing `recurs <period>`.
- The board-tidy stencil tells the agent never to remove a recurring note.

## Design decisions

- **The schedule lives on a board note, not in config.** A note is where a body is written and reviewed,
  and the parked field already gives the operator a pause: a note under a park, its own or its project's, files nothing.
- **Calendar periods in UTC.** Each period has one key, so the slug is fixed per period and every machine agrees on it.
- **The period stamp is written in the same write as the task.** The check runs again under the write lock,
  so a restarted dobby, a second call in one period or an owner moving to another machine never files a period twice.
  If the period's slug is already on the board, the note is stamped and nothing else is written.
- **No backfill.** A period in which the dobby never ran gets no task; the next call files the current period only.
- **The filed task is released at once.** Defining the recurring note is the decision to run it each period;
  a recurring note still files at every autonomy level.
- **One write per note.** A note whose write is refused, for example over a label the vocabulary no longer holds,
  stays owed and does not block the other notes.
- `raddleFiled`, the critical-section result that releases the tasks a write files, is renamed `releasedFiling`,
  since the recurring filing returns it too.
- `boardengine/store.go`, `beamcli/dobbydeps.go` and `boardcli/cli.go` stay within their file-length ratchet entries:
  the done-status helpers moved from `store.go` to `task.go`, and `store.go`'s entry drops to 1148.

## Tests

- `TestFileRecurringFilesOneReleasedTaskPerPeriod` covers each period, a second call within the same period
  and the next period, the weekly row crossing the year end from `2026w53` to `2027w01`.
  It checks the task's fields, its released status and the note's stamp.
- `TestFileRecurringPassesOverAParkedNoteAndATakenSlug` covers the park and a period slug already on the board.
- `TestRecurRuleRefusesWrites` covers each write the rule refuses, the slug length at and past its limit, and the payload refusal of `recur_filed`.
- `TestFileRecurringFilesAtMostOncePerInterval` covers the dobby step's once-a-minute bound and its log lines.

## Merge danger

**Door:** one-way
**Blast radius:** board
