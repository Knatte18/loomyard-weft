```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens — everything outside the changed lines that the diff's changes force.

**Per change, the affected set and whether it is covered**

1. **`raddleparser.RecipeTapestry` removed, `RecipeJacquard` added** (`internal/raddleparser/proposal.go:30-32`). Covered.
   - Callers in Go: none left. The remaining `RecipeTapestry` uses are all `shedrun.RecipeTapestry`, a different constant.
   - Fixtures (`fixture_test.go`, `loomshed/raddlecheck_test.go`, `loomcli/raddleverbs_test.go`) are updated.
   - The `envkit` raddle fixture (`internal/testkit/envkit/envkit.go:373`) uses an empty `BoardContext` and names no recipe.
2. **The `recipe-invalid` detail text** (`check.go:427`). Covered.
   - No test or doc asserts the old wording "neither tapestry nor darn"; a search over `internal`, `contracts`, `plugins`, `cmd`, `tools` and `docs/reference` found none.
   - The spec line at `raddle-proposal-spec.md:103` is updated, and `TestCheck_DetailNamesTheWayForward` pins the new text.
3. **The profile listing in `raddleBoardContext` now keys jacquard.** Covered.
   - `runprofile/template.yaml` holds a jacquard block in every profile (lines 23, 31, 48, 66, 84).
   - `raddlecontext_integration_test.go` is updated.
4. **The part recipe filed as jacquard.** Covered for batten and the board.
   - Batten admits it: `battencli/wire.go:611`.
   - The board does not refuse it: `boardengine/store.go:557` refuses only arras.
   - The shed table arms it: `shedcli/table.go:59`.
   - **Not covered:** the agent guidance in `plugins/ly/skills/board-policy/SKILL.md:51` (F1 below).
5. **Prose naming jacquard as the part recipe.** Covered in the raddle stencil, the proposal spec and the raddle review rubric. The tapestry shape mentions (`raddle-template-agent.md:21`, `raddle-proposal-spec.md:23/67/77/113`) rightly keep tapestry.
   - **Not covered:** the recipe list of a batten inner run in `contracts/orchrole/orch-role.md:46` (F2).
6. **The recipe lists in `docs/overview.md`.** Lines 334, 339, 873, 1138, 1711–1717, 1793–1796 and 1986 carry jacquard.
   - **Not covered:** line 1421, the escalate-halt list (F3).
   - Lines 357 (lenses), 1641 and 1646 (shed arming) list older subsets that were already stale for motif, pawl and the rest, so jacquard is not the gap there. No finding.
7. **Glossaries** (`heddleengine/glossary.md`, `weaving-glossary.md`). They have no Go readers, and their claims match the tapestry and jacquard recipe headers (`tapestry-recipe.yaml:5-6, 30-38`; the jacquard recipe header). Covered.
8. **Commit messages and departures.**
   - No `Pattern-Departure:` trailer, and no PATTERN changes are declared.
   - The `Loosened-Check:` trailer on 46d362f7f covers a recipe assertion that did not exist at the review base. That assertion was added in 4a993c59b; base `TestFileRaddle` held none (`git show edf9502b3:internal/boardengine/raddlefile_test.go`, only line 64's `Recipe: "darn"` fixture). So nothing is loosened against the base. The trailer is unneeded but accurate. No finding.
9. **PATTERN rules.**
   - `PATTERN-refusal-way-forward`: the detail carries `way forward:`. Its step, `lym loom raddle-propose`, is no denied form.
   - `PATTERN-code-conventions`: the recipe names come from constants, not literals.
   - Both covered.

**Findings**

- **F1 — MEDIUM, consistency.** `plugins/ly/skills/board-policy/SKILL.md:51` says "Raddle chooses each part's recipe, tapestry included, and that choice stands". After this diff a raddle part can only be jacquard or darn: `check.go:426-427` refuses tapestry. The orch's board policy now describes a recipe raddle can no longer file. It should say jacquard, or "jacquard or darn". Evidence: `plugins/ly/skills/board-policy/SKILL.md:51`, `internal/raddleparser/check.go:426`.
- **F2 — LOW, consistency.** `contracts/orchrole/orch-role.md:46` says "That inner run is a tapestry, motif, raddle, darn, sampler or hardener, as the entry's `recipe` says". Batten admits jacquard (`battencli/wire.go:611`), and every plan-needing part raddle files now runs jacquard, so the orch role's list of inner runs leaves out the most common recipe a raddle part runs. Evidence: `contracts/orchrole/orch-role.md:46`.
- **F3 — LOW, consistency.** `docs/overview.md:1421` says "On a loom run, tapestry, darn, pawl or sampler, a fixer's escalate halts with `EscalateStopPrefix`". Jacquard runs tapestry's Finalize and fixers too: `landingshed` keys on rows, not recipe names, and holds no recipe references. D10 asks for jacquard in the overview's recipe mentions; this list lacks it. Evidence: `docs/overview.md:1421`, `internal/landingshed` (no recipe refs).

**Tool calls**

1. A search over `internal`, `contracts`, `plugins`, `cmd`, `tools` and `docs/reference` for the old detail wording and tapestry recipe literals, plus `envkit.go:360-395`. My context lacked any test or fixture reading the changed detail, and the envkit raddle fixture.
2. A search of raddle-related doc.go files, stencils, specs, plugins, orchrole and docs for remaining tapestry mentions. My context lacked the plugins skills and the doc.go files.
3. A read of `board-policy/SKILL.md:40-58` and `orch-role.md:40-50`, plus `git log` over the range for those paths. This confirmed the wording of F1 and F2 and that the diff does not touch those files.
