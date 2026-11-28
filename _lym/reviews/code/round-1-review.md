---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board-policy/SKILL.md:51
    summary: The orch's board policy still says raddle chooses each part's recipe tapestry included, a recipe the raddle check now refuses for a part
    fix: "In plugins/ly/skills/board-policy/SKILL.md line 51, replace \"Raddle chooses each part's recipe, tapestry included, and that choice stands:\" with \"Raddle chooses each part's recipe, jacquard or darn, and that choice stands:\"; leave line 52 unchanged."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:46
    summary: The orch role's list of the inner runs batten seeds leaves out jacquard, the recipe every plan-needing raddle part now runs
    fix: "In contracts/orchrole/orch-role.md line 46, change \"That inner run is a tapestry, motif, raddle, darn, sampler or hardener, as the entry's `recipe` says.\" to \"That inner run is a tapestry, jacquard, motif, raddle, darn, sampler or hardener, as the entry's `recipe` says.\""
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: docs/overview.md:1421
    summary: The overview's list of loom runs whose fixer escalate halts with EscalateStopPrefix leaves out jacquard, which D10's recipe mentions cover
    fix: "In docs/overview.md line 1421, change \"On a loom run, tapestry, darn, pawl or sampler, a fixer's escalate halts with `EscalateStopPrefix` instead.\" to \"On a loom run, tapestry, jacquard, darn, pawl or sampler, a fixer's escalate halts with `EscalateStopPrefix` instead.\""
---

The diff does what the amended entry asks.
`raddleparser`'s part vocabulary is now `RecipeJacquard` and `RecipeDarn`.
A part that names tapestry gets a `recipe-invalid` finding whose detail names jacquard and gives a way forward.
The profile listing, stencil, spec and rubric say jacquard, and the tapestry shape keeps its name.
Tier-0 tests in both `loomshed` and `boardengine` pin that a filed jacquard part keeps its recipe, discussed flag and record.
The glossary line matches D10 word for word, and no file writes `heddle.json` or a nickname line.
What is left are three stale recipe mentions outside the changed files, each LOW.

### [LOW] Board policy still says raddle may choose tapestry for a part

**Location:** `plugins/ly/skills/board-policy/SKILL.md:51`

**Issue:** The skill says "Raddle chooses each part's recipe, tapestry included".
After this diff, `internal/raddleparser/check.go:426` refuses a part that names tapestry, so the orch's standing instructions describe a choice raddle can no longer make.
I lowered the lens's MEDIUM to LOW.
The rule the passage carries still holds: never change the recipe of a task raddle filed.
Only the example recipe is wrong, and nothing the orch does follows from it.

### [LOW] The orch role's inner-run list leaves out jacquard

**Location:** `contracts/orchrole/orch-role.md:46`

**Issue:** The line lists the inner runs batten seeds from an entry's recipe.
Batten admits jacquard (`internal/battencli/wire.go:611`), and raddle now files every part that needs a plan under jacquard, yet the list leaves it out.

### [LOW] The overview's escalate-halt recipe list leaves out jacquard

**Location:** `docs/overview.md:1421`

**Issue:** `EscalateJudgedFirst` is set from `recipeIsLoom(recipe)` (`internal/loomcli/landingdeps.go:130`, `internal/loomcli/arm.go:342`).
Jacquard declares `contract: loom` and runs Parent-Align and Finalize.
So a jacquard fixer's escalate halts with `EscalateStopPrefix`, but the line lists only tapestry, darn, pawl and sampler.
D10 asks the overview's recipe mentions to name jacquard, and the diff updated the overview's other recipe lists.

## Rejected

- code-scope F1: `docs/overview.md:1641` and `:1646`, where the shed arming list and the bootstrap-verb sentence leave out jacquard. Both lines were already stale for motif, pawl, sampler, raddle, arras and hardener, which `internal/shedcli/table.go` also arms. They are an old partial example rather than a recipe list this diff left stale, and the code-affected-set lens reached the same judgement.

## Focus verdicts

- `recipe-invalid` at each site:
  - The gate, `raddle-propose` and `raddle-approve` show the finding inside their own way-forward envelopes (`internal/loomcli/raddleverbs.go:109-118`, `:186-193`).
  - At filing, `verify` sends the proposal back and `sendBack` clears the approval (`internal/loomshed/raddlefile.go:267-270`, `:669-676`).
  - A proposal approved before the change with a tapestry part is therefore returned to Raddle-Write. The finding's "set the recipe, then run lym loom raddle-propose again" can be followed there, and propose's note sends it to the operator again.
  - `TestCheck_DetailNamesTheWayForward/TapestryPartNamesJacquard` asserts the message. Not a defect.
- A jacquard part end to end:
  - `internal/runprofile/template.yaml` holds a jacquard block in every profile but `docs`, so the profile listing fills.
  - `checkOfferedRecipe` refuses only arras (`internal/boardengine/store.go:557`).
  - Batten's `childRecipeSupported` admits jacquard (`internal/battencli/wire.go:611`), and the shed table arms it. Not a defect.
- Filed-recipe assertions:
  - The `loomshed` assertion is reached by every shape row of `TestRaddleFile`, and the `boardengine` one by every `TestFileRaddle` row. Both are tier 0, so D6's criterion holds.
  - The `Loosened-Check:` trailer on 46d362f7f is accurate but not needed. At the review base `TestFileRaddle` held no recipe assertion, which 4a993c59b added inside the range, so nothing is loosened against the base. No finding.
- Remaining tapestry mentions: F1, F2 and F3. The shape mentions in the stencil and spec rightly keep tapestry.
- Glossary and overview claims:
  - "motif followed by jacquard" and "tapestry's rows after Discussion" match `contracts/recipes/tapestry-recipe.yaml`'s Motif and Jacquard blocks and the jacquard recipe header.
  - The rewritten Seed-Child sentence is now true, where "tapestry, darn or empty" was stale against `childRecipeSupported`. Not a defect.
- Merge danger: the call is two-way, with blast radius raddle.
  - The diff narrows the proposal's accepted recipe values and changes no board or record format.
  - A proposal written before the change is sent back at filing, as D6's Bound states, and nothing is deleted or pushed.
  - Reverting restores tapestry. Not a defect.
