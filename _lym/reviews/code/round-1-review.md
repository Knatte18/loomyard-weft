---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/wiring.go:1295
    summary: The rewritten comment names only NewFinalize as opening its fabric pair eagerly, but NewParentAlign also opens it at construction through newResolver.
    fix: "In internal/loomcli/wiring.go, replace the line `// NewFinalize opens its fabric pair eagerly at construction.` with `// NewParentAlign and NewFinalize open their fabric pair eagerly at construction.` Both call newResolver (internal/landingshed/parentalign.go and finalize.go), which calls deps.OpenFabric() at internal/landingshed/deps.go:35."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shedrecipe/entries_simple_test.go:27
    summary: The board entry's fourth item is only partly done; comments in shedrecipe and loomcli tests still describe a Publish row or landingshed.NewPublish as existing.
    fix: "Rewrite four comments, leaving test data that uses Publish as an arbitrary row name alone. internal/shedrecipe/entries_simple_test.go:27, change `NewPublish/NewFinalize` to `NewParentAlign/NewFinalize`. internal/shedrecipe/entries_simple_test.go:169, change `Publish and` at the end of that line to `ParentAlign and`, so the comment reads that ParentAlign and Finalize override it. internal/loomcli/rownotice_test.go:189 and internal/loomcli/wiring_test.go:601, change `the Publish and Finalize rows refuse to build without them` to `the landing rows refuse to build without them`."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description says eager fabric opening is something only NewFinalize does, which the code disproves: NewParentAlign does it too."
    fix: "In _lym/landing/summary.md, in the bullet on internal/loomcli and internal/shedrecipe comments, change the clause ending `where the remark is about eager fabric opening, which only it does` so it names NewParentAlign and NewFinalize as the constructors that open their fabric pair eagerly, and drop `which only it does`, matching F1's comment fix."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: docs/overview.md:2075
    summary: The execution-stack section still calls the llm driver a Claude strand, while the driver's engine is resolved through the model-spec registry, so the section still implies shuttle runs Claude only.
    fix: "In docs/overview.md, execution-stack section, in the sentence that opens `For the` followed by the code span llm and reads `driver it is a Claude strand running the loom driver in this same reed session.`, replace `a Claude strand` with `an agent strand, on the engine the driver's model-spec resolves to,`. The driver's model choice comes from loomengine.ResolveDriver (internal/loomengine/driver.go:38) over the model-spec registry."
---

### [MEDIUM] wiring.go comment names only NewFinalize as opening fabric eagerly

**Location:** `internal/loomcli/wiring.go:1295`

**Issue:** The comment explains why `wire()` leaves `Env.Landing` unfilled: a landing constructor opens its fabric pair at construction, and `wire()` runs for every verb.
After the rewrite it names only `NewFinalize`.
`NewParentAlign` (`internal/landingshed/parentalign.go:82`) calls `newResolver` too, and `newResolver` calls `deps.OpenFabric()` (`internal/landingshed/deps.go:35`).
A reader could conclude that the ParentAlign row is safe to build inside `wire()`.
The code-correctness lens raised the same defect at LOW; it is kept at MEDIUM because the comment guards an invariant.

### [MEDIUM] Publish comments left in loomcli and shedrecipe tests

**Location:** `internal/shedrecipe/entries_simple_test.go:27`

**Issue:** The board entry's fourth item asks that comments in `internal/loomcli` and `internal/shedrecipe` stop naming a `Publish` row.
Four comments in those packages still describe it, or `NewPublish`, as existing:
- `internal/shedrecipe/entries_simple_test.go:27`: "legally satisfies NewPublish/NewFinalize";
- `internal/shedrecipe/entries_simple_test.go:169`: "Publish and Finalize override it";
- `internal/loomcli/rownotice_test.go:189` and `internal/loomcli/wiring_test.go:601`: "the Publish and Finalize rows refuse to build without them".

`landingshed` has no `NewPublish`, and the registry has no `Publish` row.
The code-affected-set and code-scope lenses both raised this, and it is merged here.

### [LOW] Change description says only NewFinalize opens fabric eagerly

**Location:** `_lym/landing/summary.md`

**Issue:** The Publish bullet says the eager-fabric remark refers to `NewFinalize`, "which only it does".
`NewParentAlign` opens its fabric pair at construction too (see F1), so the diff does not bear this claim out.

### [LOW] Execution-stack section still calls the llm driver a Claude strand

**Location:** `docs/overview.md:2075`

**Issue:** The provider-invariant bullet now says shuttle runs each agent through an engine from its registry.
Lower in the same section, the bootstrap bullet still says the `llm` driver "is a Claude strand".
`startLLMDriverArm` resolves the driver's model choice through `loomengine.ResolveDriver` over the model-spec registry, so the engine is not fixed to Claude.
The focus directive asked whether other execution-stack text implies Claude-only, and this line does.
The `cmd:"claude …"` in "Following one spawn down the stack" is a worked example and is not flagged.

## Rejected

- Stale `Publish` mentions in `internal/webstercli/verify.go:34`, `internal/loomshed/webster.go:125` and `internal/loomrecipe` tests (code-affected-set, LOW): these packages fall outside the two the board entry names, so editing them would be unlicensed scope. They belong in a board note for the parent.
- `Publish` strings in `reviewstatus_test.go`, `checklist_test.go`, `looplock_test.go` and `landingdeps_test.go:346-454`: these are test data that use `Publish` as an arbitrary row name, not comments that describe the row.
- The change description's `two-way` door, `docs` blast radius and "no behavior changes": the diff changes only comments, a doc bullet and two help strings, and no code or test reads them. Nothing record-shaped, config-shaped or outward-facing changes.
- Verified as accurate:
  - the `roundgate.go` header (callers at `wiring.go:965`, `landingdeps.go:892` and `darnwiring.go`);
  - the `wiring.go:660` comment;
  - the `recipe.go` `Env.Landing` comment (`landingRowDeps` copies it for ParentAlign, Finalize and PRReview);
  - the root `Long`, which matches the overview's opening;
  - the `run` `Long` (Webster is a recipe row);
  - the summary's note on `docs/research/overview-and-loom-help-stale.md`.
