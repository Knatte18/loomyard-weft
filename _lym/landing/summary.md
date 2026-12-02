# Dobby starts intake on a timer and lists bug notes for triage

Under `beam.autonomy` full, the prime's dobby on the prime's owner machine now lists the hub's open issues on a timer and starts the intake agent over the issues the hub's own token wrote alone.
At every autonomy level it concludes the intake agent and posts what it did.
Under full it also lists bug notes to the nearest live orch, so the orch can bundle them into tasks.
Before this change the intake agent started only when an operator ran `lym board intake start`, and nothing concluded it unless the operator did.

## What changes

- **Timer.**
  Once per `beam.intake_interval_min` (new, default 60, refused below 5 at load) the dobby lists the open issues that no board entry records.
  It starts the agent when the listing holds a trusted issue.
  An empty trusted listing, a listing error or an agent already in flight starts nothing, and an error is retried at the next interval.
  The listing's time and the issue numbers an agent reported `failed` live in the dobby's state record, so a re-exec inside the interval lists nothing and a failed issue is left out until a listing no longer shows it open.
- **Conclusion.**
  At every level the dobby concludes the agent once its report ends with `done`, its strand has ended or its deadline has passed.
  It posts one `[dobby intake]` line to the nearest live orch before the record clears, so a failed post is retried on the next tick.
  A report without `done` counts as no report, and the line then names the agent's start time and `lym board intake start`.
- **Triage.**
  Under full the dobby posts one `[dobby triage]` line, stamped `autonomy: full`.
  It posts after an agent concludes, or after a listing that started no agent, when an unseen bug note exists.
  It also posts on a probe tick for a bug note that has waited `beam.triage_wait_h` (new, default 24, at least 1) since its creation and no line has listed as due.
  The line lists every bug note outside the held set with handle, slug, module labels and age, marked `new` or `due`.
  A note enters the seen set, or is recorded as listed due, only once the post succeeds.
  The dobby writes nothing to the board.
- **Board README.**
  The hub settings table gains an `Intake` row with both keys as the prime resolves them and whether intake runs on its own: automatic under full, otherwise on the operator's word.

## Design decisions

- **Trust.**
  The agent starts over trusted issues alone, and each listing carries a trust verdict from a fresh read, never one carried from an earlier listing.
  Untrusted issues stay open for the operator.
- **Bug notes.**
  A bug note is a note labelled `bug`, not a Sketch, not marked `outsider_text`, whose `beam.autonomy` resolves to full through `LookupAutonomy` over its board chain.
  A note whose level does not read is left out of the line, and the tick records it as a bug note only if the previous recorded tick recorded it as one.
- **Held set.**
  A held note is never listed and never comes due.
  The dobby holds every bug note at its first triage, which has no stamp in the state record.
  It holds every unseen note created before the full-since time and, when a full-left time is stored, at or after it.
  It holds every unseen note created before the last recorded tick that was no bug note on it.
  So a backlog, or a note filed while the prime or the note's chain stood below full, never turns into tasks when full is switched on.
  A note filed between the last tick at full and the tick that notices a dip is held on purpose, since the dobby cannot tell where the prime stood when it was filed.
- **Gap rule.**
  Every recorded tick, at every level, holds each unseen bug note created since the last recorded tick ended when it starts more than the gap bound after that end.
  The bound is `triageGapFactor` (2) times the longer of `idleCeiling` and the probe interval, so a dobby restarted below full holds what was filed while it was down.
  A tick is recorded as the last act of the tick, so a slow tick under full holds nothing filed while it ran.
- **Seams.**
  `dobbyengine.IntakeDeps` holds the level, listing, bug-note, post, shuttle and model seams, and `internal/beamcli/dobbyintake.go` fills them for the prime's dobby only.
  A model or shuttle that does not resolve logs a warning and leaves intake and triage off.
- **Shared wiring.**
  `battencli.IntakeShuttle`, `hubgeom.IntakeReportDir` and `intakeagent.ReadReport` are lifted out of `lym board intake start`, which now calls them, so the verb and the dobby build the same shuttle and read a report the same way.
  The dobby reads the report before it concludes the agent.

## To check by hand

- Run the prime's dobby under full against a hub whose repository has one issue written wholly by the hub's token and one an outsider commented on.
  Confirm the agent starts over the first alone, no second agent starts inside the interval, and the `[dobby intake]` and `[dobby triage]` lines reach the orch.
- The first-tick, outage-gap and dip paths of the held set are covered by dobbyengine tests with a stand-in shuttle and clock only.
  Confirm them against a real restart of the dobby.
- `lym board intake start` still starts and concludes the agent after the shuttle wiring moved to `battencli.IntakeShuttle`.
- Fail a `[dobby intake]` post and a `[dobby triage]` post, as `TestIntakeStep_UnderFull` in `internal/dobbyengine/intake_test.go` does.
  Confirm each is retried on the next tick, and that no note enters the seen set from a failed triage post.
- `internal/dobbyengine/intake_test.go` drives the intake through stand-ins for the board, GitHub and the orch.
  Confirm the real modules agree with them.
- `readIntakeOutcomes` in `internal/dobbyengine/intake.go` reads the first word after an issue number as `closed` or `failed`, bare or backticked, and reads a later word of the line that is an entry slug as a note filed.
  Confirm a real agent's report parses into the outcomes it wrote.
- A note whose own chain is below full is held only by the chain-below rule on a triage tick, not by a rule that runs at every level.
  Confirm that is the behaviour wanted.

## Packages changed

`dobbyengine`, `beamcli`, `boardengine`, `hubgeom`, `battencli`, `boardcli` and `intakeagent`.
`LoadConfig` now refuses the two new keys' low values, so every reader of beam config is affected.

## Merge danger

**Door:** one-way
**Blast radius:** beam
