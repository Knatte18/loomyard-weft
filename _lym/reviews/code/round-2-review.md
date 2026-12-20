---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/battenshed/innerrun_haltquiet.go#DriverRecords
    summary: The DriverRecords.Session doc still lacks the sentence the arbiter's ruling on F3 asks for, that no hook writes while one tool call runs, so a call longer than shedverbs.DriverBeatStale lets the records go stale until it ends
    fix: "In internal/battenshed/innerrun_haltquiet.go, in the doc of the Session field of DriverRecords, add one line after `// The hooks write them as the session works: at its start, at each prompt and turn end, and after each tool call.` reading `// No hook writes while one tool call runs, so a call longer than shedverbs.DriverBeatStale lets them go stale until it ends.` Ruling quoted: \"Option (a): accept the gap for a single tool call longer than shedverbs.DriverBeatStale. The change description's Design decisions already state it. The fixer adds one sentence to the DriverRecords.Session doc in internal/battenshed/innerrun_haltquiet.go saying that no hook writes while one tool call runs, so a call longer than shedverbs.DriverBeatStale lets the records go stale until it ends.\" The ruling's premise holds: claudeengine buildSettings touches the stamp only at PostToolUse, PreCompact and PostCompact, and codexengine hookSettings only at PostToolUse, so nothing writes during a call. The Design decisions part is already done in _lym/landing/summary.md; only the doc sentence is left."
prior:
  - id: F1
    status: resolved
    answer: internal/battencli/dobbyreads.go childDriverRecords now passes shuttleengine.ConfigSpec().Name to shuttleengine.LoadConfig; ConfigSpec is exported from internal/shuttleengine/config.go and battencli imports shuttleengine.
  - id: F2
    status: resolved
    answer: DriverRecords.writtenWhen reads the beat first and returns true when it decides, calling Session only otherwise, so a failing or costly session reading neither changes nor runs when the beat decides. The row ADriverBeatThatDecidesIsNotHiddenByAnUnreadableSession covers a failing session reading with a deciding beat.
  - id: F3
    status: open
    answer: The ruling leaves only the DriverRecords.Session doc sentence to build, and the doc does not carry it; carried as F1.
  - id: F4
    status: resolved
    answer: internal/dobbyengine/passes.go, internal/dobbyengine/doc.go and internal/battencli/dobbyreadrules.go now say driver records, and the field and its test row are renamed to driverLive.
  - id: F5
    status: resolved
    answer: "The fixed-differently wording holds against both engines: claude records SessionStart, UserPromptSubmit and Stop and touches the stamp at PostToolUse; codex records SessionStart, UserPromptSubmit and Stop and touches the stamp at PostToolUse, and records no SessionEnd, so leaving the end out is right. The change description no longer claims whole-life writes or a single probe."
---

### [MEDIUM] DriverRecords.Session doc lacks the ruled sentence on a long tool call

**Location:** `internal/battenshed/innerrun_haltquiet.go#DriverRecords`

**Issue:** The arbiter's ruling on prior F3 accepted the gap for a tool call longer than `shedverbs.DriverBeatStale`.
It left the fixer one sentence to add to the `Session` field's doc.
The doc at `internal/battenshed/innerrun_haltquiet.go:27-31` says when the hooks write but never says that nothing writes while one call runs.
A reader of the doc alone would take the records as live through a long `lym gate test` call.
While such a call runs, `DriverLive` reads false once the window passes,
and the probe pass in `internal/dobbyengine/passes.go` (`RunView.ChildDriving` false) runs at each probe tick until the call ends.
The change description's Design decisions already state this; only the doc is missing it.

## Focus answers

- `lastSeen`, `DriverLive`, `strandSeenSinceNone`: `lastSeen` is gone.
  `writtenWhen` reads the beat, returns on a deciding beat, and only then calls `Session`.
  A failing or costly session reading (config load, run-root `ReadDir`) therefore neither runs nor changes the answer when the beat decides.
  A session error still comes back when the beat is absent or does not decide, which is the case the beat alone already read as not live.
  `TestHaltQuiet_ReadsWhetherAHaltsPassHasWorkBeforeItsReStep` covers a failing session reading with a deciding beat through its `sessionErr` row.
- `childDriverRecords`: every name comes from its named source:
  `shedrun.DriverBeat`, `shedrun.SelfRunID`, `fabricengine.ConfigDirs`, `shuttleengine.ConfigSpec().Name`, `loomengine.IsDriverStrand`, and `pair.AnchorPath()`.
- Long tool call: no hook fires during a call on either engine, so the probe pass runs at every probe tick after the window passes, until the call ends.
  The change description's Design decisions say so accurately.
  The `DriverRecords.Session` doc does not, which is F1.
- Prose agreement: `RunView.ChildDriving`, `internal/dobbyengine/doc.go`, `driveFacts.driverLive`, `internal/battenshed/doc.go`,
  `internal/shuttleengine/activity.go` and the change description all say driver records decide.
  Their lists of when hooks write (start, each prompt and turn end, after each tool call) match what both engines install.

## Rejected

- The change description's Tests section says the HaltQuiet test gains a row, while the diff adds two (the session-write row and the unreadable-session row).
  This is a stale count in the description, not a BLOCKING defect, and an incremental round raises nothing new below BLOCKING.
