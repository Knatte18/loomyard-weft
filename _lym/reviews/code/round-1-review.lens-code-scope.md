```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record.

**Decisions (goal points of `## Goal`; the record has no `Added after Discussion` entries)**
- G1: make `Finalize` the sole terminal with an empty `on_done` in each loom recipe (arras, tapestry through arras, darn, hardener, sampler), and drop the row from `terminals`.
- G2: drop `loomshed.NameFrictionReflect`, `loomshed.NewFrictionReflect` and its `InterruptPolicies` entry, and shedrecipe's `FrictionReflect` registry row.
- G3: drop the row from reportengine's timing-span maps, and from the recipe, shape, progress and checklist tests that name it.
- G4: first check that no hub holds a run whose status names `Friction-Reflect`, or names `Finalize` with it next.

**Per change**
- C1, `contracts/recipes/{arras,darn,hardener,sampler,tapestry}-recipe.yaml`: terminals and `Finalize` `on_done` edits, row and header comments dropped. Traces to G1.
- C2, `internal/loomshed/{frictionreflect.go,frictionreflect_test.go,interruptpolicy.go,loomshed.go}`: traces to G2.
- C3, `internal/shedrecipe/{registry.go,entries_simple.go,registry_test.go,conformance_test.go,entries_simple_test.go}`: traces to G2. The test rows are forced by the dropped registry row.
- C4, `internal/reportengine/timingspans.go` and `timing_test.go`: traces to G3 in part. The `loomshed` constant is gone, but the row name is kept under `legacyFrictionReflectRow` in all three phase maps. This departs from G3 (see F1).
- C5, `internal/loomrecipe` tests (shape, progress, recipe, blockrecipes, darn, sampler, hardener, scopeline; `frictionreflect_test.go` deleted): traces to G3 for the tests, and is forced by G1 and G2.
- C6, `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` (commit 8c6fafc): forced by G1, since the fixture mirrors the recipe shape.
- C7, `internal/loomcli/checklist_test.go`: traces to G3 (checklist test). `wiring_commitstatus_test.go` is forced by G1 and G2.
- C8, `internal/loomcli/cli.go`, `doc.go`, `docs/overview.md`, `docs/loomyard-overview.svg`: forced by G1. These are docs and help the drop made stale.

**Per decision**
- G1: built by C1 and C6.
- G2: built by C2 and C3.
- G3: built in part by C4, C5 and C7. The timing-span maps still name the row (F1).
- G4: no change in the diff. The commit messages do not mention the check. The change description claims a partial check (F2).

**Findings**

F1. MEDIUM, decision. Location: `internal/reportengine/timingspans.go:51`, with uses at `:88`, `:109` and `:124`.
G3 asks to drop the row from reportengine's timing-span maps. The diff keeps the string `"Friction-Reflect"` in the tapestry/arras, darn and hardener maps under a new constant, `legacyFrictionReflectRow`.
- The change description, under "Design decisions", says this departs from G3.
- No ruling, no `Added after Discussion` entry and no trailer licenses the departure.
- The stated reason, that landed runs' histories would count their last stretch under `other` and raise a names-no-phase finding, matches the code at `timingspans.go:356,377`. So reverting it would make the reports worse.

Fix: leave the code in place and defer to the run's parent, who either rules to keep the legacy mapping or orders the strict drop.

F2. MEDIUM, decision. Location: `_lym/landing/summary.md`, "Design decisions" section. No commit message of the range mentions the G4 check.
G4 makes the drop conditional: no hub may hold a run whose status names `Friction-Reflect`, or names `Finalize` with it next.
- The change description says only "Every hub on the owner machine" was checked. Hubs on other machines were not covered.
- It also says Finalize runs are in flight now and relies on the installed binary to carry them through the stub. Those are runs that stand at `Finalize` with `Friction-Reflect` next, so the precondition, read literally, does not hold.
- After the new binary is installed, a run halted at `Friction-Reflect` (paused, blocked or failed) hard-errors on resume. `internal/shedengine/run.go:240-250` refuses a `current_producer` that names no producer in the list and points to `goto` as the way forward.

Fix: leave the code in place and defer to the run's parent, who confirms that the in-flight runs ended and that no hub on another machine holds such a run, or accepts the risk.

No unrequested scope: every change traces to a goal point or is forced by one.

Tool calls: none. Throwaway repositories created: none.
