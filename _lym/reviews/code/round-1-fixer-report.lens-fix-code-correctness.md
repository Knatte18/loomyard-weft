```yaml
lens: fix-code-correctness
outcome: reported
```

Findings (fix-code-correctness):

**LOW — new error path in `profileRunSettings`** (`internal/orchcli/rolerequests.go`, the `DiscussionApprovalRow(recipe)` call under `if discussed`).
- **Summary:** a discussed task whose recipe is not one of the embedded recipes now makes `releasedRunSettings` fail with `task %q: ...`.
- **Evidence:** `parseEmbeddedRecipe` goes through `embeddedRecipeSource`, which refuses names that select no embedded recipe (`internal/loomrecipe/names.go:211-231`).
  Before the fix, `TaskProfile` with `discussed=true` only called `Block(LightProfile, recipe)`, which makes no such check.
- **Impact:** I did not verify whether the board already restricts `recipe` to embedded names. If it does, this is unreachable; if not, the new `releasedRunSettings` error takes down every orch role request for the beam.

**Checks that held**
- **Fix runs correctly:** a discussed `motif` task naming no profile resolves to `heavy`, so `review_ask_parent` is true. A discussed `arras` task has no Discussion row, so it resolves to `light`, so `review_ask_parent` is false.
- **Test fails without the fix:** the motif row failed when the fixer broke the line with `|| true`, as its gate run showed (`rolerequests_test.go:98`: got false, want true).
- **Arras row:** `DiscussedArrasTaskTakesLight` passes with or without the fix. It pins existing behaviour and does not guard F4, which is fine.
- **Callers:** the signature of `profileRunSettings` is unchanged, and its only caller is `releasedRunSettings`.

Tool calls: 1. I read `parseEmbeddedRecipe` in `internal/loomrecipe/names.go`, because my context did not show whether `DiscussionApprovalRow` refuses unknown recipe names.

No throwaway repositories created.
