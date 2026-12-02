```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case through the code and checked the result.

**Cases run**

- `intakeStep`, level read fails: the level becomes `AutonomyOff`. The step still concludes the agent, then returns the error and records nothing. Correct. When a state write fails instead, the error is misattributed (F4).
- `intakeStep`, under `on`: it concludes, updates the triage state, does not list, does not post and records `LastTick`. Correct.
- `intakeStep`, under `full`, scheduling, nothing listed yet: it advances the triage, lists, sets `LineOwed`, posts and records. Correct.
- `concludeIntake`, no record: it returns false and ends the failure episode. Correct.
- `concludeIntake`, report not done and strand live before the deadline: it sets `busy` and returns false. Correct.
- `concludeIntake`, report not done, `StrandLive` fails: it logs and returns false, and `busy` is not set. Correct.
- `concludeIntake`, report not done, strand ended: it posts the "no finished report" line naming the start time and the verb, then concludes. Correct.
- `concludeIntake`, report done, `EntriesCreated` fails: it returns false and retries on the next tick. Correct.
- `concludeIntake`, the post fails: the record stands and the post is retried. Correct.
- `concludeIntake`, the post succeeds but `Conclude` fails: the record stands and the next tick posts the same `[dobby intake]` line again. A duplicate (F5).
- `concludeIntake`, deadline passed while the strand is still live: the line is posted before the strand is stopped, so whatever the agent does in that window is left out of the line. LOW, folded into F5.
- `intakeRunning`, deadline read fails: it returns the error and the conclusion is retried. Correct.
- `listIntake`, inside the interval or with a record standing: no listing. Correct.
- `listIntake`, listing error: `ListedAt` is recorded, the error is logged and it returns false. Correct (D3).
- `listIntake`, listing of `{1 trusted, 2 untrusted}` with `Failed=[1]`: issue 1 is excluded, `trusted` is empty and it returns true. Correct.
- `listIntake`, a failed issue missing from the listing: it is pruned from `Failed`. Correct.
- `listIntake`, start fails: it returns true, so the triage line is owed. Correct.
- `UpdateState` decode-fallback path: the mutate closure runs once, so `trusted` is not appended twice. Correct (`state.go:174-190`).
- `startIntake`, `NearestOrch` fails: it returns the error. Correct.
- `readIntakeOutcomes` on the test's report: correct. Its handling of the outcome word (F2) and of label words (F6) is not.
- `intakeLine`, closed and failed empty: renders `none`. Correct.
- `ReadReport` on an absent file and on an empty file: both read as not done. Correct, and `Conclude` behaves as before.
- `advanceTriage`, PrimeDip sequence: `FullLeft` = minute 1 and `FullSince` = minute 4. `before-dip` is listed and `during-dip` is held. Correct.
- `advanceTriage`, OutageBelowFull: gap of 29 min against a bound of 2 min, so the note is held. Correct.
- `advanceTriage`, first tick below `full` with no stamp, later at `full`: everything is held. Correct.
- `advanceTriage`, a note whose chain read failed on the previous tick: it is held permanently by the chain-below rule (F3).
- `advanceTriage`, the gap measured against `End`: `End` is taken at the end of `intakeStep`, not at the end of the tick. The rest of the tick counts toward the gap (F1).
- `postTriage`, owed with no fresh note: `LineOwed` is cleared. Correct.
- `postTriage`, probe tick with a note due: posts and records it in `DueListed`. Correct.
- `postTriage`, post fails: `Seen` is not updated and the line is retried. Correct.
- `postTriage`, post succeeds but the state write fails: the line is reposted on the next tick. Inherent and logged; no finding.
- `triageLine`, a note with no module labels: renders `(none)`. Correct.
- `hubIntakeDeps` `Level`, read is false with no refusal: returns an error. Correct.
- `bugNotes`, chain read fails: the note gets `AutonomyOff`, so it is not a bug note. That is correct for listing, but see F3.
- `unrecordedOpenIssues`: excludes issues an entry records, and the trust verdict comes from a fresh read. Correct.
- `LoadConfig` minimums: 4 is refused and 5 passes; 0 is refused and 1 passes. The message keeps its shape. Correct.
- `readHubSettings`, load fails: all three values show unread. Correct.
- `intakeText`, root unread / `full` / `on`: each gives the right text. Correct.
- `IntakeShuttle`: a pure move of the old code. Correct.
- `tick`, adopt hold: the intake step is skipped, and the next recorded tick sees a gap. That is conservative. Correct.

**Findings**

- **F1, MEDIUM, design**, `internal/dobbyengine/intake.go` `intakeStep` (the `LastTick` write, `End: d.deps.Now()`).
  The gap is measured from the end of `intakeStep`, not from the end of the tick.
  Everything the tick does after the intake step counts toward the next tick's gap: `landBeam`, the prime's `Tick` hook (pushers, hibernate carrier, Slack relay), `readKeptAgents`, `CheckBinary` / re-exec.
  When that work runs longer than about `max(idleCeiling, probe)`, a bug note filed under `full` is held for good.
  D6 says "the gap runs from a tick's end, so a slow tick under full holds nothing filed while it ran."
  Evidence: `loop.go:870-890`; `intake.go` (diff 006, lines 259-261); `triage.go` `advanceTriage` gap test (diff 007, line 229).

- **F2, MEDIUM, design**, `internal/dobbyengine/intake.go` `readIntakeOutcomes`, `switch words[1]`.
  The outcome word is compared raw, while slugs are trimmed of `` `'".:() ``.
  The stencil shows the words in backticks (`contracts/stencils/beam/beam-template-intake.md:53`: "`closed` or `failed`"), so an agent may write `` #4 `failed` … ``.
  Such a line does not read as failed: its issue never reaches `State.Intake.Failed`, and the dobby takes it in again at every interval, against D3.
  A `` `closed` `` line is missing from the `[dobby intake]` line in the same way.
  Evidence: diff 006, lines 455-462 vs 465.

- **F3, LOW, design**, `internal/beamcli/dobbyintake.go` `bugNotes` together with `triage.go` `advanceTriage` (the `chainBelow` rule).
  A single transient failure to read a note's chain gives it `AutonomyOff` for that tick, so it is left out of `LastTick.BugNotes`.
  On the next tick the chain-below rule holds it permanently: it is never listed or comes due, and nobody is told.
  Evidence: diff 003, lines 143-151; diff 007, line 230.

- **F4, LOW, design**, `internal/dobbyengine/loop.go` tick: `stepFailed(&d.intakeReads, …, "read the intake and triage inputs", d.intakeStep(...))`.
  `intakeStep` also returns failed state-record writes (`UpdateState` at three sites).
  Those are logged as "read the intake and triage inputs", which misreports the step that failed.
  Evidence: diff 007, line 41; diff 006, lines 243-262.

- **F5, LOW, design**, `internal/dobbyengine/intake.go` `concludeIntake`.
  When `intakeagent.Conclude` fails after a successful post (lock error or remove error), the record stands and the next tick posts the same `[dobby intake]` line again.
  The orch receives a duplicate, with nothing to mark it as a retry.
  Separately, on a passed deadline the line is posted while the strand still runs: the strand is stopped only inside `Conclude` afterwards, so the agent's writes in that window are not in the line.
  Evidence: diff 006, lines 301-320; `intakeagent/agent.go:210-218`.

- **F6, LOW, design**, `internal/dobbyengine/intake.go` `readIntakeOutcomes`.
  Every word after the number is matched against board slugs, label words included.
  A new-note line whose module label equals an existing entry's slug reports that entry as folded into.
  Evidence: diff 006, lines 464-473.

No throwaway repositories were created.

Tool calls:
1. `grep` of `UpdateState` and the `d.busy` writes: to check whether the closure can run twice and how `busy` resets; neither was in context.
2. `grep`/`find` for the `beam-template-intake` stencil: the report format the parser reads was not in context.
3. `grep` of the stencil's report-format lines: to check the parser against the format it parses.
