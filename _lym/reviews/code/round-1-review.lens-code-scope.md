```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the board entry's goal points.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries and no `## Rulings`. Its goal points:

- **G1:** fold the tests in `internal/viewcli` that build a hub or pair per test into a few flows that build each once.
- **G2:** reuse one fixture where a step resets only what it asserts on; a failed step ends its flow.
- **G3:** keep every rule the deleted tests checked.
- **G4:** change no production code beyond what a shared fixture needs.
- **G5:** if a fold sheds little, say so in the change description and land only what clearly cuts cost.
- **G6:** state processes, git calls and top-level tests before and after.

**Changes and their trace.**

- **C1:** `TestViewHalts_HeaderSwitchesAndInboxActionsAct` replaces the two tests. The header and inbox bodies become `checkHeaderSwitches` and `checkInboxActions`, run on one hub, with `if t.Failed() { return }` between them (`actions_linux_integration_test.go:148-164`, `header_linux_integration_test.go:44-51`). Traces to G1, G2 and G3.
- **C2:** routes `/h/acted/…` and `/h/headed/…` become `/h/halts/…`, and the shortname becomes `halts`. Forced by C1.
- **C3:** file header of `actions_linux_integration_test.go:3-4` and the new doc comments. Forced by C1.
- **C4:** the header file drops its `tiergate` import, now that it holds no test function. Forced by C1.
- **C5:** `seedRun` calls `AddPairWith(..., SkipPush: true)` and gains a comment (`hubs_test.go:259,272`). This is not a fold. It traces to G5's "land only what clearly cuts cost" and the Measure's aim of a clear drop in processes and git calls. It is test-only, so G4 holds. Traced; no finding.

**Decisions and the changes that build them.**

- **G1:** C1.
- **G2:** C1.
- **G3:** C1. Every assertion and branch moved over unchanged.
- **G4:** built. The diff touches only `_test.go` files.
- **G5:** C5, plus the summary's `## Left as they are`. Only partly built; see finding 1.
- **G6:** the summary's table: 493→320 processes, 482→309 git calls, 12→11 top-level tests. Built.

**Findings**

1. **LOW · scope · `_lym/landing/summary.md:26-30`.** The description does not account for every per-test hub build it leaves alone. `## Left as they are` explains why `TestListHubs`, `TestRunPanels_ShowARunsRowsAndRecords`, the serve test and the dev-open test stay apart. It says nothing of `TestViewBoard_AppliesEachWriteKind` or `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds`, though each also runs `hubforge.CopyHub` per test (`boardwrites_linux_integration_test.go:32`, `farm_linux_integration_test.go:82`). G5 asks the description to say when a fold sheds little. Fix: add both tests to the serve/dev line, which already notes that such a hub copy with no pair costs about one git call.

I created no throwaway repository.

Tool calls: none. The inherited context held every file the lens needed.
