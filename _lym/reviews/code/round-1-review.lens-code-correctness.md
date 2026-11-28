```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness review of every function and branch the diff changes.

**Per function or branch: the case I ran, and the result**

- **`internal/raddleparser/check.go:426-428`, `vocabulary`, the recipe-invalid branch:**
  - `"tapestry"`: matches neither `RecipeJacquard` nor `RecipeDarn`, so one `recipe-invalid` finding comes back. Its detail interpolates `jacquard` and `darn` in the right order: "neither jacquard nor darn; … jacquard is the recipe that builds from it; way forward: set the part's recipe to jacquard or darn, then run lym loom raddle-propose again". Correct.
  - `""`, the zero value: gives the same finding with `recipe ""`, and the profile check is skipped through the `else if`. Correct.
  - `"batten"`: gives the same finding. Correct.
- **`check.go:429-430`, the profile-unknown branch:**
  - `"jacquard"` with profile `"standard"`, where `Profiles["jacquard"]` is `["standard"]`: passes. Correct.
  - `"jacquard"` with `Profiles["jacquard"]` nil, which is a hub whose profiles hold no jacquard block: gives a `profile-unknown` finding saying the profile "holds no block for the jacquard recipe". That is correct, and the run profile template carries jacquard blocks under every profile (`internal/runprofile/template.yaml:23-84`).
  - `"darn"` with `"quick"`: passes, the case of the `DarnPartPasses` row. Correct.
- **`internal/raddleparser/proposal.go:30-32`, the constants:** `RecipeJacquard = "jacquard"` matches `shedrun.RecipeJacquard` (`internal/shedrun/seed.go:86`), so a filed part's recipe is one that batten's `childRecipeSupported` admits (`internal/battencli/wire.go:611`). Correct.
- **`internal/loomcli/raddlecontext.go:115-121`, the profile listing:**
  - Iterating jacquard and darn over `profiles.Names()` against `ProfilesByName[name][recipe]` fills `board.Profiles["jacquard"]` from each profile that holds a jacquard block. Correct.
  - With no profile names, both lists stay nil, and every part then gets `profile-unknown`. That is consistent with the check.
- **The filing path, `internal/loomshed/raddlefile.go`:**
  - `verify`, for a proposal approved before the change with a tapestry part: `Check()` returns `recipe-invalid`, so the reason is "the proposal fails its checks: recipe-invalid/part-a: … way forward: …". `sendBack` then clears the approval, raises the return count and returns Stuck to Raddle-Write. The approval is gone and nothing is filed, so no state is left inconsistent. Correct.
  - At the return limit, `sendBack` halts with the goto way forward. Correct.
- **`stageAndFile`, where the part's recipe reaches the board (`raddlefile.go:508`):** `RaddleEntry.Recipe = part.Recipe = "jacquard"`, and `boardengine/raddlefile.go:172-173` writes `fields["recipe"]`. `checkOfferedRecipe` refuses only arras, so jacquard is admitted. Correct.

**Findings:** none.

**Tool calls:**
1. `internal/runprofile/runprofile.go` (the `ByName` type) and `raddlecontext.go:100-125`, to confirm how the profile map is keyed and the loop's full body, which the diff hunk did not show.
