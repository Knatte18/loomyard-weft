---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "configreg.Reinterpretation gains FlagEntries, which applyReinterpretations runs once per hub behind the beam-triage-batch-cap marker, whether or not the hub's beam.yaml is present, and its lines join the walk's notice mail. dobbyengine.FlagTriageBatchCapEntries judges the entries a note's chain reads, an open note and a plain project, and names `lym board upsert` with the entry's other run_settings kept as the way forward. A board that does not read gives one flag line. The profiles-triage-batch-cap reinterpretation flags run profile blocks too. FlagTriageBatchCap's doc comment no longer says the board's run_settings are not read, and the summary's Design decisions bullet names the board entries and the profile blocks."
  - id: F2
    status: resolved
    answer: "filingRunsInFlight now takes the state from runfsm.Judge over pairteardown.NewRunListing's Read, the reader ReadRun uses. It reads the board status only to tell whether the filer holds a run at all. Landed, Cancelled, Halted and Paused release a note; Starting, Running, Landing, Parked, Cancelling and NoRun hold it. A failed read releases the note and is logged once per episode. runlock.go is back to its base text, so RunStatusState is gone and RunStatus's display-only line stands. TestHubIntakeDeps_ReadsTheBoard builds its halted, paused and remote rows through the batten and child status files the reader reads, while every filer's board status reads running."
---

No new findings.
Both focus entries were reached and judged.

**Focus 1: the `beam.triage_batch_min` reinterpretation.**
A value set in a note's own entry's or its plain project's `run_settings` is flagged by `FlagTriageBatchCapEntries` (`internal/dobbyengine/reinterpret.go`).
`applyReinterpretations` (`internal/hubreconcile/reinterpret.go`) calls it behind the change's marker, so the flag is mailed once per hub.
Its `AlreadyMarked` and `TheBoardsEntriesAreFlaggedBesideAnAbsentFile` rows pin this.
The hub's and the worktrees' `beam.yaml` files are flagged by `FlagTriageBatchCap`.
Run profile blocks are flagged by `FlagProfileTriageBatchCap`.
Every line names a command as its way forward.
`FlagTriageBatchCap`'s doc comment matches the code: it flags a short set value, keeps every value and returns the hub file unchanged.
The summary's Design decisions bullet also says what the code does.
The decision record holds no `## Rulings` entry on this, and it needs none.

**Focus 2: `filingRunsInFlight`, which the focus calls `filingRunInFlight`.**
It reads the lifecycle state only through `runfsm.Judge`, over the inputs the `pairteardown` run reader reads, as PATTERN-run-fsm requires.
`runfsm.Derive` reads a pause intent alone on the batten record as `Paused`, so that pause releases a note even while the board status still reads running.
The integration test's `paused-task` row pins this.
A failed read has a defined outcome: the note is released and the failure is logged once per episode.
NoRun keeps a note waiting, because a machine may lack the batten record of a run another machine drives.
The doc comment says this, and the `remote-task` row pins it; `beam.triage_batch_min` still bounds the wait.
`RunStatusState` no longer exists at HEAD, and `runlock.go` does not differ from the review base.

`go vet` over `internal/beamcli`, `internal/dobbyengine`, `internal/boardengine`, `internal/hubreconcile`, `internal/configreg` and `internal/boardcli` passes.

## Rejected

- Notes the run's own driver files carry no `filed_by`.
  `boardNoteFiler` in `internal/loomcli/drivewiring.go` files an arbiter's `bug` note for the run's task through `boardengine.OpenHub`, which carries no strand name.
  `stampFiledBy` stamps only an agent session's note, so such a note follows the quiet period alone and does not wait for its run.
  The board entry names "a driver or run that files ten notes".
  No file the round's changes list holds the hunk this would sit on, so the incremental round's rules keep it from being a finding.
  The run's parent may want to file it as a board note.
- `belowTriageBatchCapDefault` formats a board entry's JSON number with `fmt.Sprint`.
  A `float64` of a million or more prints in exponent form, fails `strconv.Atoi` and counts as short, so it is flagged wrongly.
  No real setting comes near that size, and a new finding below BLOCKING is out of bounds this round.
