---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "failBatch reads the attempt's report itself before archiving it, instead of taking a new failBatchInput field. The proposed list of call sites (secret-path, card-not-done, amended) misses the correctness and evidence-failure paths (failOnCorrectness, failFromFindings in internal/websterengine/recordbatch.go), which also fail a batch over a report on disk. The carry also covers BeginBatch's re-begin (internal/websterengine/beginbatch.go), which replaces a record as recover-batch does, and it carries a waiting attempt's gate too."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1:** `BatchState.EarlierBatchGates` (`earlierBatchGates`) holds earlier attempts' red gates. A failed digest keeps its report's gate, or the recorded one when the batch was already terminal. `recoverSpawn` and `BeginBatch` carry the gates over. The summary section and the progress trail list them, and the Master template and `doc.go` say so.
- **F2:** the run-end row in `runlevel_test.go` asserts the batch gate section once, with batch 3's bullet.
- **F3:** commit `b675d3eb0` carries the `Root-Cause:` trailer.
- **F4:** the blast radius line in `_lym/landing/summary.md` is `implementers`.
- **F5:** took the finding's alternative. Every batch with such a gate is listed whatever its status, under a lead-in that no longer says the failures were left to the plan-level gate. Skipping non-done batches would have dropped the failed attempts F1 keeps.
- **F6:** the `NEEDS_PARENT` round-trip row carries a `batch_gate`.
- **F7:** `target_messages` is 0.54 (3.69k per target). The after estimates are 247k, 284k, 299k and 221k, in the calibration doc and the change description. I computed them from the doc's rounded columns, not from the run's recorded components.
- **F8:** the Master template's report-shape line names `batch_gate`.
- **F9:** the `MessageContext` and `TargetMessages` docs describe model calls.
- **F10:** `Run`'s doc comment names the batch gate section.
- **F11:** the previous-batch line names a gate only when it lists unrelated failures (`ReportBatchGate.RedOnUnrelated`).
- `_lym/landing/summary.md` also describes the carried gates and the new progress line. `lym loom validate-description` passes.
- A follow-up commit rewrote the added comments in `runplan/state.go`, `recoverbatch_test.go`, `runlevel.go` and `summary.go` that wrapped inside a sentence or ran too long, now one sentence per line under 120 characters. No code changed.

### Red checks

Each test below failed with its code broken, and the code was restored afterwards.

- `TestRun_DoneOutcome`: with the `AppendBatchGateFailures` call removed, "0 batch gate section(s)".
- `TestReport_RoundTrip`, NEEDS_PARENT row: with the Waiting branch's gate dropped, `BatchGate = <nil>`.
- `TestRecordBatch_ForgedTerminalRecordFails`: with the terminal branch's gate dropped, `Digest.BatchGate = <nil>`.
- `TestRecoverBatch_KeepsEarlierAttemptsBatchGates`: with the recovery carry removed, `EarlierBatchGates = []`; with the report read removed, the failed digest's gate was nil.
- `TestBeginBatch_Record`, waiting-gate row: with the re-begin carry removed, `EarlierBatchGates = []`.
- `TestBeginBatch_PromptFile`, no-unrelated-failure row: with the old condition, the prompt held `batch gate=`.
- `TestRenderBatchLists`, progress row: with the earlier-attempt line removed, the output differed.
- `TestState_RoundTrip`: with the field tagged `json:"-"`, the loaded state differed.
- `TestAppendSummarySections`, stuck-batch row: with only a done batch's current gate listed, the summary was `# S` alone.

### Verification

- Tier 0 passed on `websterengine`, `runplan`, `batcher`, `weaverengine`, `webstercli`, `contracts/...` and `cmd/lym` before the self-check.
- After the self-check fixes, tier 0 passed again on the first five of those packages.
- Tier 1 passed on `websterengine`: 165 passed, 0 failed, 175 skipped.
- After the comment rewrite, tier 0 passed on `websterengine` and `runplan`. Tier 1 was not rerun.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW (`wide` weight comments disagree with the F9 field docs): fixed.
- fix-proposal, LOW (run-end row name describes warning dedup alone): fixed.
- fix-consistency, LOW (the same `wide` weight comments): fixed, merged with the above.
- fix-consistency, LOW (change description stale on the previous-batch line and the progress trail): fixed.
- fix-consistency, LOW (`EarlierBatchGates` comment claims more than the code does): fixed.
- fix-affected-set, LOW (the same `wide` weight comments): fixed, merged with the above.

## Disputed

None.

## Deferred

None.

## Rulings

None.
