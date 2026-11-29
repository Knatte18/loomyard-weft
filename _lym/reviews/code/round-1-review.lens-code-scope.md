```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced every change in the diff to a goal point of the board entry and checked that each goal point is built.

**Decisions.** The answer key is a decision record alone, and the record carries no `Added after Discussion` entries.
- G1: print progress on stderr, at least the name of the running check, once a run passes a few seconds.
- G2: find which check scales badly under load, then bound or cache it.
- G3: say in the output when a check is waiting on a lock or a subprocess.

**Changes, each with the decision it traces to.**
- C1, the `planindex.Progress` callback type and its `Report` method, plus the planindex doc.go sentence (`internal/planindex/planindex.go`, `doc.go`). Traces to G1 and G3: it is the channel the stage names travel through.
- C2, the `stageReporter` (quiet period, repeat interval, stderr line), wired into the validate-plan RunE and built in `wireLightweight` outside a test binary, plus the help text (`internal/loomcli/validateprogress.go`, `validate.go`, `cli.go`, `wiring.go:444-447`). Traces to G1.
- C3, the stage reports in loomshed (`ValidatePlan`, `ValidateReworkPlan`, `planContextFindings`, the stage constants) and in planglyph's `index` methods (format checks, edit-test-file), with the loomshed doc.go sentence. Traces to G1.
- C4, the loader stages: the slot wait with its bound, the go list subprocess with its bound, the reference walk, and the scan fallback naming its cause (`internal/planglyph/typesload.go`). Traces to G3.
- C5, the slot wait bounded by `typesSlotWait` through a deadline context in `acquireSlot`, with its typesload.go, index.go and planglyph doc.go doc lines (`typesload.go:35-38, 141-164`, `index.go:28-41`). Traces to G2.
  The bound also reaches the webster and weaver indexes and the webstercli indexes. That still traces to G2, because the bounded check is the shared plan-gate type load, not something only the CLI runs.
- C6, the nil `progress` arguments at the other `NewSlottedIndex` callers (`internal/loomcli/wiring.go:739, 884`, `internal/webstercli/wiring.go:161, 291`). Forced by C1/C5's signature change.
- C7, the tests: `TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod`, the `heldGate` row with the `heldGatePool` helper, and the `nil` argument edits in the glyphchain tests. Forced by C2, C4 and C5.
- C8, commit 9ba4b5e3e, which re-breaks comment lines that commit bc48c2bf2 added, including the reworded `index` type comment and the planindex doc.go line. Forced by C1–C5's new comments.

**Decisions, each with the changes that build it.**
- G1: C1, C2, C3.
- G2: C5. The slot wait is bounded. Nothing is cached, and the entry allows bound or cache.
- G3: C4 names the gate-slot lock wait and the go list subprocess. It is partly unbuilt: see the finding below.

**Findings**

1. Severity: LOW. Class: scope. Location: `internal/loomshed/plancontext.go:55-61`, the stage constants.
   - Summary: G3 is only partly built. The PATTERN stage and the rework HEAD read spawn git, but their stage names never say they are waiting on a subprocess. Only the gate-slot lock and the go list load are named as waits.
   - Evidence, the PATTERN base read: `internal/loomshed/patternplan.go:169-180`. `PatternBaseReader` runs `mergeBase()`, which is `c.env.VerifyMergeBase`, and then `patternlint.OverviewAt(worktreeRoot, revision)`, a git read at a revision. It runs under `patternStage = "PATTERN checks against the decision record and the base PATTERN.md"` (`plancontext.go:58`).
   - Evidence, the rework HEAD read: `internal/loomcli/wiring.go:479-482`. `committedAnchoredReader` calls `fabricengine.CommittedAnchoredFile` under `reworkHeadStage = "read the plan committed at HEAD"`.
   - Fix: name the git read as a subprocess wait in those two stage names, or report a separate stage around each reader call.

No unrequested scope: every change traces to a goal point or is forced by one that does.

Tool calls:
1. Grepped `internal/weaverengine/active.go` and `internal/loomcli/arm.go` for locks, and read `verbUsesLightweightWiring`. My context did not show whether the run-record read or validate-plan's pre-run wiring blocks on a lock, which G3 would also cover. No such blocking lock showed for validate-plan.
