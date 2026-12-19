```yaml
lens: affected-set
outcome: reported
```

Affected-set lens: for each output, symbol or test a card changes, I traced what reads or asserts it and which cards cover that set.

**Per change: the set found, and the cards that cover it**

- **Card 3, `goDriver.facts` wake comparison:** read only inside `facts`. `TestGoDriver_Settle` (card 4) and the wake test at `lymsettle_test.go:253` (judged by card 5) assert it. Covered.
- **Card 7, `TestEveryEntry_RejectsUnknownConfigKey` deleted:** named in `TestSamplerSessionEntry`'s doc comment (`entries_samplersession_test.go:12`), which card 7 targets. Also named in `docs/benchmarks/test-redundancy.md`, which the scope leaves as it is. `minimalEntry` and `minimalEntries` are read only in `conformance_test.go`. Covered.
- **Card 8, the `TestResolveGateSpec_*` tests deleted:** named only in `entries_gate_test.go`. Covered.
- **Card 11, `Shed.rerouteStuck` re-signed:** its one caller is `run.go:425` inside `stepLocked`, which card 11 targets. Its doc comment is covered. The file comment of `reroute.go` (lines 1–2), which the Intent rewrites, is in no target. Partly covered (F2).
- **Card 12, `persistMarked`:** signature unchanged, no outside reader affected. Covered.
- **Card 15, `TestOriginParentRunStatus_ReadsTheTakeover` and `TestUpstreamRunUnfinished` deleted:** named only in their own file. No `pattern/` file names them. Covered.
- **Card 19, `unmarkedExitCause` re-signed:** its one caller is `loopwait.go:279` (`loopExitEvidence`), a target. `currentBootID` at `loop.go:297` is unaffected. The `loopExitEvidence` test calls at `loop_unix_integration_test.go:318` and `:408` sit in tests card 22 folds. Covered.
- **Card 21, driver-beat case moved out of `TestUntilStop_SecondWaiterAdoptsTheLiveLoop`:** the beat assertions live inside the table of the subtest "a second waiter spawns nothing and prints the loop's envelope" (`loopwait_test.go:210-264`). That table's two rows also pin the waiter's doubling waits and its return to the floor after a change. Partly covered (F3).
- **Card 22, the five `TestLoopIntegration_*` tests deleted:** `runHelperRole`'s doc comment (`loop_integration_test.go:49`) is covered by card 22. Covered.
- **Card 26, `PlanReviewSkippable`:** the outside caller `loomcli/wiring.go:1178` sees no signature change. `committedRound` exists (`generation.go:42`). Covered.
- **Card 27, `implementerGuard`:** callers `webster.go:95` and `weaver.go:81` see no signature change. Covered.
- **Card 28, `holdsForCommitOrRecord` deleted and `redFirstGate.verify` changed:** the one caller of the deleted function is `arrival`, a target. `verify` is called by `arrival` and by `final`, and `final` is in no target. Partly covered (F1).
- **Card 30, `TestVerifyGate_Scenario`, `TestVerifyGate_RoundScenario`, `TestUndoCleanGate` and `TestRedFirstGate_*` deleted:** outside their own files they are named only in `docs/benchmarks/` and `docs/research/`, which the scope and the cut cards leave alone. Covered.
- **Card 37, `TestMultiLLMProducer_ProbesBeforeArchiving` taken into the flow:** the header pointer of `loomshed/planwrite_test.go` stays true, as the card states. Covered.

**Findings**

1. **F1 — MEDIUM, consistency — `_lym/plan/28-loomshed-redfirst-rules.md`**
   - Card 28 has `verify` return the hold verdict beside the result, so `arrival` stops calling `holdsForCommitOrRecord`.
   - `verify`'s other caller, `redFirstGate.final`, is not a target, and the `verify` glyph carries no re-sign arrow.
   - Evidence: `internal/loomshed/redfirstgate.go`; `final` calls `g.verify()` and reads `res, verdict` (lines ~150–170); `verify`'s signature is at line 226.
   - Fix: list `internal/loomshed#redFirstGate.final` under Edit, and give `redFirstGate.verify` a re-sign arrow with its new results.

2. **F3 — MEDIUM, consistency — `_lym/plan/21-shedverbs-loop-flows.md`**
   - Card 21 moves the driver-beat case out as a subtest of its own, and says `TestUntilStop_SecondWaiterAdoptsTheLiveLoop` "keeps its others".
   - In the code the beat lives in the same subtest table that holds two backoff rows: "waits double while nothing changes" and "wait returns to the floor on a change".
   - `TestWaiterFlow`'s listed rows name neither backoff row, so their destination is unstated.
   - Evidence: `internal/shedverbs/loopwait_test.go:210-264`, with `BeatPath` at line 239.
   - Fix: name both backoff rows, with their sleep and beat assertions, as rows of `TestWaiterFlow`.

3. **F2 — LOW, consistency — `_lym/plan/11-shedengine-outcome-rule.md`**
   - The Intent rewrites the file comment of `internal/shedengine/reroute.go`, but no target covers it: lines 1–2 lie outside `Shed.rerouteStuck`'s span.
   - That header ("implements the reroute edge … at most `rerouteCap` times") stays true after the move.
   - Evidence: `internal/shedengine/reroute.go:1-2`.
   - Fix: drop the file-comment rewrite from the Intent. Adding `reroute.go` as a target beside the `rerouteStuck` member would trip `redundant-file-target`.

**Tool calls**

- A grep across the repo, `_lym`, `.lym` and `.scratch` excluded, for the names of every test and helper the cards delete or fold. The manifest held no search of who names them.
- One combined read of callers: `BeatPath` in the `shedverbs` tests, callers of `unmarkedExitCause` and `currentBootID`, readers of `minimalEntries`, the `committedRound` type, the head of `entries_samplersession_test.go`, and callers of `rerouteStuck`. None of these were in the manifest.
- `loopwait_test.go` lines 205–270, the driver-beat subtest's body, which the manifest listed only by name.

No throwaway repository was created.
