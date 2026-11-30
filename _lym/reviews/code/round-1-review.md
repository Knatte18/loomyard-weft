---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/batchfail.go:150
    summary: A red batch gate judged unrelated drops out of the recorded state when a later step replaces the attempt's digest, so the intermittent failure Part 2 is about can again leave no trace.
    fix: "Keep every attempt's red gate the way renames are kept. (1) Add `EarlierBatchGates []ReportBatchGate` with json key `earlierBatchGates,omitempty` to `runplan.BatchState` in internal/runplan/state.go, beside `EarlierRenames`. (2) In `failBatch` (internal/websterengine/batchfail.go:150), set the new failed `Digest`'s `BatchGate` to the gate of the report being failed. Add a `BatchGate *ReportBatchGate` field to `failBatchInput` and pass `report.BatchGate` from the record-batch call sites: the secret-path, card-not-done and amended paths in recordbatch.go. Unverified: the full list of `failBatchInput` constructors; grep `failBatchInput{` and pass the gate wherever a report is at hand. (3) Where recover-batch carries `EarlierRenames` from the prior record (recoverbatch.go:444, `recordedRenames(prior)`), also append the prior digest's `BatchGate` to `EarlierBatchGates` when its result is failed and it lists unrelated failures. (4) Make `AppendBatchGateFailures` (summary.go) and `batchGateText`/`progressDigestLines` (render.go) also list each entry of `bs.EarlierBatchGates`. (5) Add a test row in which a first attempt's OK report over a red gate is failed and a recovery passes, and assert that the summary section still names the first attempt's failures."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/websterengine/runlevel_test.go:2176
    summary: No test covers run end writing the "Batch gates red on unrelated failures" section to summary.md; removing the `AppendBatchGateFailures` call from `appendRecordedSections` would fail no test.
    fix: "In the existing run-level summary test that counts the `## Audit warnings` section (runlevel_test.go around line 2176), add a row or assertion whose recorded state holds a done batch with digest `BatchGate{Result: failed, Unrelated: [\"pkg TestX: a timeout\"]}`. Assert that summary.md holds `## Batch gates red on unrelated failures` exactly once and the bullet for that batch, built from a literal. Unverified: how that test seeds state; reuse its state seeding as it stands."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "internal/runplan/report.go#validateBatchGate"
    summary: The board entry is labelled bug and Part 2 reports a defect from issue #314, but no commit in the review range carries a Root-Cause trailer.
    fix: "Add a commit to the range whose message carries `Root-Cause: the batch report had no field for the batch gate's result, so an OK report over a gate red on failures judged unrelated distilled into a done digest identical to a passed gate's, and nothing downstream could record it`. The commit that fixes another finding of this round may carry it; with none, use an empty commit."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius `webster` names less than the diff can break: the dag refit changes Weaver's batching (weaver.batch_profile is dag), and Weaver's reports go through the same changed parser and Distill."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the blast radius line to `**Blast radius:** implementers`, one word covering both webster and weaver."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/summary.go:92
    summary: AppendBatchGateFailures also lists a stuck batch whose FAILED report named unrelated failures, under a lead-in saying the batch left them to the plan-level gate, which is false for a stuck batch.
    fix: "In `AppendBatchGateFailures`, skip a batch whose `bs.Status` is not `DigestStatusDone`, so the section's lead-in holds for every bullet. Alternatively, keep such batches and reword the lead-in so it does not claim the failures were left to the plan-level gate. Pin the choice with a row in summary_test.go's batch gate cases; `gateState` builds only done batches today, so the row builds a stuck one."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/websterengine/report_test.go:62
    summary: The NEEDS_PARENT branch of Distill now carries BatchGate, but no round-trip row gives a NEEDS_PARENT report a batch_gate.
    fix: "In `TestReport_RoundTrip`, give the existing NEEDS_PARENT row `BatchGate: &ReportBatchGate{Result: BatchGateResultFailed}`. The row's existing `distill(got).BatchGate` assertion then pins the Waiting branch."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/weaver/dag-estimate-calibration-2026-11-30.md:158
    summary: The target_messages derivation does not reproduce from the doc's own tables. The stated remainder (peak minus start, read set, card text and four calls at 6.9k), fitted through zero on targets 40/41/41/17, gives 3.69k per target, or 0.535 calls, not 3.76k and 0.55. 3.76k results only if card text is not subtracted.
    fix: "In the fit section's target_messages bullet, either say this fit's remainder keeps the card text, so 3.76k follows, or recompute from the same remainder message_context used and state 3.69k and 0.54. If the coefficient changes, carry the change into internal/batcher/template.yaml's `target_messages` and recompute the after-estimate tables of both the doc and _lym/landing/summary.md."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/webster/webster-template-master.md:358
    summary: The Master stencil still says a fork's whole report is status, head_sha and renames, while the next line asks Master to name red batch gates, which come from the report's new batch_gate field.
    fix: "On line 358, add `batch_gate` to the listed report fields, so the line reads `their whole report is` followed by the backticked `status`/`head_sha`/`renames`/`batch_gate`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/batcher/estimate.go:105
    summary: The dag template now gives message_context the meaning of context per model call, the session's own output included, and target_messages the meaning of model calls per target. The Weights field docs still say one message's tool call and output, and messages per target.
    fix: "Reword the `MessageContext` doc comment to the context one model call adds, its tool call and output and the session's own output that stays in context. Reword `TargetMessages`'s to model calls per target a card names. Both should hold for every profile, since the wide and cautious values are meant as the same quantity."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/websterengine/runlevel.go:373
    summary: The doc comment of Run names the summary.md sections it appends from recorded state ("Audit warnings", "Plan rebaselined") but not the new "Batch gates red on unrelated failures" section.
    fix: "After the line naming the Audit warnings section, add: `Every batch gate that failed on failures its batch judged unrelated is appended to summary.md's \"Batch gates red on unrelated failures\" section when that file exists.`"
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/websterengine/beginbatch.go:177
    summary: digestSummaryLine renders `batch gate=failed unrelated=none` for any predecessor with a failed gate, though the implementer stencil says the entry appears only when the predecessor reported OK over a failed gate.
    fix: "In `digestSummaryLine`, add the entry only when `d.BatchGate.Result` is failed and `len(d.BatchGate.Unrelated) > 0`, which is the case the stencil's line 25 describes."
---

### [MEDIUM] A red gate judged unrelated is lost when its attempt's digest is replaced

**Location:** internal/websterengine/batchfail.go:150
**Issue:** `failBatch` rebuilds the digest with `Status`, `Reasons` and `Renames` but no `BatchGate`, so an OK report over a red gate that record-batch then fails loses its gate. Record-batch fails such a report on a secret path, a card not done or an amendment. `PersistRecoveryTerminal` (recoverbatch.go:858-859) stores only the recovery attempt's digest. Renames survive through `EarlierRenames` and `mergeRenames`, but batch gates have no counterpart. When the earlier attempt's unrelated failure does not reproduce in the recovery, the run's records lose it, which is the case the board entry's Part 2 describes.

### [MEDIUM] Run end writing the batch gate section is untested

**Location:** internal/websterengine/runlevel_test.go:2176
**Issue:** `AppendBatchGateFailures` is tested only on its own, in summary_test.go. The run-level tests assert only the Audit warnings section, so dropping the call from `appendRecordedSections` would pass. This is the goal's "show it in the run summary" path.

### [MEDIUM] No Root-Cause trailer for a bug-labelled entry

**Location:** internal/runplan/report.go#validateBatchGate
**Issue:** The answer key asks to fix a bug: the entry is labelled `bug`, and Part 2 is issue #314's defect. None of the range's four commits (203c59409, 7d4062544, c43d59406, ed0bd8ff4) carries a `Root-Cause:` trailer.

### [MEDIUM] Blast radius omits Weaver

**Location:** _lym/landing/summary.md
**Issue:** The only implementer that batches with the `dag` profile is Weaver (internal/weaverengine/template.yaml:7). The refit therefore changes Weaver's batches, not webster's. The report parser and `Distill` are shared with Weaver too (weaverengine/record.go:195). `webster` names less than the diff can break. The `two-way` door holds: `state.json` is a tolerant record, and the report stays an agent-written strict contract under PATTERN-tolerant-records.

### [LOW] Stuck batches appear under a lead-in that misdescribes them

**Location:** internal/websterengine/summary.go:92
**Issue:** The filter does not check `bs.Status`. `appendRecordedSections` runs on a stuck outcome too, so a stuck batch whose FAILED report named unrelated failures is listed under "left them to the plan-level gate".

### [LOW] Distill's Waiting branch carry is unpinned

**Location:** internal/websterengine/report_test.go:62
**Issue:** The round-trip rows give `batch_gate` only to OK and FAILED reports.

### [LOW] Calibration doc's target_messages figure does not follow from its tables

**Location:** docs/research/weaver/dag-estimate-calibration-2026-11-30.md:158
**Issue:** The remainders are 194.7k, 133.1k, 138.9k and 26.9k: peak minus start, read set and card text, less 27.6k. Over targets 40, 41, 41 and 17 through zero, they give Σxy/Σx² = 19397/5251 = 3.69k per target. The doc says 3.76k from "the same remainder". The after estimates (250k, 286k, 302k, 223k) and the message_context figure (604k over 87 calls) do reproduce.

### [LOW] Master stencil's report-shape line is stale

**Location:** contracts/stencils/webster/webster-template-master.md:358
**Issue:** It lists the fork report as `status`/`head_sha`/`renames` alone, while the summary clause beside it now depends on `batch_gate`.

### [LOW] Weights field docs no longer match the dag profile's meaning

**Location:** internal/batcher/estimate.go:105
**Issue:** The `dag` comments in template.yaml define `message_context` per model call, the session's own output included, and `target_messages` as calls per target. The shared field docs still describe a message's tool call and output.

### [LOW] Run's doc comment omits the new summary section

**Location:** internal/websterengine/runlevel.go:373
**Issue:** It names the recorded sections Run appends to summary.md and leaves out the batch gate section.

### [NIT] Previous-batch line shows a red gate with no unrelated failures

**Location:** internal/websterengine/beginbatch.go:177
**Issue:** A predecessor whose failed gate lists nothing renders `unrelated=none`, a case the stencil's line 25 does not describe.

## Rejected

- None of the lens findings was rejected. The code-scope lens raised none.
- Handler check: the `two-way` door holds. The diff adds a key to `state.json`, which older binaries read tolerantly, and to the agent-written report, which PATTERN-tolerant-records keeps strict by design.
- Handler check: the refit's effect on batching is stated accurately. Every after estimate exceeds the 200k budget, so the bench's batches would split, and a card over budget runs alone. The doc's Limits section records batch 1's −45k miss.
