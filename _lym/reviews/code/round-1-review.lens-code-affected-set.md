```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each change in the diff forces outside the lines it touches.

**List: per change, the set found, covered or not**

1. **New `**After:**` label, `Card.After`, `Card.HasAfter`** (`parse.go`, `plan.go`).
   - Covered: `cardLabels`, the `parse.go` header, `checkCardFieldEmpty`, `plankit.renderCard` (renders it before Intent, the spec's order), `loom-plan-spec.md` field list, `loom-block-plan-cards.md` field order, `planparser/doc.go`, `TestParsePlan_CardFields` row.
   - Covered: `canonicalizeCard` and `normalizeCard` walk only Targets, Uses and Pairs, so an After id is never rewritten as a path. Checked from the doc at normalize.go:153-159.
   - Covered: `RewriteRefs` rewrites any `- \`x\`` bullet whose payload is a key of the substitution map. A card id such as `3-x` is never a ref key, so it is left alone.
   - Not covered: the weaver batch prompt. `weaverengine/render.go:202` `usedCardEntries` and `weaver-template-batch.md:53` show a batch agent only the cards whose targets its cards list under `Uses`. A card listed under `After`, whose result the card needs, is not shown. See F1.
2. **Retired `**Depends-on:**` message changed** (`validate.go` `retiredLabelMapping`).
   - Covered: no test asserts the old text (grep of `_test.go` for `Depends-on`/`dependsOnLabel` is empty), and the checks spec line 63 was updated.
3. **New checks `after-card-unknown`, `after-card-not-earlier`, `dependency-undeclared`.**
   - Covered: `loom-plan-checks-spec.md` lists all three with ways forward, `dependency-undeclared` marked *(loomshed)* and "Not run at dispatch".
   - Covered: `loom-plan-csharp-spec.md:78-83` lists only Go-reading checks, so the new language-agnostic checks need no entry there.
   - Covered: `loom-rubric-plan-review.md` says every check the spec lists is gate-enforced, so the new IDs join that set with no edit.
   - Covered: PATTERN-refusal-way-forward, since every Detail names a way forward. Tests are table rows, not one test per refusal.
4. **`uses-later-target` moved to `cardorder.go`.**
   - Covered: `fileLengthRatchet` lowered to 1425, which equals `wc -l validate.go`, per PATTERN-file-length.
   - Covered: `webstercli/cli_test.go` and `extends.go` mention the check ID, not the file, so nothing there goes stale.
5. **`DeclaresDependency` edge in `buildCardGraph` and `UnmetDependency`.**
   - Callers reached: `dagBatcher.Batch`, `runplan.PendingPartition` and `PendingPartitionKeepingBegun` (pending.go:27,58,71), `websterengine.rebaselineBatches` (rebaseline.go:205).
   - Covered: `batcher/doc.go` edge list and the `dag.go` doc.
   - Covered: the identity and cost batchers keep plan order, and an After entry must name an earlier card, so they need no change.
6. **`CheckBatchOrder` and `deriveEdges` After edge.**
   - Callers: `partition.go:26,62`, `rebaseline.go:160,216`.
   - Covered: the `sequence.go` header and the `deriveEdges` doc. `websterengine/doc.go:27-29` speaks of "a dependency edge" generically, so it stays true.
7. **Spec claim that `insert-card` and `remove-card` rewrite After ids** (`loom-plan-spec.md:76`).
   - Partly covered. `rewriteCardIDs` rewrites the id of every moved card on any line, so a moved card's entry inside backticks is rewritten.
   - An entry naming the removed card is not in `moves` (renumber.go:384-398). It is left as it was and reported in neither `RewrittenRefs` nor `ProseMentions`; `after-card-unknown` catches it at the next validation.
   - No renumber test holds an `After` bullet: grep of `renumber_test.go` for `After` finds only an unrelated variable. See F2.
8. **Code-review rubric stencils: `DependsOn`/`Produces` replaced by `After`.**
   - Covered: no live stencil or spec still says "derived, never authored" or names `DependsOn`.
   - Remaining hits are under `docs/research/`. They are measurement records, exempt under the prose rule's measurement-report exception, and not live instructions.
   - `loom-plan-spec.md:138`, "Dependency edges are derived", is now followed by the declared-edge paragraph, so it is not contradicted.
9. **Commit messages and departures.**
   - Three commits, no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: no assertion was loosened, since the `gates_test` change only adds fields and a default.
   - The directive declares no PATTERN changes, so "Declared PATTERN changes landed" raises nothing.

**Findings**

- **F1.** Severity LOW, class consistency.
  - Location: `internal/weaverengine/render.go:201-226` (`usedCardEntries`), `contracts/stencils/weaver/weaver-template-batch.md:53`.
  - Summary: the batch prompt's list of related cards takes only cards whose targets the batch's cards use. A card that an After entry names, whose result the batch's card needs (such as measured figures), is never shown to the batch agent. The new field orders the batches but gives the agent no pointer to the card whose result it needs.
  - Evidence: render.go:201-207, where the doc says "A used card is a plan card outside cards that targets a ref one of cards lists under Uses" and the loop reads `card.Uses` only. Template line 53: "These are earlier or later cards whose targets your cards list under `**Uses:**`".
- **F2.** Severity LOW, class consistency.
  - Location: `contracts/specs/loom-plan-spec.md:76`; `internal/planparser/renumber.go:384-398,466-490`.
  - Summary: the spec says the renumber verbs rewrite After ids "as they rewrite every card id". An entry naming the card `remove-card` drops is left as it was, and neither `RewrittenRefs` nor `ProseMentions` reports it. Nothing tells the agent running `remove-card` that the entry went stale, and `after-card-unknown` is the only thing that later catches it.
  - Also: no test in `renumber_test.go` drives an `**After:**` bullet through either verb, so the spec's claim has no test.
  - Evidence: `movedSlugs` builds `moves` from moved cards only (renumber.go:384-398). `rewriteCardIDs` rewrites only tokens `slugOf` finds in `moves` (renumber.go:466-470). `ProseMention` covers bare references only (renumber.go:67). Grep of `renumber_test.go` for `After` finds only `framedAfter`.

Tool calls:
1. Grep for every file naming `uses-later-target`/`card-field-overlap` and for stale "derived" or `DependsOn` wording repo-wide: the manifest held no check-ID registry or doc sweep.
2. Grep of contracts and PATTERN for card-field lists naming `Uses:`, of tests for the retired-label message, and of the batcher and webster package docs: needed to find stencils and tests the field change reaches.
3. Read of the `Uses` mentions in the weaver and webster stencils, `websterengine/doc.go:20-40`, `batcher/doc.go:85-100` and `planparser/doc.go` file pointers: to check those docs against the new edge.
4. Read of the refusal lines in `PATTERN-refusal-way-forward.md`, and grep of the specs for the loomshed context-check lists: the manifest had not read that background file.
5. Read of `loom-plan-csharp-spec.md:74-90`: to confirm its skipped-check list needs no new ID.

No throwaway repository created.
