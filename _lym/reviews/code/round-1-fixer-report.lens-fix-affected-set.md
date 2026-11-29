```yaml
lens: fix-affected-set
outcome: reported
```

**Task:** fix-affected-set lens, rerunning each finding's search to check the fix covers every member.

**Findings left unchecked:** none (F1, F2 and F3 were each searched once).

**LOW** — `docs/dotnet-hub.md:141-143` (a sibling of the F3 line and of F1's new skip, left unchanged)
- **Summary:** "Parent-Align is then the one planned whole-solution run per task … Finalize carries that run from the green record when no commit landed between" no longer holds when Parent-Align itself carried over inert history.
- **Evidence:** in that case `recordInertCarried` now writes the entry with `CarriedFrom` (`green.go:510`). `covered` with `exactTree` skips it (`green.go:434`), so Finalize runs the tier whole although no commit landed between the two gates. The extended row in `scopes_integration_test.go` asserts this order: `parent-align` is carried, then `finalize` runs `./...`.
- **Scope of the gap:** the new line 117 says Finalize takes no inert carry, but lines 142-143 still promise the reuse without that exception.

**F1 set (writers and readers of the green record):** covered.
- The writers are `recordInertCarried`, which marks its entry, and `recordPass`, which records real passes.
- The readers are `covered`, which skips marked entries for Finalize, and `newestWholeAncestor`.
- `newestWholeAncestor` is called only from `carriesOverInert` and `diffBaseGroups`, and both exclude Finalize.

**F2 set (callers of `diffBaseGroups`):** covered. The go scoper, `noneScope` and `dotnetScope` all go through the changed condition, and no other site takes a green-ancestor base.

**F3 set (docs describing the inert carry):** only the LOW above. The other hits are research or benchmark records, or lines that stay true.

**Tool calls:**
1. Grep for green-record writers and readers: my context's search predated the edits and did not cover these call names.
2. Grep for callers of the ancestor-base and carry functions: needed to confirm the set after the edits.
3. Repo-wide grep of docs and yaml for carry descriptions: the output was too large and was only previewed.
4. Narrower rerun of that docs grep over `docs`, `contracts` and `internal`: my context held only `dotnet-hub.md` and a few lines of other docs.
