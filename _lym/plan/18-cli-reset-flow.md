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
- `internal/testkit/lymbin#InstallTenter`
- `internal/testkit/lymbin#ApproveTenter`
- `internal/testkit/hostrunkit#InstallHostGitPolicy`
- `internal/testkit/hostrunkit#WriteMasterTranscript`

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
The host-run step does its own setup inside its `t.Run`, so a skip from `lymbin.ApproveTenter` skips that step alone.
It sets up what `internal/webstercli/hostreset_test.go`'s `newHostResetFixture` and `TestResetForTent_MovesOnlyTheOwnBranch` set up, in their order:

1. `lymbin.InstallTenter`, before `HOME` is replaced, since its build needs the real `HOME`.
2. The batch's commits pushed on the pair's branch.
3. A second code branch and a second records branch pushed to the rig copy's origins, the second code branch holding one more, unpushed, commit, so the "own branch alone" assertion has a branch to leave alone.
4. `state.json` naming a Master session and the batch with its start commit, and the batch's report naming the report head, written with `runplan.WriteReport`.
5. `t.Setenv` of `HOME` and `XDG_STATE_HOME` to a temp home and of `CLAUDE_CONFIG_DIR` to empty, the state and git config directories under that home, and its `.gitconfig`.
6. `hostrunkit.WriteMasterTranscript` for that session under that home.
7. `t.Setenv` of `tenting.InsideEnv` to empty, then `lymbin.ApproveTenter` over `hostrunkit.InstallHostGitPolicy` for the rig copy's hub path.

A session-side tented step drives the same cobra verb inside a tent's code store, entered without Landlock or a real tent.
The rig copy's `websterCLI` is wired in hub mode first, as `newCLIRig` does;
only then does the step `t.Setenv` `tenting.InsideEnv` and `tenting.CodeStoreEnv`, the latter set to the hub's git common dir, and drive the reset verb,
in the order `TestResetForTent_MovesOnlyTheOwnBranch`'s `RefusesAnotherTargetInATentBeforeAnyLock` step uses today:
a target other than report-head refuses before any lock is taken, and a report-head reset with no broker refuses (the answerer's tented-step decision).
It asserts each envelope's `ok`, that no state-mutation lock was taken for the target refusal, and that the branch tips did not move; card 9's rows hold the refusals' choice.
The host-run step keeps the existing skip naming a host without the Landlock ABI.
The host-run and tented steps set process-global environment, so they and `TestResetVerbFlow` do not call `t.Parallel`,
a comment naming `PATH`, `HOME`, `XDG_STATE_HOME`, `CLAUDE_CONFIG_DIR` and the two tent variables; every hub is its own rig copy.

It holds the wiring of `reset_test.go`'s `TestResetCmd`, `TestResetCmd_RecordsTheRunTransitionAtTheNewTip` and `TestResetCmd_SyncFailureAndTheRecordsPush`,
and `hostreset_test.go`'s `TestResetForTent_MovesOnlyTheOwnBranch`, which the CLI's cut card deletes.

**Commit:** 18: Add the CLI's reset flow over a rig hub
