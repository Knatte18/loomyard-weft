---
verdict: BLOCKING
findings:
  - id: F12
    severity: BLOCKING
    class: consistency
    location: docs/research/weaver/dag-estimate-calibration-2026-11-30.md:53
    summary: "The calibration doc names the batcher config keys it refits bare (`orientation`, `message_context`, `fork_messages`, `target_messages`, `test_file_messages`, `uses_messages`), against PATTERN-config-key-names, which requires a config key named in a doc or comment in full as `<module>.<dotted path>`."
    fix: "In docs/research/weaver/dag-estimate-calibration-2026-11-30.md's `## The fit` section, write each key in full: line 48 `batcher.profiles.dag.weights.orientation`, line 49 `batcher.profiles.dag.weights.message_context`, line 52 `batcher.profiles.dag.weights.fork_messages`, line 53 `batcher.profiles.dag.weights.target_messages`, line 56 `batcher.profiles.dag.weights.test_file_messages` and `batcher.profiles.dag.weights.uses_messages`. The profile is `dag` under `profiles:` in internal/batcher/template.yaml, and the module is registered as `batcher` in internal/configreg/configreg.go. The same bare form sits in the doc comment at internal/batcher/doc.go:104-105 (`Its orientation is`, `Its message_context is`): name the keys there in full as well, `batcher.profiles.dag.weights.orientation` and `batcher.profiles.dag.weights.message_context`."
prior:
  - id: F1
    status: resolved
    answer: "failBatch now reads the attempt's report before archiving it and keeps its gate, or the recorded digest's gate for a batch already terminal. BeginBatch and recoverSpawn carry recordedBatchGates(prior) into EarlierBatchGates, and the summary section and progress trail list them. I followed every failBatch caller (the secret-path, correctness, evidence, card-not-done and amended paths in recordbatch.go, and the suspect, card-not-done and amended paths in PersistRecoveryTerminal), recordWaiting and both record-replacing spawns. Each attempt's red gate lands either in the current digest or in EarlierBatchGates, never both, so none is listed twice. TestRecoverBatch_KeepsEarlierAttemptsBatchGates drives the fail-then-recover path through to the summary."
  - id: F2
    status: resolved
    answer: "TestRun_DoneOutcome's row now seeds batch 3 with a red gate and asserts that the section heading appears exactly once and that the literal bullet \"- `03-batch3`: pkg TestX: a timeout\" is present. Dropping AppendBatchGateFailures from appendRecordedSections fails both assertions."
  - id: F3
    status: resolved
    answer: "Commit b675d3eb carries a Root-Cause trailer naming the missing report field, which is the defect the diff removes."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "The lead-in now reads that an attempt of each batch judged its cards did not cause the failures. That holds for a stuck batch's FAILED report too, and summary_test.go has a stuck-batch row."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
    answer: "Recomputed from the doc's tables: remainder 604.0k over 87 calls gives 6.94k; less four calls at 6.9k, the zero-intercept fit on targets 40/41/41/17 gives 3.694k, which is 0.535 calls. The after estimates 247k/284k/299k/221k reproduce, and template.yaml and summary.md carry 0.54."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [BLOCKING] Calibration doc names config keys without their module

**Location:** docs/research/weaver/dag-estimate-calibration-2026-11-30.md:53

**Issue:** PATTERN-config-key-names says a config key named in a message, comment, doc or stencil is written in full, `<module>.<dotted path>`.
The doc's fit section names each refitted `dag` weight by its last segment alone, as in "`target_messages` is 0.54", a line this round's F7 fix rewrote.
These are keys of the registered `batcher` module, `batcher.profiles.dag.weights.*`, and the template's own comments already write them in full, as in `batcher.profiles.wide.weights.orientation`.
The key-name enforcement test (internal/configreg/keynames_enforcement_test.go) scans only Go string literals, so no mechanical gate decides this doc or the doc comment.
The same bare form is in internal/batcher/doc.go:104-105, added by the range's first commit, and the fix covers it too.

## Focus notes

- **Batch gate results across attempts.**
  Every path that replaces a batch's digest keeps each attempt's red gate exactly once.
  failBatch sets the failed digest's gate from the report still on disk, read before the archive moves it, or from the recorded digest when the batch was already terminal.
  It leaves EarlierBatchGates as it is.
  recordWaiting keeps the waiting digest's gate.
  BeginBatch and recoverSpawn build the fresh record's EarlierBatchGates from the prior record's carried gates plus its own digest's red gate.
  record-batch and PersistRecoveryTerminal then set only the current attempt's digest.
  So the state, and the summary built from it by recordedBatchGates, name each attempt's unrelated failures once.
  reset.go mutates no batch record.
- **Readers of recorded batch gates.**
  For a terminal batch that has not failed, the summary and the progress trail list the same red gates: the current digest's, and each EarlierBatchGates entry.
  They list them in a different order, but each progress line labels which attempt it is.
  Only the summary lists failed, waiting or in-flight batches.
  RenderProgress already shows a failed batch's status line alone and a waiting batch's need line alone, and the replacing record carries those gates forward.
  So this is by design, not a defect.
  The lead-in is true of every bullet, stuck and waiting batches included: each bullet's failures are ones an attempt judged its cards did not cause.
- **Run-end summary coverage.**
  Yes: TestRun_DoneOutcome's row "run end writes each recorded summary section once and warns no earlier finding again" fails if appendRecordedSections stops writing the section.
  It asserts the heading once and the literal bullet.
- `lym gate test ./internal/runplan ./internal/batcher ./internal/websterengine` passed at tier0: 1320 passed, 0 failed.
