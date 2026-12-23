```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff's changes to the decisions that ask for them.

**Answer key.** This is a decision record with no plan, so the decisions are the goal points of the record's `## Goal`, the board's two additions and the two `Added after Discussion` entries.

**Per change**

| Change | Traces to |
|---|---|
| `stepRefusesDirtAndTheGate`: failing gate, gate that dirties the tree | Goal, D3 steps 1 and 2 |
| `stepRefusesDirtAndTheGate`: dirty parent | Goal; it was in the flow before, and it holds the row dropped from `TestFinalize_LockFirstAndFastForward` |
| `stepGatesTheMovedParent` | Goal, D3 step 3; its second move carries the retry of the deleted `TestFinalize_MergeInRequiredRetry` |
| `stepRefusesAnUnsyncedParent`, with the upstream set and both states undone | Goal, D3 step 4 |
| `stepRemovesIgnoredLeftovers`, with `proj` committed on the prime before the first pair | Goal, D3 step 5 |
| Flow assertions on the landing record, empty diff, landed size, pushes-off mark and failed local PATTERN write | Board addition 1 and its "add a row or an assertion to an existing flow"; forced by the matching deletions |
| Flow helpers such as `realHubDeps`, `gateWith` and `recordLandings` | Forced by the steps above |
| One row dropped from each of `TestFinalizeVerify_DirtyTreeHalts`, `TestFinalizeVerify_RetryMergeInIsBracketedAgain`, `TestFinalize_MergesWithNoLockAndGatesUnderTheLock` and `TestFinalize_MergeJudgement` | Goal, "the rows steps 1 to 3 replace"; D11 names all four tests |
| Finalize and pre-merge tables trimmed (stuck reasons, lock first, owner, land, recheck, autorun, lym dirs, landing record, unlocked pass, pre-merge) | Goal, "every Finalize, pre-merge and commit-status test no later part names" |
| Whole Finalize tests deleted, with `commitstatus_test.go` and `finalize_handoff_test.go` | The same goal point |
| `TestBranchPoint`, `TestHeadAheadWording`, `TestSetAlignedTip` and `TestMergeRecord_RoundTripAndUndecodable` deleted; `TestParentMergeTip` trimmed | The same goal point; they test the merge step Finalize shares, no later part names them, and D3 lists branch point, head-ahead wording and merge-record codecs under "Goes with nothing in its place" |
| `ownerRun` helper | Forced by the owner table's rewrite |
| `landing_fixture_test.go` created; fixtures taken out of `publish_test.go`, `publish_verify_test.go`, `finalize_gate_test.go` and `verifygate_test.go`; dead fake fields dropped | Goal, "The shared fixtures move to a helper file"; board addition 2 for the fields |
| `loom-landing.md` rows, `no-fake-other-modules.md` outcome and its README entry | Goal, the stand-in row point; `PATTERN-research-preamble` constraint |
| `test-cut-fault-study.md` and `test-git-call-sources.md` outcomes, README entries, one reworded bullet | Forced: the preamble rule, and the criterion that no doc names a deleted test |
| Commit `5e4e46688` | Forced: it corrects the trailer of the traced cut |

No change traces to nothing. No production file changes, and no `Pattern-Departure:` trailer is needed.

**Per decision**

| Decision | Built by |
|---|---|
| D3's five steps in the broad test | The four new or extended flow steps; all five are present |
| Rows steps 1 to 3 replace | The four trimmed tests. `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` loses no row, which fits: no flow step runs a pre-verify while another run holds the lock |
| Every Finalize, pre-merge and commit-status test no later part names | The deletions and trims. What still stands is on D3's kept list, named in the change description, or in L2 to L5's content |
| Shared fixtures to a helper file, for later parts to use | `landing_fixture_test.go` |
| Stand-in row this part empties | `loom-landing.md`: no row is empty, so the rows are corrected and `orderedResolver` is removed |
| Exports no production symbol | Holds: no production file in the diff |
| Waits for `tent-out-5-rest` and the fault study | Process points with no code to build |
| Board addition 1, wrong record as a fifth risk | The flow's record assertions and the kept landing-record rows |
| Board addition 2, a refusal judged per verb and dropped fake fields | The trimmed tables, the trailers and the fixture file |
| Added entry: approved, parts wait for the fault study | Nothing to build in this diff |
| Added entry: ten parts, L1 alone and first | The diff holds L1 and none of the content of L2 to L5 |

**Findings:** none of class `scope`.

**Considered and not raised**
- `TestDecideHandOff_SkipsTheLedgerWhenPushesAreSkipped` (`finalize_queue_test.go:230`) still stands, though D3 lists "hand-off and record tables" under "Goes with nothing in its place". It is in the queue test file, which falls to L3.
- `TestGuardedRows_PausedLockWaitHalts` and `TestGuardedRows_LockLifecycle` test the parent lock, which is L3.
- The flaky-failure text tests in `finalize_gate_test.go` belong to the gate, which is L2.

**Outside my lens:** the `loom-landing.md` row for the `waitWorld` seams was edited here and still names `parentalign_test.go`, which is not in the package.

**Tool calls**
1. Read `decision-record.md` and the start of the prompt: my context held only a summary of the goal, D3 and D11 texts.
2. Listed the diff's stat with added and removed tests and rows: I needed the hunk grouping. The output was cut to a preview, and I used only the stat.
3. Listed the package's remaining top-level tests and the docs hunks: my context lacked the full list needed to judge what no later part names.

I created no throwaway repository.
