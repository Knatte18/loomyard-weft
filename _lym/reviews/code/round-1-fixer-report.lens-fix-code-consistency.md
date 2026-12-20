```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set.

Findings whose set I left unchecked: none. F2 to F6 showed no missed member; the gaps below come from F1 and F7.

1. MEDIUM. `_lym/landing/summary.md`, "The verify gate (`loomshed.NewVerifyGate`) now takes a told parent merge (`loomshed.ParentMerge`)".
   - The F1 fix removed `loomshed.ParentMerge`; the type is now `verifytree.ParentMerge`.

2. MEDIUM. `internal/websterengine/doc.go:290-293` was not updated.
   - It says a budget-only run "stops the run with no fixer".
   - The gate now merges the parent first when the findings are behind their baselines, and arrives again if the tree moved.

3. MEDIUM. `internal/shedrecipe/recipe.go`, the `Env.Landing` doc rewritten for F7.
   - It names only the verify gate entry as a reader of `ParentBranch`.
   - The Webster and Weaver entries now read it too and bind a merge over it (`entries_simple.go:140`, `entries_weaver.go:74`, through `parentMergeOf`).

4. LOW. `internal/verifytree/doc.go:22-28` was not updated.
   - It says "A site halts on such a result with no rerun, bisection or fixer".
   - Some sites now merge and verify again first.
   - It also does not mention the package's new `ParentMerge` and `MergeForBaselines`.

5. LOW. `internal/mergeresolve/doc.go:1-3` and `9-14` were not updated.
   - The package doc says a conflict is resolved through an LLM session.
   - It does not mention that `Deps.RefuseConflicts` aborts instead.

6. LOW. Entry docs in `internal/shedrecipe` do not say the entries fill `MergeParent`.
   - The `websterEntry` and `weaverEntry` docs omit it.
   - `weaverEntry`'s line "Verify, Clock, Deliver and ParentBranch have documented nil defaults" sits beside an entry that now sets `MergeParent`.
   - The `WeaverDeps` field doc says the entry "fills the gate, config and ladder".

7. LOW. `internal/shedrecipe/seam_enforcement_test.go:53-54`.
   - The allowlist reason for `verifytree` names only the `PauseHold` type and the unrun-tests record.
   - `entries_gate.go` now also uses `verifytree.ParentMerge`.

Tool calls:
- grep of the package docs for budget and conflict statements: my context did not hold those `doc.go` files.
- grep for `Env.Landing` readers and test merge seams: my context did not hold the full set of sites.
- grep of `docs`, `pattern` and `PATTERN.md` for budget merge statements (no hits): my context did not hold them.
- grep of the `websterengine`, `mergeresolve` and `weaverengine` package docs: my context did not hold that text.

I created no throwaway repository.
