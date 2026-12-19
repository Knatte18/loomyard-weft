# Card 18 — cli-reset-flow

**Create:**
- `internal/webstercli/resetflow_test.go`
- `plan:internal/webstercli#TestResetVerbFlow` -> `func TestResetVerbFlow(t *testing.T)`

**Uses:**
- `plan:internal/webstercli#newCLIRig`
- `plan:internal/webstercli#cliRig.run`
- `plan:internal/webstercli#cliRig.commit`
- `plan:internal/webstercli#cliRig.seedRun`
- `plan:internal/webstercli#cliRig.failCorrespondenceRecord`
- `internal/webstercli#ResetForTent`

**After:**
- `9-cli-reset-rules`
- `16-cli-rig`

**Intent:**
Add the CLI's reset flow (D6) in `internal/webstercli/resetflow_test.go`, a file of tier1 tests over the rig of card 16.

`TestResetVerbFlow` drives `lym webster reset` through the cobra verb, and the host run of a tented session's report-head reset through the exported `ResetForTent`, over one rig hub:
`--to start` moves the pair's code branch and the remote task branch back, archives the run record and pushes the run's records;
`pre-fix`, `last-batch-head`, `batch-start` and `report-head` move to their recorded commits;
a detached HEAD and the parent branch checked out refuse, through the verb's real fabric branch read and parent lookup;
the host run moves the pair's own branch alone, refuses a planted link in the records it would write, and pushes that branch's records;
a reset whose records commit landed and whose correspondence record then fails, provoked through `failCorrespondenceRecord`, refuses and still pushes the records.
Each step asserts the envelope's `ok`, `target`, `sha`, `moved` and `push_error` keys, the branch tips, the archive and the records branch on origin, never a message's text.
A session-side tented step drives the same cobra verb inside a tent's code store, entered without Landlock or a real tent by `t.Setenv` of `tenting.InsideEnv` and of `tenting.CodeStoreEnv` set to the hub's git common dir, as `TestResetForTent_MovesOnlyTheOwnBranch`'s `RefusesAnotherTargetInATentBeforeAnyLock` step does today:
a target other than report-head refuses before any lock is taken, and a report-head reset with no broker refuses (the answerer's tented-step decision).
It asserts each envelope's `ok`, that no state-mutation lock was taken for the target refusal, and that the branch tips did not move; card 9's rows hold the refusals' choice.
The host-run step keeps the existing skip naming a host without the Landlock ABI.
The tented step sets process-global environment, so it and `TestResetVerbFlow` do not call `t.Parallel`, a comment naming the two variables; every hub is its own rig copy.

It holds the wiring of `reset_test.go`'s `TestResetCmd`, `TestResetCmd_RecordsTheRunTransitionAtTheNewTip` and `TestResetCmd_SyncFailureAndTheRecordsPush`,
and `hostreset_test.go`'s `TestResetForTent_MovesOnlyTheOwnBranch`, which the CLI's cut card deletes.

**Commit:** 18: Add the CLI's reset flow over a rig hub
