```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's edits to cards 3, 7 and 8 against the sibling text they touch.

Findings:

1. **LOW**, `07-webster-through-broker.md` line 36 (unchanged): "records webster's `RunResult` as the kind's answer".
   - The twin of the edited line 38 was left as it was. Line 38 now says the answer is the four snake_case keys and that `websterengine.RunResult` is not the decode type.
   - Line 36 still names `RunResult` as the recorded answer, so the card disagrees with itself.
   - Fix: reword line 36 to "records the kind's answer as `outcome`, `stuck_reason`, `batches_done` and `summary_title`".

2. **LOW**, `08-loom-through-broker.md`, the `doc.go` sentence near the end ("shedarbiter's names `Brokered`").
   - The fixer extended loomcli's `doc.go` sentence with the joined answer.
   - The new `Brokered` behaviour that `DeferredNote` and `SettleRulings` answer no note is not mentioned for shedarbiter's `doc.go`.
   - Fix: add "and that it silences the deferred-findings and ruling notes" to that sentence.

3. **LOW**, `08-loom-through-broker.md`, `**ImpactSummary:**` line: "shedarbiter's Deps gains one nil-by-default field Settle reads first".
   - `DeferredNote` and `SettleRulings` now also read it, and the line does not say so.
   - Fix: change "Settle reads first" to "Settle, DeferredNote and SettleRulings read".

4. **LOW**, `03-strandbroker-client.md` `**ImpactSummary:**` line: "the runner's ungated start one write".
   - It is still accurate. The edit list now names `Handler.brokeredRuns` where it named `Handler.facts`, and the summary says "BrokeredRun one field that only list fills", which still holds.
   - Not a defect.

No other stale cross-reference exists. The grep over the plan directory found no sibling card or overview text naming `tentedStart`, `Handler.facts`, `loomCLI.runBrokered`, `websterengine#RunResult` or the old live-driver refusal. The only hits outside cards 3, 7 and 8 sit in the `archive-20261211T200953Z` copy, which is a superseded snapshot.

`tentedStart`'s new signature agrees with lines 75 and 76, and the Edit list in card 8 carries the two new `Call` methods.

Throwaway repositories created: none.

Tool calls:
1. `grep` across `_lym/plan` for the old and new symbol names, to find twins in sibling cards that my context lacked.
