```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content to move out of or cut from the decision record and support log. I made no further tool calls.

**Findings**

1. **MEDIUM — Goal, "Today" table.** The table repeats D1's Before column (54,685, 34,584 and 466) and adds per-package figures no decision uses.
   - The only extra figures a decision uses are the engine's 7,714 comment lines, which D6's rationale already restates.
   - Evidence: the Goal table and D1's table both carry 54,685, 34,584 and 466.
   - Fix: cut the table from Goal and keep the before figures in D1 alone. The 40,442 pre-restructure figure can move into D1's table or rationale.

2. **MEDIUM — Open risks, second bullet.** This bullet is not a risk.
   - D9 and Scope's out-of-scope list already settle `fabric-branch-and-handle`, and the bullet restates D9's effect.
   - Fix: drop it. It could move to the support log if the deliberation is worth keeping.

3. **MEDIUM — Acceptance criteria D7 against D7's decision.** The record contradicts itself.
   - The criteria say "every remaining engine test is a broad tier1 test of a list item of D7".
   - D7 also keeps `TestEngineTests_StayWithinTheBuilderCallCap`, which is a tier0 AST scan, not a broad flow test.
   - Fix: name the cap guard as the one non-flow test that stays, in both D7 and the criterion. This is not a leanness point, but it surfaced while checking for duplicates.

4. **LOW — D1 rationale, the reachability arithmetic.** The paragraph listing per-group savings (comment lines −4.5k, runners 6–8k down to about 1.5k, and so on) is estimation narrative.
   - The completeness test applies, because it is the only per-group budget the plan writer gets. So keep one line of it, saying where the lines come from.
   - Fix: move the explorer estimates and the summing to the support log, or shorten them into a "Notes for the plan writer" hint.

5. **LOW — Auto-mode assumptions.** Three of its five bullets restate D7, D8 and D9 almost word for word, and the support log's question ledger records the same picks.
   - Fix: keep only the two assumptions that aren't decisions elsewhere (the package set counted, and 40,000 against 40,442), or reference the D-ids instead of restating them.

6. **LOW — Scope, in-scope list.** Each bullet paraphrases one of D2–D8 with its id, so the record states each design point twice.
   - Fix: shrink the in-scope list to short phrases with their D-ids. The out-of-scope list carries information found nowhere else, so keep it whole.

7. **LOW — Goal, the restated operator decisions.** The two operator decisions are quoted in Goal and enforced again in D7 and D8.
   - Fix: replace the quotation with one line naming the 2026-12-01 decisions as binding, since D7 and D8 already carry their content.

8. **LOW — Notes for the plan writer, third bullet.** `runRule`/`executor.go` and `pullSteps`/`pull.go` are already in `relevant.md`, which is the place for code pointers.
   - Fix: cut the bullet.

9. **LOW — D3 and D4 rationales, tallies.** "28 runner maps register 88 kinds", "ten separate runners each" and "363 call sites" are snapshots.
   - They work as motivation, but they belong in the support log's exploration findings, which already hold the 28/88/ten figures.
   - Fix: keep one qualitative clause in each rationale and leave the counts in the support log.

10. **LOW — D5 rationale, last sentence.** "The others are the rule-like code an explorer found in the engine beside them" tells how the design was found, not why. Fix: cut it.

**Not flagged**

- D4's rev-list experiment appears in both the record and the support log's Turn 2. The record copy is required by the rubric's unpinned-tool-fact rule, so it stays.
- The Constraints section restates PATTERN entries, but each line ties a PATTERN rule to a decision, so it earns its place.

No further tool calls made.
