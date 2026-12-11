```yaml
lens: leanness
outcome: reported
```

Leanness lens on the decision record and the support log: what to move or cut.

1. **MEDIUM — D2, the "standing rules" bullets.** This is mostly deliberation: why no cell is needed for raddle release or follow-up notes.
   - Evidence: the raddle bullet repeats the Constraints bullet on commit 4b3bfd58d, and Scope Out already names `raddle-files-rel-followup-772b50`.
   - Fix: keep the one requirement in the block, that the orch role says one approval of a note covers making its task and releasing it, as a sentence in D2 or D10. Move the mapping itself to the support log.
2. **MEDIUM — D10 Rationale.** It argues against a rejected alternative.
   - Evidence: "Baking resolved cells into the role at launch would go stale…" duplicates the support log's rejected alternative "Rendering the resolved cells into the orch role at launch". The spec keeps rejected alternatives out of `## Decisions`.
   - Fix: rest the rationale on the positive claim, that a row id ties the prose to the resolved cell and keeps the prompt level-free, and drop the launch-render sentence.
3. **LOW — D2, the list of rows that stay `operator` at `halts`.** "No other cell moves" already says it, and the shipped table is the source.
   - Evidence: some fifteen row ids restate unchanged cells, and the clause "So do `release-draft`…, which make or release work the operator has not approved" duplicates the support log's rejected alternative.
   - Fix: cut the list, or keep only the sentence on `full`'s three remaining operator cells.
4. **LOW — D3, last paragraph.** "Rows the orch settles routinely … report nothing" with its reasons is a rejected alternative in Decisions.
   - Evidence: the support log already has "Reporting every orch call", and the reporting set is defined by the rows that gain `reports`.
   - Fix: cut the paragraph.
5. **LOW — D11 Rationale.** "A page of its own keeps the long table out of the README" is the rejected README-section alternative.
   - Evidence: the same point is in the support log's Rejected alternatives.
   - Fix: cut the sentence.
6. **LOW — Constraints.** Several bullets restate rules every agent gets in its prompt, with no design-specific content.
   - Evidence: the PATTERN-test-speed bullet only says "tests are few and broad", and the PATTERN-config-key-names bullet restates the entry.
   - Fix: cut them.
7. **LOW — Constraints and Open risks say the same thing about `escalation-forward-settled`.**
   - Evidence: Scope Out, a Constraints bullet and the Open risks bullet all name it, and the Constraints bullet repeats the risk's file overlap.
   - Fix: keep the Scope Out line and the Open risks line, and cut the Constraints bullet.
8. **LOW — Goal against Scope.** The Goal's last three sentences preview overrides, enforcement and the overview, which Scope In and D7, D8 and D11 state.
   - Evidence: the Goal sentences "Each row says whether code or text enforces it…" duplicate Scope In.
   - Fix: trim the Goal to the meaning of the levels and the single overview.
9. **LOW — Notes for the plan writer, first bullet.** The PATTERN-config-layers background update is a requirement, and Constraints already states it.
   - Evidence: the Constraints bullet "The PATTERN background lists it with the per-task beam settings" duplicates this note.
   - Fix: keep it in one place, Constraints.

Two points outside my lens, for other lenses:
- D8 classifies `beam.autonomy_cells` as Guard while `beam.autonomy` stays CategoryNone, so the orch can still change the level itself through `--layer local`. The record leaves that asymmetry unstated.
- The support log's turn 1 states a tally ("22 orch-facing rows"), which is a perishable specific.

Tool calls: none.
