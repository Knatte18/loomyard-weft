# Card 7 — run-level-rules

**Create:**
- `internal/webstercore/runlevel.go`
- `internal/webstercore/runlevel_test.go`
- `plan:internal/webstercore#MasterEndFacts` -> `type MasterEndFacts struct`
- `plan:internal/webstercore#MasterEnd` -> `type MasterEnd int`
- `plan:internal/webstercore#ClassifyMasterEnd` -> `func ClassifyMasterEnd(f MasterEndFacts) MasterEnd`
- `plan:internal/webstercore#StartFailureWayForward` -> `func StartFailureWayForward(requirementsUnmet bool) string`
- `plan:internal/webstercore#DoneFacts` -> `type DoneFacts struct`
- `plan:internal/webstercore#DoneOutcome` -> `type DoneOutcome struct`
- `plan:internal/webstercore#SettleDone` -> `func SettleDone(f DoneFacts) DoneOutcome`
- `plan:internal/webstercore#BatchDoneFacts` -> `type BatchDoneFacts struct`
- `plan:internal/webstercore#BatchDoneOffenders` -> `func BatchDoneOffenders(batches []BatchDoneFacts) []string`
- `plan:internal/webstercore#ForkAuditShortfall` -> `func ForkAuditShortfall(audited, begun int) bool`
- `plan:internal/webstercore#TestRunLevelRules` -> `func TestRunLevelRules(t *testing.T)`

**Edit:**
- `internal/websterengine#Run`
- `internal/websterengine#finishMasterDone`
- `internal/websterengine#mapMasterDone`
- `internal/websterengine#verifyEveryBatchDone`
- `internal/websterengine#runExitAuditCrossCheck`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/websterengine_test#TestRun_RefusesBeforeSpawn`

**After:**
- `1-core-leaf`
- `6-record-outcome-rules`

**Intent:**
Move the run level's outcomes after the Master spawn (D2, D5) into `internal/webstercore/runlevel.go`, with no change of behaviour or words.
No flow reaches them, since a batch begins only when a Master agent calls the webster verbs, so these rows are their only tests once the cut deletes the scripted-master tests.
The pre-spawn refusals stay in `TestRun_RefusesBeforeSpawn` as a standing fake, which this card leaves as it is.

- `MasterEndFacts` holds the shuttle outcome's name and whether `shuttleengine.EndedOnAPIErrorStall` held, which the engine asks before it calls.
  `ClassifyMasterEnd` returns stall, done, died, timeout or unrecognized, in `Run`'s order, the stall ahead of the switch.
  `Run` keeps the wait, the errors it builds for each, the log lines and the shell notes.
- `StartFailureWayForward` returns the transient re-run way forward `Run` appends to a start failure today, and `""` when the requirements were unmet.
- `DoneFacts` holds the mapped outcome, its stuck reason, whether the gate ran and passed, the rebaseline warning, the entry warnings, the run's warnings, the flaky warnings,
  the run-exit audit's stuck reason, and the expired shells' warnings once the engine renders them for the settled outcome.
  `SettleDone` returns the outcome, the stuck reason with the rebaseline prefix on a stuck outcome, whether the verify-gate demotion applies (so the engine renders `verifyGateStuckReason`),
  whether the done-only summary sections are due, and the warnings in today's order.
  `mapMasterDone` applies the audit demotion through it and `finishMasterDone` the gate demotion.
- `BatchDoneFacts` holds a batch's number, slug, whether it has a record, waits on its parent (with the need), is terminal, and its status.
  `BatchDoneOffenders` returns `verifyEveryBatchDone`'s offender texts in batch order; the engine wraps them in today's error.
- `ForkAuditShortfall` is the run-exit cross-check's count rule; the policy and correctness split stays on `ClassifyViolation`, whose own rule moves with violation classification.
- `internal/websterengine/runlevel.go` stands above the file-length cap on the ratchet:
  the card shortens it, and lowers its entry in `cmd/lym#fileLengthRatchet` to the length it leaves.

`internal/webstercore/runlevel_test.go` holds `TestRunLevelRules`, a tier0 table whose rows assert from literals:
each master end, an API-error stall over a died outcome, both start-failure ways forward,
a done kept done, a done demoted by the gate, a done demoted by the audit, a stuck with the rebaseline prefix, a flaky gate's warnings, the warning order,
each offender kind and none, and a fork shortfall and none.
They hold the rules that `runlevel_test.go`'s `TestRun_MasterEndedEarly`, `TestRun_DoneOutcome`, `TestRun_ExpiredShells`, `TestRun_RunExitRefusals` and `TestRun_DoneWithParentWriteToTrackedFileDemotesToStuck`
and `runlevel_git_test.go`'s `TestRun_VerifyGate` prove over the scripted master.
The flaky warnings reach `SettleDone` from `VerifyGateNotes.Apply`, whose writing of summary.md and of the warnings is a step of the engine's verify flow (`13-engine-verify-flow`), not a row here.
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** `Run` and four unexported run-exit helpers of `runlevel.go` switch on core answers; `Run`'s signature, its error types and every message are unchanged, so `webstercli`, `shedfake` and `envkit` are untouched; one ratchet entry is lowered.

**Commit:** 7: Move the run level's outcomes after the spawn into webstercore
