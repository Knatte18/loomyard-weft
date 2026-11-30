```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed shape, I listed what else reads or describes it and whether the diff left that place right.

**Per change: the affected set, and whether it is covered**

1. **`runplan.Report` gains `BatchGate`, and `ParseReport` validates it.**
   - Every `ParseReport` caller (`recordbatch.go`, `recoverbatch.go`, `reset.go`, `weaverengine/strand.go`, `weaverengine/journal.go`) passes the new key through. Covered.
   - Agent-written reports stay strict under `PATTERN-tolerant-records` ("Agent-written contract files stay strict"). Covered.
   - The implementer body stencil, which both the fork and the recovery prompt compose (`render.go:51-75`), asks for and defines `batch_gate`. Covered.
   - The Weaver batch stencil does not ask for the field. Because the field is optional, nothing breaks. Covered.
   - The Master stencil says forks' "whole report is `status`/`head_sha`/`renames`" (`webster-template-master.md:358`), which is stale. Not covered: F1.
2. **`Digest.BatchGate`, carried through by `Distill`.**
   - Callers: `recordbatch.go:573,634`, `classify.go:38`, `weaverengine/record.go:195`. Covered.
   - The Master stencil's digest field list and its description, and the bullet-list test in `template_test.go:469`. Covered.
   - `state.json` is a tolerant JSON record. Covered.
3. **`digestSummaryLine` adds `batch gate=failed unrelated=…`.**
   - The implementer stencil's previous-digest paragraph (line 25). Covered.
   - The new rows in `beginbatch_test.go`. Covered.
4. **`RenderProgress` and `progressDigestLines` add a `batch gate:` line.**
   - The doc comments of both functions. Covered.
   - The Master stencil's progress-trail paragraph (line 70). Covered.
   - `TestRenderBatchLists`. Covered.
5. **`appendRecordedAuditWarnings` renamed to `appendRecordedSections`, plus the new `AppendBatchGateFailures`.**
   - The only caller is `finishMasterDone`, and its comment was updated. Covered.
   - `summaryparser` reads `summary.md` and does not care which sections it holds. Covered.
   - The doc comment of `Run` lists the `summary.md` sections it appends ("Audit warnings", "Plan rebaselined") and leaves out the new one (`runlevel.go:373`). Not covered: F2.
   - The package doc `websterengine/doc.go` was updated. Covered.
6. **Refit of the `dag` profile's coefficients in `batcher/template.yaml`.**
   - The comments in `batcher/doc.go` were updated. Covered.
   - Templates that select `dag`: only Weaver (`weaverengine/template.yaml:7`). Covered.
   - No test pins the `dag` template values: `dag_test.go` uses its own `costWeights`, and `config_test.go` pins only `wide` and `cautious`. Covered.
   - No hub config overrides `dag`. Covered.
   - The docs/research README index entry was added. Covered.
   - The template now says `message_context` is what one model call adds, including the session's own output. The `Weights` field doc still says it is what one message adds through its tool call and output, and `TargetMessages` is still "messages per target a card edits" (`estimate.go:105,108`). Not covered: F3.
7. **Commit messages and departures.** No `Pattern-Departure:` trailer is in the range, the directive declares no PATTERN changes, and the diff touches neither `PATTERN.md` nor `pattern/`. Nothing to check.

**Findings**

- **F1.** LOW, consistency.
  - Location: `contracts/stencils/webster/webster-template-master.md:358`.
  - Summary: the Master stencil still says the forks' "whole report is `status`/`head_sha`/`renames`". Its next line now asks Master to name each red batch gate in the summary, so the stated report shape misses the `batch_gate` field that sentence relies on.
  - Evidence: `webster-template-master.md:357-359`; `webster-body-implementer.md:178-187`.
- **F2.** LOW, consistency.
  - Location: `internal/websterengine/runlevel.go:373`.
  - Summary: the doc comment of `Run` lists the recorded sections it appends to `summary.md` (audit warnings, "Plan rebaselined") but not the new "Batch gates red on unrelated failures" section.
  - Evidence: `runlevel.go:373-375`; `runlevel.go:1440-1462`.
- **F3.** LOW, consistency.
  - Location: `internal/batcher/estimate.go:105-109`.
  - Summary: the `dag` profile now treats `message_context` as the mean context per model call, including the session's own output, and `target_messages` as model calls per target. The `Weights` field docs still describe "one message… its tool call and the tool's output" and "messages per target a card edits", so the shared field's contract no longer covers the meaning the `dag` template gives it.
  - Evidence: `estimate.go:105,108`; `template.yaml` `dag` comments at lines 44-46.

**Tool calls**

1. A grep of docs, specs and comments for the report shape, the three-list progress wording and `dag` profile mentions. My context had no search beyond the code paths I had already read.
2. A grep for docs naming the `summary.md` sections, a read of commit `ed0bd8ff4`, and the `Weights` field docs. Needed to find other descriptions of the appended sections and the last commit's change.
3. A read of the doc comment of `Run` (`runlevel.go:362-380`) and the Master summary paragraph (`webster-template-master.md:350-362`). Needed to confirm both stale sentences in full.
