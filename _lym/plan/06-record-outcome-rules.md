# Card 6 — record-outcome-rules

**Create:**
- `internal/webstercore/recordbatch.go`
- `internal/webstercore/recordbatch_test.go`
- `plan:internal/webstercore#SecretPathFacts` -> `type SecretPathFacts struct`
- `plan:internal/webstercore#SecretPathFailure` -> `type SecretPathFailure struct`
- `plan:internal/webstercore#JudgeSecretPaths` -> `func JudgeSecretPaths(f SecretPathFacts) *SecretPathFailure`
- `plan:internal/webstercore#SecretCheckDue` -> `func SecretCheckDue(correctness bool, headResolved bool) bool`
- `plan:internal/webstercore#PostBatchFacts` -> `type PostBatchFacts struct`
- `plan:internal/webstercore#PostBatchAnswer` -> `type PostBatchAnswer int`
- `plan:internal/webstercore#AnswerPostBatch` -> `func AnswerPostBatch(f PostBatchFacts) PostBatchAnswer`
- `plan:internal/webstercore#TestRecordOutcomeRules` -> `func TestRecordOutcomeRules(t *testing.T)`

**Edit:**
- `internal/websterengine#RecordBatch`
- `internal/websterengine#failOnSecretPaths`
- `internal/websterengine#PersistRecoveryTerminal`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/websterengine#failCardNotDone`
- `internal/websterengine#amendedReasons`
- `internal/webstercore#WayForwardSteps`
- `internal/webstercore#ResetVerb`

**After:**
- `1-core-leaf`
- `2-reset-rules`

**Intent:**
Move record-batch's post-batch outcome and secret-path outcome (D2) into `internal/webstercore/recordbatch.go`, with no change of behaviour or words.

`planindex`'s delta and binding, and `runplan.PostBatchChecks`, which reads the delta into scope breaches, drift and removed targets, stay where they are:
`PostBatchChecks` is `internal/runplan`'s, shared with `weaverengine` (Scope's Out list, overview's Shared Decisions).
What moves is `websterengine`'s reading of the result it returns and of the secret-path hits.

- `SecretPathFacts` holds the batch number, the description `secretpath.Describe` gives of the hits (empty for none) and the texts of the audit findings the batch also tripped.
  `JudgeSecretPaths` returns nil for no hit, or the failure: the reasons, `SecretFileFailureReason: <description>` first and each finding after,
  and the way forward for the run's parent, the reset to the batch's start then `recover-batch NN`, in today's words.
  `failOnSecretPaths` keeps its `AddedPaths` read and `Hits` call, hands the description in and feeds the failure to `failBatch`.
  `SecretFileFailureReason` stays the engine's constant, since the Master template quotes it; the engine hands its text in.
- `SecretCheckDue` is the ordering rule: on the correctness branch the secret check runs only once the report head resolved, ahead of the correctness failure; on the normal path it always runs, ahead of the report's status.
- `PostBatchFacts` holds whether `PostBatchChecks` failed with `ErrCardNotDone`, failed otherwise, and whether an amendment was accepted while the attempt ran.
  `AnswerPostBatch` returns stop on the error, fail the card not done, fail on the amendment, or record the batch terminal with the deviations.
  `RecordBatch` and `PersistRecoveryTerminal` both switch on it, so the two verbs answer the same pass the same way.
- `internal/websterengine/recoverbatch.go` stands above the file-length cap on the ratchet:
  the card leaves it no longer than before, and lowers its entry in `cmd/lym#fileLengthRatchet` to the length it leaves.

`internal/webstercore/recordbatch_test.go` holds `TestRecordOutcomeRules`, a tier0 table whose rows assert from literals:
no secret hit, a shipped-pattern hit, a hit beside a correctness finding with the reasons in order, the check due on each path,
and each post-batch answer: card not done, a failed pass, an amendment and a terminal record.
They hold the rules `recordbatch_test.go`'s `TestRecordBatch_SecretFileFailsBatch` and `TestRecordBatch_DoneChecksBlockOnUnresolvedCreate`
and `recoverbatch_test.go`'s `TestRecoverBatch_TerminalRunsTheSamePostBatchChecksAsRecordBatch` and `TestRecoverBatch_AmendedCards` prove over `fakeGit`.
The wiring stays held by `recordbatch_git_test.go` and `webstercli`'s `TestRecordBatchCmd_Envelope` and `TestRecordBatchCmd_SecretPaths`, kept as standing fakes (D5, D6).
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** `RecordBatch`, `PersistRecoveryTerminal` and one helper switch on core answers; signatures, error types and words are unchanged, so `record-batch`, `recover-batch` and the kits that call them are untouched; one ratchet entry is lowered.

**Commit:** 6: Move record-batch's post-batch and secret-path outcomes into webstercore
