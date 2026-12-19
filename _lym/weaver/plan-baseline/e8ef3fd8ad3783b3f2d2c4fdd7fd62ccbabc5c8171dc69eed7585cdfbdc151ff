# Card 9 — cli-reset-rules

**Create:**
- `internal/webstercore/clireset.go`
- `internal/webstercore/clireset_test.go`
- `plan:internal/webstercore#ResetModeFacts` -> `type ResetModeFacts struct`
- `plan:internal/webstercore#ResetMode` -> `type ResetMode int`
- `plan:internal/webstercore#ChooseResetMode` -> `func ChooseResetMode(f ResetModeFacts) ResetMode`
- `plan:internal/webstercore#TentedResetRefusal` -> `func TentedResetRefusal(target, reportHead string, brokered bool) string`
- `plan:internal/webstercore#PushesRecords` -> `func PushesRecords(hasPusher, skipGit, skipPush bool) bool`
- `plan:internal/webstercore#ResetSyncFacts` -> `type ResetSyncFacts struct`
- `plan:internal/webstercore#ResetSyncAnswer` -> `type ResetSyncAnswer int`
- `plan:internal/webstercore#AnswerResetSync` -> `func AnswerResetSync(f ResetSyncFacts) ResetSyncAnswer`
- `plan:internal/webstercore#TestCLIResetRules` -> `func TestCLIResetRules(t *testing.T)`

**Edit:**
- `internal/webstercli#websterCLI.reset`
- `internal/webstercli#websterCLI.resetTented`
- `internal/webstercli#websterCLI.pushResetRecords`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/webstercli/doc.go`
- `internal/webstercli#remoteBranchMoved`

**After:**
- `1-core-leaf`

**Intent:**
Move the CLI's reset mode choice and whether a reset pushes the run's records (D2) into `internal/webstercore/clireset.go`, with no change of behaviour or words.

- `ResetModeFacts` holds whether a host reset is set and whether a fabric opener is wired.
  `ChooseResetMode` returns host, in-process with fabric, or standalone keep, in `websterCLI.reset`'s order, and `websterCLI.reset` switches on it for its branch, parent and move.
  The tented route is no mode of it: the `reset` verb's `RunE` in `websterCLI.resetCmd` stays unchanged and still asks `tenting.InCodeStore` before it enters `websterCLI.reset`.
- `TentedResetRefusal` returns `resetTented`'s two refusals, a target other than report-head and no broker, or `""`; the broker run and its envelope stay in the CLI.
- `PushesRecords` is `pushResetRecords`'s guard: no pusher, `SkipGit` or `SkipPush` pushes nothing.
- `ResetSyncFacts` holds whether the sync failed, whether its records commit landed, and the push's outcome: none run, pushed, handed over, or failed otherwise.
  `AnswerResetSync` returns the verb's answer after the sync: fail with the sync's way forward and push nothing, push then fail plainly,
  fail with the hand-over text and `push_error`, fail with `push_error`, succeed, succeed with `push_error`, or refuse on a hand-over.
  `websterCLI.reset` keeps the sync and push calls in today's order, pushing once the commit landed whether the sync failed or not, and builds each envelope as today.

`internal/webstercore/clireset_test.go` holds `TestCLIResetRules`, a tier0 table whose rows assert from literals:
each mode, both tented refusals and a brokered report-head, each push guard, and each sync answer.
They hold the rules `webstercli`'s `TestResetCmd_SyncFailureAndTheRecordsPush` proves over a stubbed `pushRecords`;
the CLI's reset flow keeps the real sync and push.
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** Three `websterCLI` reset methods switch on core answers with signatures and envelopes unchanged; only the `reset` verb and `ResetForTent` reach them.

**Commit:** 9: Move the CLI's reset mode and records-push choices into webstercore
