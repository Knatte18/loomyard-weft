```yaml
lens: leanness
outcome: reported
```

Task: review the decision record for content to move or cut, plus anything else noticed.

The entry itself asks for the figures, per-package kept and cut lists, broad tests, parts, order, the before/after example and the comparison with the good cuts. I therefore do not flag those.

**Findings**

1. **MEDIUM, D3 kept table, last row.** The row mixes "cheap tables and guards" with the critical-risk list.
   - `TestResolvePullRequest`, `TestGateHaltKind`, `TestHandsBack`, the report parsers and the config defaults have no risk letter, yet they sit under "trimmed to rows that guard a risk".
   - D2 already allows them ("may stay; they cost little"), so the row contradicts its own heading.
   - Fix: move it to a separate line, "May stay under D2".

2. **MEDIUM, D11 and Acceptance criteria.** The criterion "the operator has approved this record before any part is filed or built" is not something a reviewer of a landed change can check.
   - The Goal already states it in bold.
   - D11's own sentence on who files the parts does not repeat the approval.
   - Fix: put the approval rule in D11 as a decision, and have the criterion check something visible in the change, such as the part's name and its waits.

3. **MEDIUM, D12 against D2 and D11.** "The writer cuts further, or reverts that package's change and says why" is an escape that can end with a part landing nothing.
   - Its bound is unstated for L1 and T1, whose later parts (L2 to L5, T2) depend on them.
   - Fix: say what the dependent parts do if the first part is reverted, or drop the revert option for first parts.

4. **LOW, D1 rationale.** The bullet "`302bda682` also used staged 'which read next' loops… That part of it is not copied" repeats D1's rule against such loops.
   - Its new content is only the comparison, which the entry asked for.
   - Fix: shorten it to one clause in the table's lead-in.

5. **LOW, D3 step 5 paragraph.** The measurement method ("from the cost line of a `lym gate test` run of each on 2026-12-22, the shared hub template built in both") duplicates Turn 3 of the support log.
   - The two figures are needed to support the budget claim. The method is not.
   - Fix: keep the figures and the date, and cut the rest.

6. **LOW, D8 rationale.** "The first try wrote about 1,400 lines of flows and rig here and left most of the per-operation files standing" restates D1's third bullet for one package. Cut it.

7. **LOW, D10 rationale.** The sentence listing `settleClaim`, the batch rules, the push classification and the removal verdict as already pure is partly deliberation about rules not chosen.
   - It overlaps D4 ("which is already pure").
   - It does carry one constraint: do not extract these.
   - Fix: keep it as a short instruction, or rely on D1's "Exactly one rule moves".

8. **LOW, Auto-mode assumptions.** "Tests at tier0 are cut for their lines alone, since they make no git calls" restates D3's rationale and is a fact, not an assumption. Cut it.

9. **LOW, Constraints, last bullet.** "still hold tent rows today, which are not counted as this cut's work" repeats Scope's "treats them as gone".
   - It also conflicts slightly with the figures table, whose baselines include those lines.
   - Fix: delete the bullet and add to "Figures today" that each part measures its own before figures after the tent tasks land.

10. **LOW, Notes for the plan writer, first bullet.** "Its reasons for keeping are the standard this record rejects" repeats D1 and D2. Keep only the pointer to the file.

11. **LOW, D7 table, row "Health, hub workspace…".** "delete, or one table per rule nothing else reaches (D2)" leaves the choice open where D2 already decides it. "D2 decides: delete what another test reaches, else one table" says the same without the alternative.

**Not leanness, noticed in passing**

12. **MEDIUM, D10 "Stays".** "Its stops are held by steps 4 of D3 and the dirty-parent step the flow has today" is not true for every stop.
    - `syncParent` also stops on a parent mid-merge and on a refused fast-forward. Neither is in D3's steps or in the existing dirty-parent step.
    - D3's kept table does not name `TestFinalize_LockFirstAndFastForward`, which holds both today.
    - Fix: name the kept rows, or state that those two stops go untested. The same sentence has a typo, "steps 4".

13. **LOW, support log, Turn 6.** "Recorded below once the forks return" is a placeholder to replace with the lens record.

14. **LOW, line length.** `awk` output already in context shows about 20 non-table lines over the 120-character limit, for example lines 5, 87, 105 and 471.

**Checked and found to belong:** the D1 comparison table, the D9 list, the D10 snippets, the D11 table, the D8 surviving rows, and the D4 and D5 "Goes" lists. Each is asked for by the entry or needed by the part writers. I found no rejected alternative argued at length in the decision record, apart from the brief "Moving the anchor refusals into the core is not done" in D5, which works as an instruction.

Further tool calls: none.
