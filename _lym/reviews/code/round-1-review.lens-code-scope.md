```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries. The goal points under `## Goal` are:
- **G1:** one shipped stencil fragment holds the rule.
- **G2:** the plan cards, plan review, code review, darn writer, bug fragment and burler fixer include it by reference and never restate it.
- **G3:** the bug fragment puts a failing test into an existing test of that behaviour where one exists.
- **G4:** `PATTERN-test-speed.md` keeps only loomyard's own parts and points at the fragment.
- **G5 (operator, 2026-12-17):** the rule stands in one place that every reader links to, never duplicated.

**Changes and the decision each traces to:**
- **C1:** the new `loom-fragment-test-economy.md`, its `stencils.go` var and registry row, and its `markers_test.go` row. Traces to G1; the test row is forced by it.
- **C2:** `darn-template-write.md` includes the fragment. Traces to G2.
- **C3:** `burler-step-fix.md` includes the fragment and its fix-test line now points at it. `template_test.go` `fixStepIncludes` gains the fragment. Traces to G2; the test is forced by the include.
- **C4:** `loom-block-plan-cards.md` points at `## Test economy` and drops its restated refusal and test lines. Traces to G2.
- **C5:** `loom-template-plan.md`, `loom-template-part-writer.md` and `loom-template-parts-chair.md` include the fragment. This is forced by C4, because includes resolve only one level deep (`internal/seatengine/table.go` `validateStencil`).
- **C6:** `loom-rubric-plan-review.md`, both its Test economy and Reachability bullets. Traces to G2.
- **C7:** `loom-rubric-code-review.md`. Traces to G2.
- **C8:** `loom-rubric-discussion-review.md`. The entry doesn't name it in G2, but it traces to G5 because it held a copy.
- **C9:** `darn-fragment-bug-entry.md`. Traces to G3 and G2.
- **C10:** the `pattern/PATTERN-test-speed.md` Test economy section. Traces to G4.
- **C11:** the `PATTERN.md` index line. This is forced by C10, since the index summary restated the rule.

**Decisions and the changes that build each:**
- G1: C1.
- G2: C2, C3, C4, C5, C6, C7, C9.
- G3: C9.
- G4: C10 and C11.
- G5: partly built by C4, C6, C7, C8, C10 and C11. Several shipped copies are left (finding F1).

**Findings**

F1. Severity BLOCKING, class `scope`. Locations: `contracts/stencils/burler/burler-fix-check-rubric.md:22-26`, `contracts/stencils/harden/harden-rubric-review.md:114-118`, `contracts/specs/refusal-spec.md:43-47`, `internal/lenses/template.yaml:67-71,169-173,311-318`, and `internal/lenses/sets/{go,csharp,rust,python,typescript}.yaml`.
- **Summary:** G5 says the rule must stand in one place every reader links to and never be duplicated. The diff leaves shipped texts that still restate parts of it in their own words.
- **Evidence for each copy:**
  - `burler-fix-check-rubric.md:23-26` restates "unless that case broke before or guards something critical … a break that lands wrong code, loses data, or corrupts a record or run state" and the narrow-test merge or drop rule.
  - `harden-rubric-review.md:117-118` restates "as a row of an existing broad test where one fits" and the merge or drop rule.
  - `refusal-spec.md:43-47` restates "never one test per refusal … gets a test or a row of its own only when it broke before, or when it guards something critical".
  - `internal/lenses/template.yaml:171-173` and `:311-318` restate "The repository keeps few broad tests, never one test per case …".
- **Why the lens texts are in scope:** these files are embedded into the lym binary (`internal/lenses/config.go:19` `//go:embed template.yaml`, `:24` `//go:embed sets/*.yaml`), so they ship with lym. The change description puts them off for a follow-up because it calls them "hub config", but they are shipped defaults, and no ruling or `Added after Discussion` entry defers them.
- **Fix:** turn each copy into a pointer to the fragment, keeping only that text's own grounding or severity. For a lens text, replace the copy with a pointer to the fragment's deployed path. If the writer holds that the lens texts must wait, file it as a MEDIUM `decision` finding deferred to the parent, since no record entry permits leaving them.

F2. Severity LOW, class `scope`. Location: `contracts/stencils/loom/loom-rubric-discussion-review.md:26-28,64-66`.
- **Summary:** G2's list of readers doesn't name the discussion rubric, yet the diff rewrites it.
- **Verdict:** not a defect. The change traces to G5, because the rubric held a copy of the rule. I note it only so the trace is complete, and it needs no fix.

I created no throwaway repository.

Tool calls:
1. Grepped `internal/lenses/*.go` for `go:embed`. My context showed the lens YAML files but not whether lym ships them.
