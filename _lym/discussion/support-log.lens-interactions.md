```yaml
lens: interactions
outcome: reported
```

Task: check every pair of decisions in the record that act on the same state, and report where one undoes or contradicts the other.

**Findings**

1. **BLOCKING, D13 `redo` against D15 (trailers) and D16 (`refresh`).** "The rewrite's base" is never defined.
   - After a `refresh`, the original fork point is no longer the right base. Restoring to it would discard the parent's merged changes, which breaks D13's bound ("discards only this rewrite's own commits") and D16's bound ("nothing of the parent's").
   - `finish --leave-out` (D17) uses the same undefined base.
   - Fix: define the base per file as the parent's version at the last merged parent tip.

2. **BLOCKING, D7 anchors against D16 `refresh`.** D7 says anchors stay valid "because the code does not change", but `refresh` merges parent code changes into files that do not conflict.
   - Token indexes then shift in every such file. Pending blocks address the wrong comments, and settled files hold new, unassigned comments from the parent.
   - D16 reopens only conflicted files.
   - Fix: re-derive anchors for every campaign file the merge changed, and give new or changed comments to pending blocks.

3. **BLOCKING, D11 and D10 step 3 (formatter) against D7 in a split file.** `settle` runs the formatter over the block's files before the proof. A formatter may re-indent or realign comments outside the block's anchors, or rewrap code tokens (ruff adds or removes trailing commas and parentheses). The proof demands an equal code stream and byte-identical other comments, so a correct worker is rejected.
   - Fix: in the text campaign, format only where the base file was already formatter-clean, or refuse formatter changes outside the anchors.

4. **MEDIUM, D14 fixing block and rename session against D4, D7 and D10.** Three kinds of work have no owner in the model: a "fixing block" for a red gate, D13's fixing block for listed errors, and the "one fresh session" for renames.
   - A gate failure can span areas, while a block belongs to one area under one lead that has already ended.
   - The rename session edits files across areas. D10's ownership check would reject those writes, and D4 names no such role.
   - D17 requires every area to have a passing verdict, but nothing says whether a verdict still stands after such edits.
   - Fix: define a closing block type the coordinator spawns, owning listed files over any area, with its own settle rule.

5. **MEDIUM, D12 pilot against D13 and D17.** Pilot blocks are "spread over the tree", while D7 says an area holds whole files. Pilot blocks are settled before areas exist, and the later `divide` "recalibrates what is still pending". The record does not say whether pilot files join their area, so they may never be sampled or may be redone by `redo <area>`, undoing work the operator approved.

6. **MEDIUM, D12 approval against D5 `set`.** `lead` refuses when "the model or skills" changed since the approval. D5 also lets `set` change effort (part of the spec), targets, the short-line limit and exclude patterns. A changed threshold moves long docstrings to Haiku with the approval intact.
   - Fix: list which settings void the approval, the 5-line limit included.

7. **MEDIUM, D12 approval against running leads.** Only `lead` checks the approval. A `set` during running leads makes unsettled blocks pending, claimed ones included, and `next` keeps handing blocks out under the unapproved model.
   - Fix: `next` checks the approval too, and `set` leaves claimed blocks alone.

8. **MEDIUM, D5 replanning against D7 and D13.** "The next `divide` replans them" can run while areas are live. Re-dividing changes block ids and may push an area past 60 blocks or move files between leads.
   - Fix: `divide` keeps area membership of files once an area has a settled or claimed block.

9. **MEDIUM, D8 against D10 for the "no edits" case.** D8 requires each skill to succeed "before the first edit". D10 says "A block nothing changed in settles without a commit", where no first edit exists. A worker that did nothing at all would settle as done. The record does not say whether the skill check still applies.
   - D15 cannot recover this case either: its durable fact is the commit trailer, and an uncommitted settle has none.

10. **MEDIUM, D15 trailers against D13 and D16 reopen commits.** A `redo` whose restore changes nothing, for example an area of no-change blocks, makes no commit, so nothing names the reopened blocks. A block then counts as settled again on the next read.
    - Fix: allow an empty commit for a reopen.

11. **MEDIUM, D17 whole-range proof against D16.** The proof runs "from the merge base with the parent to `HEAD`". That holds after a refresh. It fails if the coordinator hand-resolved a conflict in a non-campaign source file (D16 step 2 leaves those to it) or if excluded files changed. The record does not limit the proof to campaign files or say what a file outside the campaign must show.

12. **MEDIUM, D3 against D16 step 2.** D3 says the coordinator "edits no repository file itself", while D16 leaves other conflicts "for the coordinator to resolve", and D10 leaves unexplained dirty files for it "to deal with". D3 needs the exception stated.

13. **LOW, D9 against D10 retries.** "Highest growth seen" includes blocks that thrashed, so one outlier shrinks every later block for good. The rejection reasons added to a prompt also raise start context.

14. **LOW, D19 against D3 and D11.** `settle` runs `lint-comments`, whose new findings D10 step 5 applies. A block whose untouched long comment sits outside its anchors is fine, but in a split file the long pass's output is judged "against the base" while the short pass's settled lines are judged a second time. This is harmless but can reject a worker for another's line if the lint changes in between.

15. **LOW, D14 wave verdict against D13 verb.** `verdict` serves two meanings, computing from reports and recording a green gate on the coordinator's word. The second has no stated bound.

16. **LOW, Constraints against D8.** "a lead learns that a worker ended from Claude Code's own completion message" holds, but D15 depends on a claim recording the session's process. For pilot workers that is the coordinator's process, and D15's recovery triggers ("`next`, `settle` or `lead` call for the area") have no area in the pilot.

**Acceptance criteria**

- D16's criterion covers only the conflicted file, not finding 2's non-conflicted changed file.
- D13's criterion has no case for `redo` after a `refresh` (finding 1), which guards against losing the parent's changes.
- D15's criterion covers commit-then-crash but not the no-commit settle (finding 9).

**Pairs checked**

- D1/D17: held.
- D2/D14: held.
- D2/D16: held; the text task forks after the code task lands.
- D3/D16 and D3/D10: broken (12).
- D4/D7: held.
- D4/D14: broken (4).
- D5/D7: broken (8).
- D5/D12: broken (6, 7).
- D5/D15: held; settings are in the committed state.
- D6/D7: held.
- D7/D10: held.
- D7/D11: broken through the formatter (3).
- D7/D12: broken (5).
- D7/D16: broken (2).
- D8/D10: broken for no-edit blocks (9).
- D8/D12: held.
- D8/D15: held.
- D9/D10: weak (13).
- D9/D12: held.
- D10/D11: broken (3).
- D10/D13: held apart from the fixing block (4).
- D10/D14: broken for renames (4).
- D10/D15: held for commit-then-crash, broken for no-commit settles (9).
- D10/D16: held; `refresh` refuses while a block is claimed.
- D11/D17: partly broken (11).
- D12/D13: broken (5).
- D13/D14: weak (15).
- D13/D15: broken (10).
- D13/D16: broken (1).
- D13/D17: broken through the base (1).
- D14/D16: held; a refresh between waves is covered by the next gate, and the final one by step 3.
- D14/D17: weak (4).
- D15/D16: broken (10).
- D16/D17: partly broken (11).
- D18/D19 with D10: weak (14).
- D20/D4: held.

Tool calls: none.
