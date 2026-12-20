---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "internal/battencli/dobbyreads.go childDriverRecords now calls shuttleengine.LoadConfig(fabricengine.ConfigDirs(pair), shuttleengine.ConfigSpec().Name); the strand predicate is loomengine.IsDriverStrand and the beat path shedrun.DriverBeat(pair, shedrun.SelfRunID), so every name comes from its named source."
  - id: F2
    status: resolved
    answer: "DriverRecords.writtenWhen reads the beat first and returns true without calling Session when the beat is found and accepted; DriverLive and strandSeenSinceNone both go through it, and strandSeenSinceNone stats the marker before any record read. The row ADriverBeatThatDecidesIsNotHiddenByAnUnreadableSession (beatAt +1h, sessionErr set) pins that a failing Session never hides a deciding beat."
  - id: F3
    status: resolved
    answer: "Ruling arbiter-r1-b9e723 (Option (a)) leaves one sentence to build: the DriverRecords.Session doc now says \"No hook writes while one tool call runs that makes no tool calls of its own.\" and \"Such a call longer than shedverbs.DriverBeatStale lets the session's run files go stale until it ends.\" The ruling's premise holds: claudeengine buildSettings records only at session start, prompt, stop, notification, permission request and session end, and touches the stamp at PostToolUse, PreCompact and PostCompact; codexengine hookSettings records SessionStart, UserPromptSubmit, Stop and PermissionRequest and touches the stamp at PostToolUse. Its PreToolUse entries are guards and the web-lookup hook, which write no run file. The change description's Design decisions state the gap."
  - id: F4
    status: resolved
    answer: "passes.go RunView.ChildDriving and dobbyengine/doc.go now say driver records; driveFacts.beatLive is renamed driverLive with the proposed doc, and the use in dobbyreads.go and the two test rows are renamed."
  - id: F5
    status: resolved
    answer: "Accepted as fixed differently. The Session doc, battenshed/doc.go, activity.go and the change description now name only writes both engines make (start, each prompt and turn end, after each tool call); codex records no SessionEnd and has no compaction hook, so leaving those out is the accurate reading. The summary's Design decisions sentence about a long think or tool call matches the proposed text."
---

No new finding this round.
The incremental rule admits only a BLOCKING finding on a changed hunk, and none of the changed hunks holds one.
`go vet` of `internal/battenshed`, `internal/battencli`, `internal/shuttleengine` and `internal/dobbyengine` passes on this tree.

## Focus verdicts

- **A failing or costly Session reading when the beat decides.**
  Not a defect.
  `childDriving` reads `DriverLive` only when neither lock is held.
  `writtenWhen` returns on an accepted beat before `Session` runs, so neither the shuttle config load nor the run-root scan runs then, and neither can change the answer.
  `strandSeenSinceNone` stats the marker first;
  a gone marker accepts any record, and the beat still answers before the session.
  When the beat does not decide, a session error propagates.
  The dobby's callers then log it once per episode and keep the run's probe passes, which fails safe.
  `TestHaltQuiet_ReadsWhetherAHaltsPassHasWorkBeforeItsReStep` covers a failing Session through its unreadable-session row.
  No row drives `DriverLive` with a failing Session, but it shares `writtenWhen` with the covered path.
- **Names in `childDriverRecords`.**
  Not a defect: each name comes from its owning package (see F1's answer).
- **A long tool call.**
  While one tool call runs, neither engine's hooks write the events file or the activity stamp.
  Past `shedverbs.DriverBeatStale` (three `waitPollCeiling`s), `DriverLive` therefore reads false, and the dobby gives a probe pass at each probe tick until the next hook write.
  The change description's Design decisions say so, and the `DriverRecords.Session` doc says it in the sentence ruling arbiter-r1-b9e723 asked for.
- **Prose on what makes a child read as driving.**
  The texts agree with the code and with what each engine installs.
  These are `RunView.ChildDriving`, the dobbyengine and battenshed package docs, `driveFacts.driverLive`, the `DriverRecords.Session` doc, `ReadStrandHookActivity`'s doc and the change description.
  Each names only writes both engines make.

## Rejected

- The change description's Tests section says the halt test "gains a row", but the diff adds two rows (the session-write row and the unreadable-session row).
  It is below BLOCKING, so this incremental round does not raise it.
- The `DriverRecords.Session` doc names a long tool call as the case that leaves the records stale.
  It does not name a long stretch of model output with no tool call, which writes no hook record either.
  The ruling asked only for the tool-call sentence, and the change description covers thinking, so this is no finding.

## Focus departures

- "internal/battenshed/innerrun_haltquiet.go, lastSeen, DriverLive and strandSeenSinceNone: ..." — `lastSeen` no longer exists on this tree.
  Round 1's fix replaced it with `DriverRecords.writtenWhen`, so I judged `writtenWhen` in its place.
