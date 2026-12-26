# Take a goal project's setup steps before its first task

`goal-setup-step-first` · Task · bug, dobby, board · draft

## Operator decision (2026-12-26)

A step a goal interview finds must be done before the building starts stands inside the project, and the first task waits on it.
The beam's orch sees it there and asks the orch above for what only the prime may do.
The step must not lie waiting for the autonomy module to come round to it: nothing else can start meanwhile.

## What was seen

In the first goal project, Snake in the sandbox hub `lyt`, the interview found that the hub's gate must also run the tests under `snake/`.
That gate config is hub-wide and is written from the prime only.
The interview asked the prime's orch by mail, which filed the note `snake-gate-tier0` outside the project, with a triage skip.
Nothing starts on such a note, and nothing holds the project's first task back until the step is done.

Inside the project it would have waited too, by the code of `internal/dobbyengine/triage.go`:

- `advanceTriage` puts every covered note that stands at a dobby's first triage in the held set, which no triage line lists.
  A goal project's beam gets its dobby at `lym beam start-goal`, after the interview filed its notes, so each of them is held.
- `sweepCandidates` takes such a note only once `beam.triage_wait_h` has passed since its creation, 24 hours as shipped.
  A project's whole budget may be shorter.

## What to change

- The goal interview's instruction and the goal policy say how such a step is filed:
  a note in the project, marked `goal_need` `needed`, that says what to do, who may do it and how to check it.
  Each task the project starts with waits on it through `depends_on`.
- When a goal project's beam starts, its orch is told of these steps at once, by a mail that names them, with no wait for triage.
  The orch takes each step itself, or asks the orch above where only the prime may do it, and closes the note once its check passes.
- The first triage of a goal project's beam lists the notes that stood there before the beam as fresh, in place of holding them.
  The held set stays as it is for every other worktree.
- A setup step the interview files is never made a task by triage when only an orch may take it.

Use the marks and mails that exist where they serve, and add no new entry kind.

## Check

A test drives a dobby's first tick over a goal project that holds such a note and a task that waits on it:
the orch is told of the note on that tick, the task does not start before the note is closed, and starts after.
Another shows that the notes standing at the first triage of a worktree with no approved goal are still held.
