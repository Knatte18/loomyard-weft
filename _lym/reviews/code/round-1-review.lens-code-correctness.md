```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Per-function list**

- `batcher.dagBatcher.Batch`
  - Empty `cards`: the loop never runs and the call returns nil, nil. Correct.
  - One card over `Budget`: every candidate is marked `tooLarge`, so the card runs alone and its estimate is priced at its position. Correct.
  - `MaxCards=2` with five same-file cards gives {1,2},{3,4},{5}. Correct.
  - The selection order 1,3,2 is sorted to 1,2,3 before return. The estimate's order does not matter, because `peakAccumulator.add` gives the same total in any order (estimate.go:296). Correct.
  - `append(members[:len:len], next)` cannot alias `members`. Correct.
- `openingCard`: the lowest unplaced card always has every dependency placed, since every edge runs from a lower index to a higher one. The panic is unreachable. Correct.
- `bestCandidate`: same-score candidates resolve to the lowest index, the score is a count over a map so it is deterministic, and `tooLarge` cards are skipped. Correct.
- `buildCardGraph`, `sharesDependencyRef`, `conflictsWithEarlier`: refs are compared only after trimming and by exact string. Refs that overlap but are spelled differently make no edge. Wrong: finding 1.
- `targetFootprint`: `cardTargets` returns a fresh slice, so the `append` mutates no card (boundary.go:91). Correct.
- Batch order across a run: each batch opens with the lowest unplaced card, so the first-card numbers rise strictly from batch to batch. The docs claim the opposite: finding 5.
- Regrouping when a begun batch is recomputed after a stop: wrong, finding 2.
- `costParamsFromProfile` / `newDAGFromProfile`: a missing budget gives an error naming `profiles.mine.budget is missing`, and `max_cards: 1` is refused. Correct.
- `discussionparser.DecisionTexts`:
  - Empty path, missing file and a record without the section all return nil, nil. Correct.
  - An H4 heading stays inside the decision, because `"#### "` does not have the prefix `"### "`. Correct.
  - An added entry or a malformed H3 closes the decision before it, and a fenced `###` is skipped. Correct.
  - The decision that ends the section is closed at `end`, with trailing blank lines trimmed. Correct.
- `weaverengine.citedDecisions`: `\bD[1-9][0-9]*\b` matches "D2" but not "D1" inside "D12". Ids with no decision are skipped and added entries are appended. Correct.
- `journalText`: a missing file or an empty `""` path gives `none`, and whitespace alone gives `none`. Correct.
- `renderBatchCards` / `cardIndexEntry`: each card renders as its pointer plus its gate, its index entry and its fenced text. Correct as tested. A card holding a four-backtick fence would break the fence (NIT, not filed).
- `usedCardEntries`: a card in the batch is excluded, and a target is matched to a use by exact string. Same weakness as finding 1, for display only.
- `RenderBatchPrompt`: the batch gate is `AgentGateCall(card, ids...)`. A config with no `card` key refuses with `gates holds no key "card"`. A nil `in.Plan` would panic, but every caller sets it (run.go, producers_test). Correct.
- `runplan.validateReportFields` (reads): an entry without `path` or `holds` is refused. That refusal fails the whole attempt: finding 3. `lines` is never checked.
- `weaverengine.JournalEntry`: the four combinations are correct. A `holds` value containing newlines is not: finding 4.
- `record.endAttempt`: now passes `JournalEntry(*report)`, only when the report is non-nil. Correct.
- `strand.batchGateCall` / `batchGateSpec`: a nil `GateConfig` is refused with its way forward, and the result is one `batch` entry followed by `rowGates`. Correct.
- `resume.stoppedBatchGatePasses`: verify errors are wrapped, and both passed and skipped count as passing. Correct.
- `resumeAttempt` / `runBatch`: the `IsLastBatch` and `MapPartition` calls are gone, and the gate spec no longer depends on whether the batch is last. Correct.

**Findings**

1. **MEDIUM, design. `internal/batcher/dag.go:446-510`.** The dag's edges miss orderings that plan order used to guarantee, so a card can run in an earlier batch than a card it needs.
   - **Spelling.** `sharesDependencyRef` compares refs by exact trimmed string. Take card 2 with Create `internal/a/new.go` and card 3 with Edit `internal/a/new.go#Foo`. They make no edge (dag.go:491-510). If card 2 is `tooLarge` for batch 1, card 3 can still join batch 1, ahead of the card that creates its file.
   - **Undeclared reference.** Take card 2, which edits `p/f.go`, and card 4, which deletes `p/old.go#Old` that `f.go` still calls. They share no ref, so there is no edge. Card 4 can land in batch 1 and card 2 in batch 2.
   - The delete-order check exempts that reference precisely because "an earlier-numbered card rewrites the code first" (internal/planglyph/deleteorder.go:129, 307-315). It also reports only cards numbered higher, so the reorder goes unreported. Batch 1's gate then fails on package `p`, which is not its cards' code.
   - Evidence: dag.go:491-510, deleteorder.go:126-134, 307-315, and tools/plandag/graph.go:204-222, which matches overlapping member glyphs.

2. **MEDIUM, design. `internal/batcher/dag.go:312-376` together with `internal/weaverengine/run.go` `beginBatch` (the `existing.Cards` vs `fresh[0]` check).** A restart can be refused with a way forward that does not fit.
   - Every begin regroups the remaining cards from current disk sizes and the current plan.
   - After a stop, the stopped batch's own commits change the sizes. `loadCard` counts a Create target once it exists (estimate.go:327-345). A plan-review edit to a card's Uses or targets changes edges and scores; `reenter` explicitly lets such edits carry forward.
   - Either change can give `fresh[0]` different members, for example {2,4} where {2,5} was recorded. The begin then refuses with `reentryWayForward`, which says to "put the plan's card set back", even though the card set has not changed.
   - Identity batching could never produce this.

3. **MEDIUM, design. `internal/runplan/report.go:125-129`.** An optional, advisory `reads` entry that lacks `holds` makes `ParseReport` fail. The attempt's report then counts as unparseable, which is a failure. A batch whose cards are all committed and whose gates all passed then climbs to the next rung, typically Opus, and redoes the work, all over a journaling hint.

4. **LOW, design. `internal/weaverengine/journal.go:111-128` and `internal/runplan/report.go:125`.** Neither `holds` nor `lines` is checked to be a single line. A YAML block value such as `holds: |\n x\n## Batch 05-five, attempt 1` is written verbatim into `journal.md`. That writes a forged heading, so the later real append for that batch and attempt becomes a no-op (doc.go: "a heading already in it makes a second append a no-op").

5. **LOW, consistency. `internal/weaverengine/doc.go:50` (the "batch numbers ... need not ascend" line) and `_lym/landing/summary.md` (the "batch numbers no longer ascend" line).** Each dag batch opens with the lowest unplaced card (dag.go:388-397), so first-card numbers rise strictly across a run. The claim is false.

Tool calls:
- Read the `discussionparser` helpers `AddedDecisionTexts`, `sectionBounds`, `parseDecisionHeading`, `isAddedDecisionHeading` and `fencedLines`. Context held `DecisionTexts` only, not the helpers it calls.
- Read `cardTargets` and the `peakAccumulator`/`loadCard` tail. I needed to rule out slice aliasing and an estimate that depends on card order.
