# Prime dobby: timed issue intake under full autonomy, bug-note triage

The intake agent could only be started by hand with `lym board intake start`, and nothing concluded it or reported its outcome.
This change gives the prime's dobby three jobs around it.

- **Conclusion, at every level.**
  On each tick the prime's dobby checks the intake record.
  Once the report ends with `done`, the strand has ended or the deadline has passed, it posts one `[dobby intake]` line to the nearest live orch.
  The line names the notes filed, the entries folded into, the issues closed and each failed line.
  The dobby then clears the record and stops the strand.
  It concludes an agent the verb started as well as one it started itself.
  The line goes out before the record clears, so a post that fails is retried on the next tick.
- **Intake on a timer, under full autonomy.**
  While the prime's `beam.autonomy` is `full`, the dobby lists the hub repository's open issues that no entry records.
  It does this once per `beam.intake_interval_min` (default 60, at least 5).
  It starts the agent over the trusted issues alone: those written wholly by the hub's own token.
  No listing goes while a record stands.
  An issue the agent reported failed stays out until a listing no longer shows it open.
- **Bug-note triage, under full autonomy.**
  A bug note is an open note labelled `bug` that is not a Sketch-kind entry and not marked `outsider_text`, and whose autonomy chain resolves to `full`.
  The dobby posts one `[dobby triage]` line stamped `autonomy: full` that lists those notes with handle, slug, module labels and age, each marked new or due.
  It posts after a conclusion, or after a listing that started no agent, while some note is unseen.
  It also posts on a probe tick once a note has waited `beam.triage_wait_h` (default 24, at least 1) and no line has yet listed it due.
  A note is recorded as seen, or as listed due, only after the post succeeds.

The triage never lists a note that full autonomy cannot vouch for.
Such notes go into a held set kept in the dobby's state record:

- every bug note present at the first triage;
- a note filed while the prime sat below full;
- a note filed while the dobby was down long enough to miss ticks;
- a note filed before the last tick that was not a bug note at that tick.

A held note is never listed and never comes due.

The board README's hub settings table gains an Intake row.
It shows the interval and the triage wait as the prime resolves them, and whether intake runs on its own, which it does only while the root's autonomy is full.

## Design decisions

- **The gap bound is twice the longer of the idle ceiling and the probe interval**, through a named factor constant.
  Waits between ticks are capped at the idle ceiling but never fall below the probe interval.
  A tick that starts later than this bound after the previous tick ended means the dobby was down, so the notes filed in that gap are held.
- **The "not a bug note at the last tick" rule runs at every level**, not only under full.
  This is stricter than the rule as first stated.
  It catches a note relabelled to `bug`, or whose chain was raised to full, between two ticks.
  Without it, such a note would be listed with nobody having vouched for it.
- **The shuttle the intake agent runs through moved from the board CLI into the batten CLI's dobby wiring**, as `IntakeShuttle`.
  The verb and the prime's dobby now build it the same way.
  `intakeagent` gains `ReadReport`, so the dobby can name the outcome before `Conclude` clears the record.
- **The dobby reaches the listing, the notes, the entries' creation times and the orch through seams** on `Deps.Intake`.
  The tests drive a real shuttle runner over a fake engine and reed, with stand-ins for those seams.
- **The push to the Bolt for a catch-up stays out of this change.**
  It belongs to the hub-event-record work, which depends on this change.
- A failed autonomy read counts as off for the prime, so no listing or triage runs.
  For a note, it keeps the note out of the triage.
  A model or shuttle that does not resolve leaves intake and triage off, with a warning.

## Tests

- `TestIntakeStep_UnderFull` covers the intake and triage under full autonomy:
  - the agent starts over the trusted issue alone, and no second agent starts inside the interval;
  - a `done` report gives one intake line and one triage line;
  - held, marked and below-full notes are never listed;
  - a note past the wait is listed due once.
- `TestIntakeStep_HoldsWhatFullCannotVouchFor` covers the held set:
  - a note filed during a dip to `on` is held, while an earlier note filed under full is listed;
  - a note filed while the dobby was down is held when it restarts below full.
- `TestIntakeStep_BelowFullConcludesOnly` checks that under `on` there is no listing and no triage line.
  An agent the verb started is still concluded, whether its report is finished or its strand has ended without one.
- `TestReadIntakeOutcomes` covers how a report's lines read as filed, folded, closed and failed.
- `TestRenderToDisk_ShowsTheIntakeRow` covers the README's Intake row under `full` and under `on`.
- The beam config tests cover the two new keys and their minimums.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

Under full autonomy the prime's dobby starts the intake agent on its own, and that agent closes GitHub issues and files notes.
A revert does not reopen those issues.
The dobby's state record gains two fields that an older binary ignores.
