```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1/F2 change set for consistency with its surroundings (twins, docs, sibling callers).

**Findings**

- LOW — `internal/gatecli/cardtiers.go:4` (and `withEditedTiers` doc, `cardtiers.go:89`) still say a scope-own key takes tier1 "over the changed packages". The fix changed this to the packages that hold a changed test file, and the explicit-targets form now adds no tier1 run. `scope.go` and `stepsdoc.go` were updated but the header and `withEditedTiers` doc were not. Evidence: `grep` hit `cardtiers.go:4` "a --gate key of scope own takes it too, over the changed packages."
- LOW — `internal/gatecli/doc.go:240` was left unchanged and only partly agrees with the new behaviour. It sits under the "`own` takes `impactset.DeriveChangedTargets`" paragraph, and the next lines say a high-risk change widens the key. It still reads as if the unrun naming comes from that derivation. After the fix it holds for the whole, high-risk and explicit-targets calls too. Evidence: `doc.go:240-242`, against the new `stepsdoc.go:63-65`.
- LOW — `scope.go:112` (the `scope.changed` field comment) says the own key reads the change "for its edited tier and its unrun changed tests". That is still true, but the `changed` comment does not mention that the explicit-targets form now sets it too. The `scope` struct's `modules` doc ("per-module targets of a narrower scope") also does not say that a whole or targets scope can now carry modules that only serve the edited tier and the unrun naming.

No sibling-set gaps found for F1's own search. The paths that read the change are the `goPackagesScope` tail, covering the narrowed, whole and high-risk results, and the explicit-targets branch in `computeScope`. `--guards` over explicit targets is left out and is documented as a bound. `mergedModules` is still used. F2 adds a self-contained subtest, so no twin is stale.

**Tool calls**
1. `grep` over the repository's `.go`, `.md` and `.yaml` files for phrases naming the own key's unrun naming and "changed packages". I needed it to find stale doc twins outside the files in my context.
