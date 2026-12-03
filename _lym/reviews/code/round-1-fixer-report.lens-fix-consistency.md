```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its siblings, cross-references and twins.

1. **MEDIUM**: `_lym/landing/summary.md:33`, a sibling of the F2 change that was left unedited.
   - It still says "The destruction gate's broad test is unchanged and still covers containment, ownership, dirtiness and force through the verbs that destroy."
   - This round added the row `RemoveKeepsATaskBranchHoldingUnlandedWork` to `TestDestructionGate_RefusesOrActsPerCheck` (`internal/fabricengine/broadguards_test.go:161-179`, plus a new sentence in the test's doc comment), so "unchanged" is now false.
   - After editing, `lym loom validate-description` needs to run again.

2. **LOW**: `internal/fabricengine/doc.go` at line 501 and following (the F6 rewrite).
   - The new sentence "A runner that drops only bookkeeping stays with the concern that owns it" is stated as a universal rule.
   - `runMoveRecordRemove` is in `destroy.go` (about line 1838). It only calls `RemoveMoveRecord`, which deletes fabric's own move record; the destructive guard's reason for `moverecord.go` calls that "fabric's own move record … fabric-internal metadata, never operator content".
   - So a bookkeeping-only runner does live in `destroy.go`, against the new sentence. Saying such a runner "may stay" with its concern would hold.

I found no other disagreement in the rest of the change set.

Tool calls (1 of 6):
- One grep over the `doc.go` files, `PATTERN-fabric-core`, `PATTERN-fabric-boundary` and `summary.md`, plus `git status --short`, to look for twins of the changed claims. My context did not show those files' matching lines in their post-fix state.

I created no throwaway repositories.
