```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the F2, F3 and F4 fixes.

**Findings**

1. **MEDIUM**: `internal/planparser/targetdirs.go`, `refUnit`'s new `UnparsedGlyph` guard and `RefCovers`' new `cover == target` branch.
   - **Summary:** a plain directory cover no longer covers an unparsed target inside that directory. The new branch restores only the case where the cover itself is the unparsed ref.
   - **Case:** under `language: none`, card 1 edits `src/Core/Casing.cs#Draw` and card 2 deletes `src/Core`.
   - **Before:** the target had file scope `src/Core/Casing.cs#Draw`, in directory `src/Core`, so `RefCovers` returned true.
   - **Now:** `RefScope(target)` is not ok, so it returns false. `conflictsWithEarlier` then sets no `apart` mark in dag and no boundary in `renameBoundaries`.
   - **Effect:** dag still orders the two cards through the unparsed edge but may batch them together. The batchers that use `renameBoundaries` lose the split.
   - **Reachability:** `checkDirectoryTarget` skips plans with no glyph alphabet (`validate.go:491`), so the directory target is accepted.

2. **LOW**: `internal/planparser/targetdirs.go`, the same guard as it reaches `targetDir`, `CardPackages` and `gate test --card`.
   - **Case:** a `none` plan on a Go-scoper hub targets `internal/a/x.go#Foo`.
   - **Before:** the card's packages held `./internal/a`, since that directory holds `.go` files.
   - **Now:** the ref maps to no directory, so `cardPackages` (`gatecli/scope.go:937`) drops the package from the card's test scope.
   - **Limit:** this needs a `none` plan that spells Go symbols, which is unusual.

**Checked with no finding**
- **`seedByPath`:** an unparsed ref now gives an empty seed, and `importimpact.DeriveSeeds` runs whole on one. The old nonexistent `File` also ran whole, as a non-source extension.
- **`RefFile`:** same results as before for glyph and handle refs.
- **`clipBytes`:** on input made only of continuation bytes, `head` stops at 0 and `tail` at `len(text)`, with no panic.
- **Tests:** the parent's red-check runs show that the F2 subtest and the new `RefCovers` row each fail with their code removed.

No throwaway repositories created.

**Tool calls (all read-only)**
1. grep for `CardPackages` and seed field users: my context lacked the consumers of those results.
2. `gatecli/scope.go` span and grep for the scope functions: lacked `cardPackages`.
3. `scopekind.go`, `importscope.go` and greps: lacked how card scopes consume packages and seeds.
4. `goPackagesScope` and a search for the card derivation: lacked both.
5. grep for seed consumers and `importimpact/closure.go`: lacked where seeds are read.
6. `importimpact/derive.go` span: lacked how an empty seed is treated.
