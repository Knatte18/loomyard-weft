```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked every decision and acceptance criterion of the decision record against the cards and their planned tests.

**Findings**

1. **BLOCKING. D3 `loom-resume` and the acceptance criterion's relaunch rows (cards 6 and 00-overview Shared Decisions): card 6's rule contradicts its own test row.**
   - The rule: Shared Decisions and card 6's `Decide` require a `loom-resume` target to have a live binding ("it requires the binding as an `end` does").
   - The test row: `TestDecide` asserts that a relaunch of each kind, `replay`, `account` and `loom-resume`, "of a held strand is served". A held strand has no binding, since `EndStrandProcess` clears it (`internal/reedengine/hold.go:53-54`). The planned row therefore fails against the planned rule.
   - The rule also departs from D3's text ("a `relaunch` targets a strand whose record holds no binding, the held or unbound strand reed relaunches"), and no `Added after Discussion` entry records that.

2. **MEDIUM. D5's immediate answer (card 7, Shared Decision "The answer at once"): the answer deviates from the record.**
   - D5 says the broker "answers at once with the run's id and its shuttle run directory under the target's `.lym`".
   - Card 7 answers `shuttleengine.RunDirRoot` instead, the root and not the run's own directory, and moves the run directory into the result. The parent has not recorded this changed call.

3. **MEDIUM. D3 `account` (Shared Decision "`account` relaunches under the worktree's resolved account"): the plan narrows the record.**
   - D3 reads "`account`, the account move, to an account the hub maps".
   - The plan takes no account in the request and relaunches under the account the worktree resolves to now. That reinterprets the decision without a recorded call.

4. **MEDIUM. D2's placement input (card 2): the claim about `Bindings` is false, so the pane pids the caller is placed by go untested.**
   - Card 2 says `Bindings` "is exercised by that subtest's listing answer".
   - That subtest drives `RemoveStrand`, which card 2 reads through `listSessionPanes`, not `ListServerPanes`/`Bindings`. No planned test reaches `Bindings`.
   - A wrong pid there misplaces a caller, which is D2's security boundary.

5. **MEDIUM. D2's binding-match refusals (card 6 `Place`): only the "no identity record" case has a row.**
   - Card 6's `TestDecide` names only "a caller with no identity record (through `Place`)".
   - `Place`'s other refusals are a record on another socket, a binding whose pane matches but whose pid differs, and more than one record binding the pane. They guard D2's placement, which is critical, yet no planned row reaches them.

6. **MEDIUM. D1 and D2 peer guards in creel (card 4 `daemon.serveBroker`; card 7 step 3): the new route's refusals go untested.**
   - Neither the other-area refusal on the new broker route nor the refusal of a peer whose `Gone` answers true has a planned row. Card 4's rows cover only a live peer and a nil broker.
   - Both keep a foreign-area process, or a reused pid, from acting as a placed caller.

7. **MEDIUM. D5's runner result (card 8): only the failure ends are tested.**
   - `TestBrokerRunCmd_RecordsAResultForEveryEnd` covers an unresolvable target and a missing request.
   - No row reaches a kind's dispatch, nor the recording of a gate verdict or a loom step's envelope, which the join reads as the run's outcome.

8. **MEDIUM. Card 8's test: its "unresolvable target" row may never reach target resolution.**
   - `runBrokered` "refuses at once … when `tenting.Look()` finds no tenter".
   - Under `go test`, `tenting.Look` uses `exec.LookPath(Program)` (the shuttle lookup, `tenting/tenting.go:303`), so with no tenter on the test machine's PATH, that row ends on the tenter refusal.
   - Its assertion "error names the cause" is then ambiguous.

9. **MEDIUM. D3 and D5's no-tenter refusal (cards 3, 6, 7 and 8): it is unreachable in production off a test.**
   - The way forward the cards write names "installing tenter on the PATH".
   - In production, `tenting.Look()` resolves `selfexec.LymBinary()` (the shuttle lookup #7, `tenting/tenting.go:303`), so tenter is the running lym binary and is never missing on Linux.
   - `Facts.TenterFound` and the runner's refusal therefore reach only a failed binary resolution. Their way forward does not match what `Look` tests.

10. **LOW. D5's ungated spec (card 6): only three of the refused fields have rows.**
    - `TestDecide` covers `NameOverride`, `Parent` and `ResumeRunDir`.
    - `TurnHookCommand`, `AllowRawTmux` and `AwaitedShellPrefixes` are the fields that would let a tent run commands or type raw, and they have no row. A refused-field list that drops one passes the test.

11. **LOW. D5's "no provider session" check (card 6): the operand is near the record's, not the same.**
    - Card 6 refuses "an engine not in `ProviderEngines`" (registered engines).
    - D5 refuses "an ungated spec whose session is no LLM provider session". The plan does not show that every registered engine (`shuttleengines.Names`, `internal/shuttleengines/shuttleengines.go:222`) is an LLM provider session.

12. **LOW. D5 and D4 output files (card 6): the operand differs from the record's.**
    - Card 6 checks "an output file outside the target worktree's path".
    - The record and the criterion say "inside the target worktree's pair" and "outside the target pair". The plan does not define `Worktree.Path` as the pair's root.

13. **LOW. D3 resume restore (card 1): the wiring and the clear branch go untested.**
    - `restoreRecordBindings` is tested directly.
    - Its call in `Resume` before `reconcileLocked`/`planResumeLaunches`, and its clearing of the same pane id from another strand, have no row.
    - `liveRecordBindings`' pid check has no row either, because `TestPlanReconcile` passes `recordBound` by hand.

14. **LOW. D1's dobby criterion (card 10): the tick's wiring is not driven.**
    - `TestEnsureCreelWhileTenting` tests the helper with a counting start.
    - `primeTick`'s call of it, and "no daemon answering", which `StartHubDaemon`'s `Reach` decides, are not driven. The criterion says "a tick starts one".

15. **LOW. D5's `list` of a gone runner (card 6): no row.**
    - `Decide` answers a run whose runner is gone with no result as "ended with no result", and no `TestDecide` row reaches that.
    - Nor does any row reach a `loom-step` join whose attempt differs.

16. **LOW. D8 (overview): the plan does not state how D8 holds against card 1.**
    - Card 1's reconcile spare and resume restore change reed's in-process path whatever the tenting switch and `LYM_TENTED` say.
    - D8's criterion says "no change is made to the in-process reed path a verb takes with `LYM_TENTED` unset". The plan does not reconcile D3's reap and resume half with that criterion.

**Per decision and criterion: card, then test**
- D1:
  - The seam is card 4 with `TestDaemon_Protocol`, and the import scan is unchanged.
  - The mount is card 9, with no test.
  - The dobby restart is card 10 with `TestEnsureCreelWhileTenting`; see finding 14.
- D2: card 6 with `TestDecide` through `Place`; see finding 5. The `Bindings` read has no test; see finding 4.
- D3:
  - The reap is card 1 with `TestPlanReconcile`, and the resume is card 1 with `TestStrandIdentityRecords`.
  - The end on the record's pane is card 2 with `TestStrandIdentityRecords` and card 6 with `TestDecide`.
  - The switch-off and no-tenter refusals are card 6 with `TestDecide`, and the required tenter is card 3 with `TestRunner_StartsSessionsInTenter` and `TestRevivalLine`.
  - The relaunch kinds are card 6, where the row contradicts the rule; see finding 1.
- D4: card 6 with `TestDecide`.
- D5:
  - The spec and its refusals, the gated kinds and the join are card 6 with `TestDecide`.
  - The run directory is card 6, tested only through card 8's test.
  - The runner is card 8, tested on its failure ends only; see finding 7.
  - The spawn and its registration are card 7, with no test.
- D8: card 6's switch-off refusal, with no statement about card 1; see finding 16.
- D9: card 9, review only.
- Docs criterion: cards 4, 6, 7 and 9, review. `lymdirs` already names both directories (`internal/lymdirs/doc.go:19-20`).
- D8's criterion that existing tests pass: no card states it; see finding 16.

**Tool calls**
- I read `internal/shuttleengine/stop.go:170-230`, because my context lacked whether `StopStrand` kills through `RemoveStrand` (card 2's mode) or `EndStrandProcess`. It goes through `removeStrandIfPresent`, which calls `RemoveStrand`.
- I grepped `internal/shuttleengines` for its engine registry, because my context lacked what `ProviderEngines` would hold, for finding 11.
