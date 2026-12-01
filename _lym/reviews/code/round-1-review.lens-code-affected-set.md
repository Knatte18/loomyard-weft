```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed output, key, message or behaviour, find what reads or asserts it and report any member the diff leaves wrong.

**Affected set per change**
- **`report.signature_changes` field:**
  - The runplan `Report`, `Distill`, `Digest`, and the field's validation and tests are covered.
  - In Webster, the digest line, progress line, Master's digest list and summary instructions, and the implementer stencil are covered.
  - Not covered: the Weaver consumers. Weaver's `Distill` gives the field to the digest, but neither `JournalEntry` nor `verify.go` renders it.
  - Not covered: `failBatch` builds its failed digest without the field, and `recoverSpawn` carries no earlier attempt's signature changes.
  - Not covered: the "Fork-return contract" in the websterengine package doc.
- **ParseReport's second decode with quoting:** the parser and its test are covered. The stencil quoting guidance in Webster and Weaver is covered. The package doc in report.go is covered.
- **Fork-count warning text:** `ClassifyAttribution` and its doc are covered, and so is the one assertion in `recordbatch_test.go:186`. Nothing else asserts the text.
- **`--drops-create` unmatched refusal:** the decision help, the loomcli doc and the refusal tests are covered. `loom-discussion-spec.md:56-57` already says "spelled as the card spells it", so it stays consistent. `decision replace` cannot add a new entry (`CheckAddedEntriesSubset`), so it is covered.
- **`UnmatchedDropReasons` appended to `CardNotDoneError.Reasons`:** the Webster callers (`failCardNotDone`) and the Weaver caller (`record.go`, where it reaches `Cause`) are covered. The runplan doc is covered.
- **`BatchState.DoneCheckReport` and the re-check in recover-batch:**
  - Covered: `failBatch` clears the field, and the fresh records from `begin-batch` and `recoverSpawn` start without it.
  - Covered: the CLI help text and the websterengine doc paragraph.
  - Covered: the Master failure ladder, whose done rung handles the `rechecked` envelope.
  - Not covered: the "Digest persistence" paragraph of the package doc.
- **Way-forward texts** (`createTargetWayForward` when exhausted, `dropCreateStep`, `lastFailureClause`, the dead-end text): `TestFailCardNotDone_WayForward` is updated. The Master ladder rungs stay consistent with them.
- **Baseline-capture wording:** the Webster body stencil, which reaches the fork, recovery and card-fixer prefixes, and the Weaver batch stencil are covered. The Master's NEEDS_PARENT resume path is not covered (finding 3).
- **PATTERN declared changes:** the directive declares none, so there is nothing to check.

**Findings**

1. **MEDIUM, design.** Location: `contracts/stencils/weaver/weaver-template-batch.md:175-176` and `internal/weaverengine/journal.go:35`.
   - Weaver's stencil tells the agent that "Later batches and the run's review" read `signature_changes`. In Weaver, nothing reads it.
   - `JournalEntry`, which is how later Weaver batches learn of earlier ones, renders only `journal` and `reads`.
   - Weaver's verify and summary path, `internal/weaverengine/verify.go:377-380`, renders `Deviations` and `Departures` but not `SignatureChanges`.
   - So in Weaver the field ends in the persisted digest and goes no further. Evidence: `journal.go:35-53`, `verify.go:377-380`, `record.go:195`.

2. **MEDIUM, design.** Location: `internal/websterengine/batchfail.go:159-166` and `internal/websterengine/recoverbatch.go:425-447`.
   - The failed digest that `failBatch` writes has no `SignatureChanges`.
   - `recoverSpawn` carries `EarlierRenames` and `EarlierBatchGates` to the next record, but has no counterpart for signature changes.
   - A signature changed by a fork whose batch then failed and was recovered is therefore lost to the progress lines, the next batch's digest line and Master's summary. The amended entry asks that later batches and review receive it.

3. **MEDIUM, design (stencil wording).** Location: `contracts/stencils/webster/webster-body-implementer.md:67` (diff line 11).
   - The new text has a fork stop with `NEEDS_PARENT` "so your parent provides a checkout of the old code".
   - Master resumes a fork's NEEDS_PARENT by running `begin-batch <NN>` and forking "exactly as the loop runs it" (`webster-template-master.md:154`). The parent's reply is never rendered into the re-forked implementer's prompt.
   - Nothing therefore tells the re-forked implementer where the checkout is, and it meets the same stop again. Only the recovery path carries the answer, via `--answer`.

4. **LOW, consistency.** Location: `internal/websterengine/doc.go:226`.
   - "Digest persistence" says "nothing re-Distills a report". `RecheckFailedBatch` now re-Distills the archived report (`recheckbatch.go`, diff line 173).
   - The "Fork-return contract" paragraph (`doc.go:38-49`) lists `need`, `renames` and `batch_gate` but not `signature_changes`.

5. **LOW, consistency (commit messages).** Location: commit `76f06c2`.
   - The message says the field is rendered so that "later batches and the review stop trusting the card's declaration".
   - Only the immediately next batch receives it: `predecessorDigestLine` reads only `batches[idx-1]` (`beginbatch.go:208-213`).
   - The Weaver half reaches no batch at all (finding 1).

Tool calls:
1. Grepped specs and docs, the Weaver report consumers, the webstercli doc, the websterengine doc and the fork-count asserters, because the manifest held none of the consumers outside Webster.
2. Read `weaverengine/record.go:160-215` and the websterengine doc spans, to see how Weaver uses `Distill` and what the package docs say.
3. Grepped `drops-create` across contracts, plugins and docs, plus Weaver digest and journal readers and "re-Distills", because the spec and Weaver consumers were not in context.
4. Grepped Weaver for `Departures`, `Deviations` and `SignatureChanges` and read `journal.go:32-60`, to confirm Weaver renders no signature changes.

I created no throwaway repositories.
