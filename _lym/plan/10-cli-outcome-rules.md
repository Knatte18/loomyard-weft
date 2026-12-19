# Card 10 — cli-outcome-rules

**Create:**
- `internal/webstercore/clioutcome.go`
- `internal/webstercore/clioutcome_test.go`
- `plan:internal/webstercore#SyncStep` -> `type SyncStep int`
- `plan:internal/webstercore#StepFabricSync` -> `func StepFabricSync(standalone, skipGit bool) SyncStep`
- `plan:internal/webstercore#RecoverAnswerFacts` -> `type RecoverAnswerFacts struct`
- `plan:internal/webstercore#RecoverAnswer` -> `type RecoverAnswer int`
- `plan:internal/webstercore#AnswerRecover` -> `func AnswerRecover(f RecoverAnswerFacts) RecoverAnswer`
- `plan:internal/webstercore#ValidateScopeFacts` -> `type ValidateScopeFacts struct`
- `plan:internal/webstercore#ValidateScope` -> `type ValidateScope int`
- `plan:internal/webstercore#ChooseValidateScope` -> `func ChooseValidateScope(f ValidateScopeFacts) ValidateScope`
- `plan:internal/webstercore#PauseFacts` -> `type PauseFacts struct`
- `plan:internal/webstercore#BatchPauseRefusal` -> `func BatchPauseRefusal(f PauseFacts) string`
- `plan:internal/webstercore#TestCLIOutcomeRules` -> `func TestCLIOutcomeRules(t *testing.T)`

**Edit:**
- `internal/webstercli#fabricSync`
- `internal/webstercli#websterCLI.recoverBatchCmd`
- `internal/webstercli#websterCLI.scopedValidate`
- `internal/webstercli#websterCLI.refuseCovered`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/webstercli/doc.go`
- `internal/webstercli#recoveryNotDoneMessage`
- `internal/webstercli#scopeWholePlan`
- `internal/webstercli#scopePending`

**After:**
- `1-core-leaf`
- `9-cli-reset-rules`

**Intent:**
Move the CLI's outcome choices (D2: `fabricSync`'s committed answer, recover-batch's done, failed or running choice, validate's scope, the batch-pause refusal) into `internal/webstercore/clioutcome.go`, with no change of behaviour or words.

- `StepFabricSync` returns skip, answering not committed, for a standalone run or `SkipGit`, and open-and-commit otherwise.
  `fabricSync` keeps the open and the commit, and returns the commit's `Committed()` beside its error, so a failed correspondence record still answers committed, as `AnswerResetSync` of card 9 reads it.
- `RecoverAnswerFacts` holds whether the re-check recorded the batch, whether the persist step failed the batch, whether it found the plan drifted, whether it failed otherwise,
  whether the wait returned a digest, and the digest's status.
  `AnswerRecover` returns rechecked, batch failed, plan drifted, error, running, done or waiting, or not done.
  `recoverBatchCmd`'s `RunE` keeps every phase, lease and sync in today's order and switches on the answer for the envelope it prints;
  `recoveryNotDoneMessage` keeps its words.
- `ValidateScopeFacts` holds whether a state is loaded and how many cards are begun once the batches are computed.
  `ChooseValidateScope` returns whole plan (after the batch-order check when no state), compute the batches, or pending.
  `scopedValidate` keeps its reads and returns `scopeWholePlan` or `scopePending` from the scope.
  Both of its batcher checks stay in `scopedValidate` as today, outside the core:
  the `ErrNilBatcher` refusal for a loaded state and the skip of the batch-order check with no state.
  Every wiring sets `c.batcher` or fails first (`internal/webstercli/wiring.go`), so the core takes no batcher fact and no row tests one.
- `PauseFacts` holds whether pause geometry is set, whether the record read, whether it covers the pair, the entry's scope and whether it is hub-wide,
  the call, what is held and what keeps running, whether Master was claimed and whether the claim still covers it.
  `BatchPauseRefusal` returns `""` to go on, the refusal with the resume-line way forward, or the refusal with the no-resume way forward, in today's words.
  `refuseCovered` keeps the record read, the claim, the clock and the warnings, each read only when the refusal needs it.

`internal/webstercore/clioutcome_test.go` holds `TestCLIOutcomeRules`, a tier0 table whose rows assert from literals:
each sync step, each recover answer, each validate scope, and a pause with no geometry, unreadable, not covering, lifted before the claim, claimed hub-wide and claimed by scope, and unclaimed.
They hold the rules of `webstercli`'s `TestFabricSync_GuardOrdering` and `TestValidateCmd_ScopeFollowsRunProgress`,
the refusal choice of `TestBatchVerbs_RefuseUnderAPause`, and recover-batch's terminal choice in `TestRecoverBatchCmd_RunningThenTerminal`, which stays as a standing fake for the spawn path.
Two wirings no row reaches stay held elsewhere:
the committed answer beside a failed correspondence record is a step of the CLI's wiring flow (`19-cli-wiring-flow`), which replaces `TestFabricSync_ReportsCommittedWhenCorrespondenceRecordFails`;
and `refuseCovered`'s real read of the pause record and its claim of Master stay held by `TestBatchVerbs_RefuseUnderAPause`, which the CLI's cut card keeps and moves onto the rig.
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** Four CLI members switch on core answers with signatures, envelopes and words unchanged; every batch verb's call of `fabricSync` keeps its arguments.

**Commit:** 10: Move the CLI's sync, recover, validate and pause outcomes into webstercore
