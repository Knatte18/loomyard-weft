```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness self-check (fix-code-correctness lens) of the fixer's change set.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, the paragraph after "What changed". It still says "The destruction gate's broad test is unchanged and still covers containment, ownership, dirtiness and force through the verbs that destroy."
   - The F2 fix added the row `RemoveKeepsATaskBranchHoldingUnlandedWork` and a doc sentence to `TestDestructionGate_RefusesOrActsPerCheck` (`internal/fabricengine/broadguards_test.go:35`, `:161-179`).
   - "Unchanged" is now false, and the coverage list leaves out the branch-delete refusal.
   - The F1 and F6 edits to this file did not touch that sentence. If it is edited, `lym loom validate-description` needs to run again.

I found no wrong result or broken caller in the code changes:

- **F1:** only add sets `Unrecorded`. Reconcile's lock restore still records its entry.
- **F3:** `removalGoesPast` is false for the records tag, the records commit and every code-store step. When the records root stays unresolved, `weftBranchExists` returns false at the post-removal read (`weftwiring.go:79-86`), so `SiblingBranchLeft` comes out the same as it would after a failed records removal.
- **F4:** `runAdd` fills `SkipPush`. Reconcile's resolve leaves `Local` unset.
- **F5:** both callers of `discardRead.run` pass the same `rec` and `sleep` values as before.
- **Tests:** the new removal rows, the moved prune row and the new gate row were each shown to fail with their code broken. The moved prune table's `wantNext == nil` rows match the `Answer{}` that `Prune` returns.

Tool calls (1 of 6):
- One grep of `remove.go`, `weftwiring.go` and `housekeeping.go` for the `FieldRemovedPair` read and `weftBranchExists`. My context did not show what the engine reads after F3 skips the records removal.

I created no throwaway repositories.
