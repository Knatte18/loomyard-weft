```yaml
lens: coverage
outcome: reported
```

Coverage lens review of the 10-card plan for D1–D4 and the decision record's three acceptance criteria.

**Findings**

1. **BLOCKING — Card 10, D1 acceptance (refused-value row): the planned assertion is wrong for the refused row.**
   - Card 10 has every non-`off` row expect the run notice's forward file to open `kind: run-notice; verdict: orch`.
   - A refused value reads with `read=false`: `hubgeom.AutonomyWithRefusal` returns `read` false on `configengine.ErrInvalid` (internal/hubgeom/autonomy.go:93-97).
   - So `stopclass.Decide(ActionResume, _, false)` answers the `resume` row's unread column. That column is `LevelOff`, whose verdict is `operator` (internal/stopclass/actions.go `ActionResume` row: `off: VerdictOperator … unread: LevelOff`).
   - The `BeamDobbyRefused` row therefore gets `verdict: operator`, and the test as written fails.
   - Fix: expect `orch` at `halts` and `full`, and `operator` for the refused row.

2. **MEDIUM — Card 9, acceptance criterion 2 (`holder-gone`): the planned row may never reach a `holder-gone` settle.**
   - Card 9's third question settles "by the orch strand leaving the delivery's listing", but says nothing about the orch reading the forward first.
   - `releaseGoneHolder` settles `holder-gone` only for chaseable messages, which are read (internal/creelengine/sweep.go:269-273).
   - An unread forward from a program to a hub orch is kept by `waitsForHubOrch` (sweep.go:243) and stays there.
   - Fix: the row must have `ly:orch` read the forward before it leaves the listing.

3. **MEDIUM — Cards 5 and 6, acceptance criterion 1 ("a run's hold notice and an absent pair's halt notice, by their run tag"): only the rule is tested, not the two callers.**
   - Card 5's `TestRunPostReceiver` passes `run` strings straight to the rule, so it never exercises `NotifyAsker` or `NotifyFrom`.
   - Card 6 re-signs both functions and their six callers (`burlerCLI.wireHub`, `loomCLI.wire`, `websterCLI.wireHub`, `engineOOMBoundaries`, `hubCheckDeps`, `hubHoldCheckDeps`), but tests only `NotifyParentHalt` and `post --parent`.
   - No test fails if `NotifyAsker` or `NotifyFrom` drops the run tag, and the criterion's "by their run tag" half goes unreached.
   - Fix: add rows for `NotifyAsker` and `NotifyFrom` to the `TestNotifyHalt_CarriesTheRunsAutonomy` case card 6 already adds.

4. **MEDIUM — Card 4, D3 Bound / Delivers (fallback through creel's sweep): the production wiring that turns the fallback on is untested, and its default is off.**
   - `Store.SetFallbackAfter` defaults to zero, which "moves nothing".
   - Only `creelcli#serveDaemon` sets `FallbackAfter = autonomyengine.StaleAfter`, and no planned test reaches that line. `TestScheduler_FallbackMovesAStaleProgramHeldPost` sets the bound itself.
   - If the wiring is dropped, every post rerouted to a module that then dies stays with the program forever, and so does the asker's turn-end hold (card 3's `isOpenQuestion` change). That is lost mail and stuck run state.
   - Fix: a test through `serveDaemon`'s options, or a non-zero default.

5. **MEDIUM — Cards 4 and 9, D3 ("the move covers a post the module has forwarded or handed to an answerer as well as one it never read"): a run post the module has read but not yet forwarded is never moved, and nothing pins that it cannot be lost.**
   - Card 4 makes a read plain post no candidate ("a plain post the program has read is no candidate and stays").
   - Card 9 step 3 marks only the originals in the relay record, which are questions.
   - Card 9 does not say whether the run post is dispatched inside the `ReadAll` handler, so that a failed dispatch leaves it unread.
   - If `ReadAll` acknowledges before dispatch fails, or the module dies between them, a rerouted halt notice is read, never forwarded and never moved. The halt then reaches no one.
   - Card 9's test reaches no mailbox item of kind `run-post` at all.
   - Fix: state dispatch-before-ack in card 9, and add a mailbox run-post step to `TestModule_RelaysAQuestionThroughTheOrch`.

6. **MEDIUM — Card 9, D1 ("the Orch and RunNotices.Post seams still return ErrNoOrchStrand"): no test reaches `Hand`'s `ErrNoOrchStrand` branch.**
   - At `full`, `chaseStall` counts a chase as sent only on `errors.Is(err, ErrNoOrchStrand)` (internal/dobbyengine/knockoff.go:605).
   - If `Hand` returns any other error there, a stall with no orch strand is never knocked off to the operator.
   - Fix: add one `Hand` step with an unrecorded orch to card 9's test.

7. **MEDIUM — Card 10, D2 ("each dobby reads its program's mailbox at its start, and then once every tick"): no test shows a dobby's `Deps.Tick` runs the module.**
   - Card 10's edit to `TestHubDobbyDeps_PrimeTickStartsThePrimesPusherAndABeamsTickNone` checks only that a beam's tick asks for no pusher.
   - Nothing checks that a tick writes the tick record or reads the mailbox.
   - Without that, card 5's rule never reroutes. That is safe, but D1–D3 then go silently dead.
   - Fix: assert the tick record exists under `autonomyengine.PathsAt(worktree.AnchorPath())` after `deps.Tick`.

8. **LOW — D1 acceptance criterion 3 (the test's package): the criterion names `internal/dobbyengine`, and the plan moves the test to `internal/beamcli`.**
   - The overview's Shared Decisions give a sound reason: `hubDobbyDepsStarting` is unexported, and `dobbyengine` cannot import `autonomyengine`.
   - Still, this changes the answer key's stated test site, and no `Added after Discussion` entry records it. The parent may need to record it with `lym loom decision add`.

9. **LOW — Card 6, D3 ("Every internal/orchcli notice path for a run sets PostTags.Run"): one run-notice path keeps empty tags.**
   - `hubHoldCheckDeps`'s `LimitNotice` posts through `NotifyFromScoped` with empty tags (internal/adoptcli/holdcheck.go:360).
   - Its slug is the hold-check subject, a run when the subject is a task.
   - Card 6 lists `hubHoldCheckDeps` but re-tags only its `NotifyFrom` call.

10. **LOW — Card 6, D3 operand ("the sender's task slug for a strand sender"): card 6 uses a near operand.**
    - Card 6's `parentReceiver` passes the cwd location's `WorktreeName` as the run, not the slug of the strand that signs.
    - The two agree only while the strand posts from its own worktree.

**Per decision and criterion**

| Requirement | Card | Test |
|---|---|---|
| D1 dispatch | 9, 10 | card 9 test; card 10 test (wrong refused row, finding 1) |
| D1 no-row information mail | 7 | card 7 test, report row |
| D1 `ErrNoOrchStrand` | 9 | none (finding 6) |
| D1 lym-settle events | 9 | none (not critical) |
| D2 sender and scoped names | 2, 5, 10 | card 5 test (`m`); card 10 test (`task1:AUTONOMY`) |
| D2 mailbox read in the dobby | 9, 10 | none for the wiring (finding 7) |
| D3 row | 1 | `TestDecide_ActionRows` |
| D3 rule | 5 | `TestRunPostReceiver` |
| D3 run tags on callers | 6, 10 | partial (findings 3, 9) |
| D3 open-question count and settle verb | 3 | `TestStore_ProgramHeldQuestion` |
| D3 hold mark and fallback sweep | 4 | sweep test; no wiring test (findings 4, 5) |
| D4 forward file and quote | 7 | card 7 test |
| D4 relay across restart | 9 | card 9 test |
| D4 tags and topic on forwards | 9 | none (not critical) |
| D4 asker-gone and run-gone drop | 9 | none (not critical) |
| AC1 | 5, 6 | partial (finding 3) |
| AC2 | 9 (fence in card 7) | holder-gone row unreachable as written (finding 2) |
| AC3 | 10 | beamcli test (findings 1, 8) |

Tool calls:
- I read internal/creelengine/sweep.go:228-291 to confirm when `holder-gone` settles. My context held only the subagent's summary of it.
- I read internal/hubgeom/autonomy.go:36-110 to confirm a refused value reads with `read=false`. My context held only that function's signature.
