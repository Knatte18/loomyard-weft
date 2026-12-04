# Card 5 — dobby-sites-ask-table

**Delete:**
- `internal/dobbyengine#AutonomyLevel.On`
- `internal/boardengine#AutonomyFullText`

**Edit:**
- `internal/dobbyengine#daemon.severeHalts`
- `internal/dobbyengine#daemon.chaseStall`
- `internal/dobbyengine#daemon.warnSlackReach`
- `internal/dobbyengine#daemon.intakeStep`
- `internal/dobbyengine/doc.go`
- `internal/dobbyengine#lookupAsText`
- `internal/dobbyengine#TestSevereHalts_SlackReachWarning`
- `internal/dobbyengine#TestSevereHalts_StallChase`
- `internal/boardengine#boardView.intakeText`
- `internal/boardengine/doc.go`
- `internal/boardengine_test#TestRenderToDisk_ShowsTheIntakeRow`

**Uses:**
- `internal/stopclass#Decide`
- `internal/stopclass#ActionChase`
- `internal/stopclass#ActionSeverePost`
- `internal/stopclass#ActionIntake`
- `internal/dobbyengine#newSevereHarness`

**Intent:**
Make the dobby's level branches ask the action table (D4), then delete `AutonomyLevel.On`, whose last callers go here and in card 4.

- `daemon.severeHalts` keeps a run's severe memory and chases it where `Decide(ActionChase, level, true)` is `lym`, at `halts` and `full`, where it asked `level.On()`; the Slack-reach watch counts the same runs.
- `daemon.chaseStall` counts a chase with no orch strand as sent, and posts a stall to Slack as severe, only where `Decide(ActionSeverePost, level, true)` is `lym`, at `full`, where it compared with `AutonomyFull`.
- `daemon.warnSlackReach`'s line no longer says autonomy "is on": it reads "<worktree>: lym chases the stalls of <runs> under beam.autonomy and posts them to Slack, but <causes>, so ...", the rest as today.
  `TestSevereHalts_SlackReachWarning` asserts that opening.
  `severe.go`'s file header says the dobby warns the orch when autonomy is halts or full where it says "when autonomy is on".
- `daemon.intakeStep` lists the hub's open issues on its timer, and owes the triage line on an intake conclusion, where `Decide(ActionIntake, level, true)` is `lym`, at `full`.
- `boardView.intakeText` shows the automatic intake row where the root's value is one of `stopclass.Levels` and `Decide(ActionIntake, stopclass.Level(root.Value), true)` is `lym`, so `AutonomyFullText`, its only reader since card 1, is deleted.
  A root value that is no level, such as the empty value of a view rendered with no beam modes installed, shows the manual row as today and never reaches `Decide`, which panics on a level outside its constants.
  `TestRenderToDisk_ShowsTheIntakeRow` gains a `halts` row showing the manual intake.
- `TestSevereHalts_StallChase`'s row that chases a stall and never posts it under `true` reads `halts` in its name and its level since card 1, and covers the `halts` case of the chase and severe-post rows; no row is added.
- `AutonomyLevel.On` is deleted; `lookupAsText`, the test helper that read beam.autonomy as on or off through it, reads `level != AutonomyOff` as on.
- `doc.go` says the severe chase, the severe post and the intake ask the settlement table, and its Slack-reach warning paragraph names a run's level as halts or full where it says a level "is on" or a run has "autonomy on".

**ImpactSummary:** Four dobby branches and the board's intake row ask the table and answer as before; the deleted `On` and `AutonomyFullText` have no caller left after cards 1 and 4.

**Commit:** 5: Make the dobby's level branches ask the settlement table
