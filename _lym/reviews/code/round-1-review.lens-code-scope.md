```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the board entry and checks that every goal point is built.

**Decisions.** The answer key is the decision record alone. The record has no `Added after Discussion` entries, so the decisions are the goal points under `## Goal`:
- **G1:** the writer runs the single reported-failure test run itself, as it runs its single measuring run.
- **G2:** drop the ask to the parent from the darn stencil.
- **G3:** drop the ask to the parent from `DarnTable`, where `internal/darnengine/spec.go` carries it in its `GateFixed`/`DarnTable` docs.

**Per change:**
- **C1, gated fragment step 1** (`contracts/stencils/darn/darn-fragment-make-change-gated.md:10-13`): the creel ask is replaced by the writer's own `lym gate test --tier …` run in the foreground. Traces to G1 and G2.
- **C2, gated fragment step 3** (`darn-fragment-make-change-gated.md:24-25`): "Run no `lym gate test` yourself beyond step 1's run. There are two more exceptions." Forced by C1, since the old no-gate rule contradicted the new run.
- **C3, the fragment's header comment** (`darn-fragment-make-change-gated.md:1-4`): forced by C1, a doc C1 made stale.
- **C4, `DarnFragmentMakeChangeGated` doc comment** (`contracts/stencils/stencils.go:61-64`): forced by C1, a stale doc.
- **C5, `DarnInputs.GateFixed` and `DarnTable` doc comments** (`internal/darnengine/spec.go:74-75, 92-94`; commits 4715a4b5c and 9df116a96): traces to G3, the `spec.go` sentence the entry quotes.
- **C6, `TestDarnSpec` constant and new assertions** (`internal/darnengine/spec_test.go:83-90, 163-165`): forced by C1, a test of the changed fragment. Its test economy belongs to the code-tests lens.
- **C7, `TestWire_DarnRecipe` constant** (`internal/loomcli/wiring_darn_test.go:306`; commit 50af1ab61): forced by C2, because the old string no longer matched.

**Per decision:**
- G1 is built by C1.
- G2 is built by C1. No ask remains in the darn stencils: a grep for the old wording over `.go` and `.md` found it only in the absence constant at `internal/darnengine/spec_test.go:90`.
- G3 is built by C5. The `DarnTable` code holds no ask text of its own; it reads the fragment, which C1 changed.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it. The run's form (`--tier`, not the measuring call) and its `tier3` reach are judgements of correctness and PATTERN fit, which fall outside this lens.

Tool calls: none.
