```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, find what reads or asserts it and judge whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered:**

- **`childRecipeSupported` and `unsupportedChildRecipeRefusal` (battencli/wire.go):**
  - Callers at wire.go:629 and wire.go:1662 are covered, since they call through.
  - `childrecipe_test.go` is updated.
  - The admitted loop in `wire_test.go:486` samples a subset and does not name jacquard. It stays correct, and it is the tests lens's call.
  - Callers of `battenshed.ErrUnsupportedChildRecipe` match on the sentinel, not the text. Covered.
  - No other test asserts the refusal's text. Covered.
- **`arbiterRecipeDescription` origin branch (loomcli/arbiterprompt.go):**
  - The only assertion on "driven from discussion to landing" is `recipekeyed_test.go:45`, and a jacquard row was added. Covered.
  - No stencil quotes the phrase. Covered.
- **`runRecipes` gains jacquard (reportengine/runs.go):**
  - The selection reason "not one of %v" in runs.go:267 has no test asserting its text. Covered.
  - `timing.go:291` selects in-flight runs; covered.
  - `timing.go:450` `phaseMedians` and `timingmarkdown.go:114` `phaseMedianRows` pick up the new row; covered.
  - `cost.go:152` now uses the landed-size test for jacquard instead of the done test; covered.
  - `doc.go:30` and the runs.go header are updated. Covered.
- **Phase tables (reportengine/timingspans.go):**
  - `recipePhases` and `childRowPhase` read the new map entries. Covered.
  - `doc.go:132` is updated. Covered.
- **Cost-cell key `costCellRecipe` (reportengine/cost.go):**
  - The `ComputeCost` doc and `doc.go:165` are updated. Covered.
  - `reportcli/cost.go:23-27` help says cells are "per recipe, profile and stored-record flag" and does not say that a discussed tapestry run is counted under jacquard. Not covered; see F2.
  - The cost-cell example in `contracts/specs/raddle-proposal-spec.md:62` and `:163`, which is what raddle cites, is not covered; see F1.
- **`countedRecipes` (tools/tokencount/shed.go):**
  - The `main.go` doc, `count_test.go` and `time_integration_test.go` are updated. Covered.
  - The wrapper comments in `tools/tokencount/tokencount.sh:13` and `tools/tokencount/tokencount.cmd:12` are not covered; see F3.
- **Commit messages and departures:**
  - No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
  - The `cost_test.go` `tapestryRun` change adds a parameter and loosens no assertion.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Repository rules:**
  - `PATTERN-code-conventions`: every new recipe name uses a `shedrun` constant. Complies.
  - `PATTERN-refusal-way-forward`: battencli is not a bound module, and the refusal's form is unchanged. Complies.
  - `PATTERN-shed-recipe-registry`: the arbiter branch reads rows, not a recipe name. Complies.
- **Stencil wording:** the diff changes no stencil.

**Findings:**

- **F1**
  - severity: MEDIUM
  - class: consistency
  - location: `contracts/specs/raddle-proposal-spec.md:163`
  - summary: The spec's worked example has a tapestry part's cost resting on the cell `{"recipe": "tapestry", "profile": "standard", "stored_record": true}`, which D9 now always leaves empty. Raddle files parts as tapestry with the discussed flag set, so `stored_record` is true and their cost now lands under jacquard. A raddle writer following the example cites an empty cell and reads "too few runs" forever, the outcome D9's rationale sets out to stop. The example, and the `cells` line at :62, should point at the jacquard cell for a discussed tapestry part.
  - evidence: `contracts/specs/raddle-proposal-spec.md:62` and `:163`; `internal/reportengine/cost.go:190-196`; `internal/loomcli/sharedbootstrap.go:245`.
- **F2**
  - severity: LOW
  - class: consistency
  - location: `internal/reportcli/cost.go:23`
  - summary: `lym report cost`'s Short and Long help say cells group "per recipe, profile and stored-record flag". After this change a tapestry run with `stored_record` true groups under jacquard, which the operator-facing help does not say. The package doc says it, the help does not.
  - evidence: `internal/reportcli/cost.go:23-27`; `internal/reportengine/doc.go:165-166`.
- **F3**
  - severity: LOW
  - class: consistency
  - location: `tools/tokencount/tokencount.sh:13`
  - summary: The wrapper scripts still say the default selection counts "tapestry and darn runs", and so does `tools/tokencount/tokencount.cmd:12`. `countedRecipes` now includes jacquard, and `main.go`'s doc was updated.
  - evidence: `tools/tokencount/tokencount.sh:13`; `tools/tokencount/tokencount.cmd:12`; `tools/tokencount/shed.go:145`.

**Tool calls:**

1. Grepped for assertions on the batten refusal text, the `runRecipes` reason string and the arbiter phrase. The manifest held only the definitions, not every asserting site.
2. Read `wire_test.go:474-500` and searched contracts and reportcli for cost-cell and recipe-set prose. These are consumers of the changed outputs that the manifest did not hold.
3. Read the raddle proposal spec's cost section and grepped the raddle stencil and checks for cost cells. Raddle is the consumer D9 names, and the manifest did not hold it.
4. Read `reportcli/cost.go` help, the raddle stencil's step 1 and the report help docs. These are operator- and agent-facing text describing the cost cells.
5. Grepped tools, docs and specs for stale "tapestry and darn" selection prose. This was to find the remaining describers of the tokencount and report selection.
