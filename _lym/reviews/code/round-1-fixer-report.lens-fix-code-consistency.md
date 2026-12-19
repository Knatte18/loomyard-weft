```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 and F2 changes against their surroundings.

Sets left unchecked: none. I reran one search over the stencils, specs, overview and Go comments for statements of the bug-test rule, and used the parent's earlier wide grep for `Root-Cause` and red-first wording.

**LOW**: `contracts/stencils/darn/darn-fragment-bug-entry.md`, lines 7-8.
- **Summary:** line 7 now limits the test requirement to "a fix that changes code", but the imperative right after it is still unconditional.
- **Evidence:** line 8 reads "Write a test that reaches the bug through code the merge base already has, so it fails on the merge base and passes with the fix." Line 17 then says a prose-only fix "needs no test". F1's premise was that the test requirement applies without exception.

The other sites agree:
- `internal/loomshed/doc.go` and `docs/overview.md` already state the prose-only pass ahead of the general "no test holds" rule, and the new recipe comment follows the same order.
- `contracts/specs/loom-discussion-spec.md` names the prose-only case.
- `contracts/stencils/loom/loom-rubric-code-review.md` requires a `Root-Cause:` trailer that names the defect, without requiring a test, so the widened template fits it.

Tool calls (1):
- A grep of `contracts/stencils`, `contracts/specs`, `docs/overview.md` and the `loomshed` and `darnengine` sources for "no test", "bug entry" and "fails on the merge base". The context's earlier search did not match the "no test" or "bug entry" wording.

No throwaway repository was created.
