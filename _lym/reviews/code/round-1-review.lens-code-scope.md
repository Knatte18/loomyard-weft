```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal point or decision entry that asks for it, and listed any decision that no change builds.

**Decisions** (the board entry's goal points, plus the record's one added entry)
- G1: Find what in `internal/gatecli`'s tests holds the memory, and cut it or split the package so its tiers stay under 4096 MB.
- G2: Lower `gate.memory_quit_mb` in the hub's `gate.yaml` back to 4096.
- G3: Find why the route falls back under load (`farmroute.go`), with a dial or grant timeout as the likely suspect.
- G4: Check the machine choice (`farmchoice.go`) for tests that assert a farm host without waiting for an empty farm.
- G5: Make the other farm integration tests that assert a farm host print the inner gate output and the fallback reason when they get no farm run.
- A1 (added after Discussion): No test seam. The fix is heavy-tree units (gate test 1, farm test 2) and streamed binary copies. The farm tests print the inner gate output, and `TestFarmRunMatchesLocal` waits for an empty farm before each farm call.

**Changes and what each traces to**
- C1: The heavy-tree bound in `heavytree_test.go`, with `holdHeavyTree` calls in `startGate`, `startRunner`, `newFarmRig`, `TestFarmListenAuthenticatesTheFarm`, `TestStartScriptInstallsAndStartsTheServer` and `TestFarmPair`. Traces to G1 and A1.
- C2: `lymbin.CopyExecutable` streams copies. It is used by `InstallFarm`, `PutFirstOnPath`, `newFarmRig` and `TestFarmPair`. Traces to G1 and A1.
- C3: Gate output is printed on a host miss: `TestFarmRunCutMidRunRerunsLocally`, `TestFarmRunStalledClientIsCancelled`, `TestSeesTheWorktree` (the fixture test inside `TestFarmRunSeesTheWorktree`), `TestFarmRunPassIsCarried`, and the stderr on a phase mismatch in `TestRunFarmFallsBackAndRerunsLocally`. Traces to G5 and A1.
- C4: `TestFarmRunMatchesLocal` waits for an empty farm before each farm call. Traces to G4 and A1.
- Every change traces to a decision, so the diff has no unrequested scope.

**Decisions and the changes that build them**
- G1: C1 and C2 build it. The diff does not show the tiers staying under 4096 MB; the summary admits no peak figure was taken. That gap is evidence for the handler or the tests lens, not a missing change.
- G2: No change builds it (finding 1).
- G3: No code change. The summary reports the investigation: no short dial or grant bound was found, and the 15 s farm silence limit was left as it is. That is a valid result for an investigative goal point. I could not confirm the 15 s figure in the two greps I ran.
- G4: C4 builds it. The summary's account of why the other host-asserting tests need no wait covers the rest.
- G5: C3 builds it (finding 2).
- A1: C1 through C4 build it.

**Findings**

1. MEDIUM, class `decision`, at `_lym/landing/summary.md` under "Design decisions".
   - Summary: G2 asks to lower `gate.memory_quit_mb` back to 4096, but no change or commit does it. The summary defers it as "a hub-wide setting outside this change, made after it lands", and the record has no added entry that rules on that deferral.
   - Evidence: `_lym/discussion/decision-record.md:18` ("Then lower `gate.memory_quit_mb` in the hub's `gate.yaml` back to 4096."). The record's only added entry (`decision-record.md:47-51`) does not mention it.
   - Fix: leave the code as it is and defer to the run's parent. Lowering the setting is a hub config step outside the diff and outside the fixer's write surface. The parent rules on the deferral, or files it as a board note for a follow-up.

2. LOW, class `scope`, at `internal/gatecli/farmroute_integration_linux_test.go:262-263`.
   - Summary: G5 asks every farm test that asserts a farm host to print the fallback output on a miss. The records check on `records[0].Host != rig.machine` still reports without `stderr.String()`; the diff added stderr only to the phases check at line 248.
   - Evidence: `farmroute_integration_linux_test.go:262-263`. The goal is at `decision-record.md:40`.
   - Mitigation: the same subtest prints stderr when the stderr line or the record count misses (lines 227 and 256).

Tool calls:
- Grepped `internal/gatecli/farmroute.go` for timeouts, to check the summary's G3 investigation claim; the manifest held no `farmroute.go` source. It found no matches.
- Located the files that write "no farm is connected" and grepped `farmlisten` and `gateslot` for second-scale bounds, for the same G3 claim. It named `farmlisten/state.go` and `relay.go` but surfaced no bound.
