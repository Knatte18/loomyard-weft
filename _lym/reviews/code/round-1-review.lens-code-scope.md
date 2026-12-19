```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens for round 1 of the review of the red-first prose-only pass (commit e1a01451).

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so the decisions are the goal points of its `## Goal`:
- **G1.** In `internal/loomshed/redfirstgate.go`, the red-first gate passes a bug fix with no decision when its diff from the merge base changes no code, meaning every changed path is prose such as a `.md` file.
- **G2.** Lym code judges the paths, not an agent.
- **G3.** A diff that changes any code still needs a red-first test or the parent's `No test seam` record.
- **G4.** The darn bug-entry fragment and the Discussion spec state the new pass, so the writer of a prose-only fix asks its parent nothing.
- **G5.** The only new test is the gate's own case, a row in the existing red-first gate test. No fix gains a bespoke test.

**Changes and what they trace to:**
- **C1.** `internal/gateslot/redfirst.go`: the `proseExtension` constant and `ProseOnly`. This builds G1 and G2.
- **C2.** `internal/loomshed/redfirstgate.go`: the `mergeBase` parameter and field, and the prose-only branch in `exempt` with its doc. This builds G1 and keeps G3, since it is reached only after the label and record checks and only a diff of nothing but `.md` paths passes.
- **C3.** `internal/shedrecipe/entries_gate.go` passes `env.VerifyMergeBase` and updates two docs; `internal/shedrecipe/recipe.go` updates the `VerifyMergeBase` doc. Both are forced by C2's new signature and the reader's new consumer.
- **C4.** `internal/loomshed/redfirstgate_test.go`:
  - The `changed` field and the merge-base setup, plus two rows in the existing table test: a prose-only diff passes and nothing runs; a diff with code beside prose holds and the check runs. This builds G5 and covers G1 and G3 at the new pass's edge.
  - The `nil` arguments added at the other two call sites are forced by C2's signature.
- **C5.** `contracts/stencils/darn/darn-fragment-bug-entry.md`: the two-line sentence about the pass. This builds G4 for the fragment.
- **C6.** `contracts/specs/loom-discussion-spec.md`: the acceptance-criteria option and the paragraph about the pass. This builds G4 for the spec.
- **C7.** `docs/overview.md`, `internal/loomshed/doc.go` and `internal/shedrecipe/doc.go`: one sentence each about the pass. These are forced, because the docs that list the gate's passes would otherwise be stale.

**Decisions and what builds them:**
- G1: C1 and C2, with C3 wiring it into production.
- G2: C1. `ProseOnly` decides by path extension in code.
- G3: C2, with C4's second row pinning it.
- G4: C5 and C6.
- G5: C4. The two rows are in the existing table test, and no other test is added.

**Findings: none.** Every change traces to a goal point or is forced by one, and every goal point is built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

I checked one gap and filed nothing. A run with a nil merge-base reader skips the pass; that is a standalone run outside `tree_scope`, which has no origin record (`internal/loomcli/wiring.go:765-770`). The goal defines the pass by the diff from the merge base, so a run that has no merge base falls outside it. That is not missing scope.

Whether stale wording outside the diff still describes the gate, such as the comment above the `red-first` row in `contracts/recipes/darn-recipe.yaml:136-145`, belongs to the code-affected-set lens. I did not judge it here.

I made no tool calls and created no throwaway repositories.
