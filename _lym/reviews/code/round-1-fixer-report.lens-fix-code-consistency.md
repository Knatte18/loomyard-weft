```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency self-check of this round's change set.

Sets left unchecked:
- **F5/F6 (stale test comments):** I did not rerun the search for other comments that name removed rows.
- **F8 ("one-pair" name):** `_lym/landing/summary.md` has no hit. The repo-wide grep output was truncated before any `internal/loomcli` lines, so leftovers there are unchecked.

Findings:

1. **MEDIUM. The F1 change and the new sentence in `_lym/landing/summary.md`: "Each step enters through a deps constructor, a `loomCLI` wiring member or a `lym loom` verb."**
   - The sentence is false for the tree-scope step, so F1's D9 set is not fully covered.
   - `internal/loomcli/wiringfamily_treescope_test.go:56` passes `darnVerifySource(location, recipeTrees(location, shedrun.RecipeDarn))` into `landingDeps`.
   - Both helpers sit below the wiring member `verifySource()`: `internal/loomcli/arm.go:419-422` returns exactly that call for a tree-scope recipe.
   - `wiringHardenerRecipe` already enters through `c.verifySource()`, so the step can do the same with a darn-recipe `loomCLI` whose `location` is set.

2. **LOW. The same summary sentence, two further direct calls I found in the reads family.**
   - `readsfamily_peers_test.go:98` calls `peersVerb(&amp;out, hubPeersDeps(callerLocation))`, the verb's body rather than the cobra verb.
   - `readsfamily_pairhub_test.go:109` calls `raddleCheckFor(location)`. It arguably counts as a deps constructor, since `raddlewiring.go:176` hands its result to the shed.

Outside the summary sentence, `landlocally_integration_test.go` still calls `landLocally` and `parentAheadByOwed` directly. D9 covers that file too, but the review did not name these calls and this round did not change them.

README compared with the base: the only word-diff hunk shown is the appended text, so the earlier outcome clauses are restored.

No throwaway repositories created.

Tool calls (6):
- Listed production helpers called by the `readsfamily_*` and `wiringfamily_*` tests; most of those files were not in context.
- `git grep` for stale names and figures; the other files were not in context.
- README word-diff against base; the base text was only partly in context.
- Traced where those helpers are called from; `arm.go` and the raddle and peers files were not in context.
- Repeated the stale-name grep and located `verifySource`; the first output was truncated.
- Read the `verifySource` member and the tree-scope test span; neither was in context.
