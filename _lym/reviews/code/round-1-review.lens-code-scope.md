```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the board entry and the `Added after Discussion` entries.

**Per change: the decision it traces to**
- C1. `internal/raddleparser/proposal.go` replaces `RecipeTapestry` with `RecipeJacquard` and adds a doc line. Traces to D6 (vocabulary is jacquard or darn) and to the Exports point.
- C2. In `internal/raddleparser/check.go`, `vocabulary` makes a tapestry part `recipe-invalid` and its detail names jacquard and gives the way forward. Traces to D6 (a tapestry part is `recipe-invalid` with a detail naming jacquard).
- C3. In `internal/loomcli/raddlecontext.go`, the profile listing loops over jacquard and darn. Traces to D6 (the raddle context's profile listing).
- C4. `contracts/specs/raddle-proposal-spec.md` changes the recipe field line, adds a filed-with-record line, and changes the cells line, the `recipe-invalid` line and the example JSON. Traces to D6 (the spec says jacquard); the example JSON and the cells line are forced by it.
- C5. `contracts/stencils/loom/loom-rubric-raddle-review.md`, "a `jacquard` part". Traces to D6 (the rubric).
- C6. `contracts/stencils/raddle/raddle-template-agent.md` changes the two part-recipe lines and adds a never-tapestry line. Traces to D6 (the stencil). The shape line at line 21 keeps tapestry, as "the tapestry shape keeps its name" asks.
- C7. The fixture and constant updates are forced by C1. They are in `raddleparser/fixture_test.go`, `raddleparser/check_test.go` (the SlugFiledTwice row), `loomshed/raddlecheck_test.go`, `loomcli/raddleverbs_test.go` and `loomcli/raddlecontext_integration_test.go`.
- C8. The new `TestCheck` rows (TapestryPartIsRecipeInvalid, DarnPartPasses) and the `TestCheck_DetailNamesTheWayForward` row trace to the D6 acceptance criterion: refuses tapestry, accepts jacquard and darn.
- C9. The recipe assertion in `loomshed/raddlefile_test.go` and the jacquard parts plus recipe assertion in `boardengine/raddlefile_test.go` (commits 4a993c5 and 46d362f) trace to D6: "filing copies the part's recipe, tested with a filed jacquard part".
- C10. The jacquard line in `internal/heddleengine/glossary.md` traces to D10 and matches the line D10 gives word for word.
- C11. In `docs/reference/weaving-glossary.md`:
  - The jacquard weave row (Taken) and the jacquard machine row (Close) trace to D10's jacquard row.
  - The tapestry row and the tapestry loom row say "motif followed by jacquard" and trace to D10.
  - The raddle row's "each part under jacquard or darn" is forced by D6.
- C12. In `docs/overview.md`:
  - The served-recipes list (1138) and the Run-Shed list (1989) trace to D10's recipe mentions.
  - The batten recipe list, the new tapestry two-block line and the new jacquard line (1714–1719) trace to D10 and the title's "tapestry's two blocks".
  - The raddle line's "each part under `jacquard` or `darn`" is forced by D6.
  - Rewriting the Seed-Child admission sentence (1796) and dropping "which serves both recipes" are forced: once jacquard is in the list, "both" is false.

**Per decision: the changes that build it**
- D6, vocabulary: C1 and C7.
- D6, tapestry part refused with a jacquard detail: C2 and C8.
- D6, stencil, spec, rubric and context: C3, C4, C5 and C6.
- D6, tapestry shape keeps its name: holds. Shape lines are untouched (spec lines 23, 67, 77 and 113; stencil line 21).
- D6, filing copies the recipe, tested with a filed jacquard part: C9. The production filing code is unchanged; `loomshed/raddlefile.go:508` already copies `part.Recipe`.
- D10, the glossary line: C10.
- D10, the weaving-glossary jacquard row and the tapestry row: C11.
- D10, the overview's recipe mentions: C12, partly (see F1).
- D10, the recipe-header step: already landed in jacquard-recipe, so nothing is owed here.
- D11, no `heddle.json` and no nickname line: holds. No file in the diff touches either.
- Exports (`RecipeJacquard` beside `RecipeDarn`, `RecipeTapestry` gone): C1. No `raddleparser.RecipeTapestry` reference is left; the remaining hits are all `shedrun.RecipeTapestry`.
- Added entry (arbiter), jacquard stays one recipe: holds. The diff adds no plan or build recipe.
- Added entry (arbiter), nickname written after landing: holds, as D11.
- Added entry (parent), nickname written after landing: holds.
- Added entry (parent), no motif-run clear: holds. The diff adds no batten or motif-run change.

No change in the diff is unrequested scope.

**Findings**

- **F1.** Severity LOW, class `scope`, location `docs/overview.md:1641` and `:1646`.
  - Summary: two of the overview's recipe lists still leave jacquard out. They are the `lym shed` arming list ("arms `tapestry`, `darn` or `batten`") and "Tapestry and darn have a bootstrap verb". D10 asks the overview's recipe mentions to name jacquard where they list recipes.
  - Evidence: `internal/shedcli/table.go:59` gives `shedrun.RecipeJacquard` an entry with `BootstrapVerb: loomcli.BootstrapVerb`. `docs/overview.md:1641` and `:1646` (read in the manifest) still list only tapestry, darn and batten.
  - These two lines were already stale for motif, pawl, sampler and the rest, so they may be outside what D10 means by "recipe mentions"; the handler should weigh that.
  - I did not raise line 1421 (the fixer-escalate list): which recipes set `EscalateJudgedFirst` is not in my context.

Tool calls:
1. A grep for `EscalateStopPrefix` in `internal/` and for `jacquard` in `docs/overview.md`. The manifest did not show which overview recipe lists already name jacquard, or which recipes the escalate halt covers.
