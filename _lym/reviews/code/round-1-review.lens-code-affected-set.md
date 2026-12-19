```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each change forces outside the lines it touches, and whether the diff covers it.

**Per change, the set found:**

- **`NewRedFirstGate` signature (new `mergeBase` parameter).** Callers are `internal/shedrecipe/entries_gate.go:363` and the three calls in `internal/loomshed/redfirstgate_test.go`. All are updated. Covered.
- **`Env.VerifyMergeBase` now read by the red-first gate.**
  - Doc: `internal/shedrecipe/recipe.go:118-122` is updated.
  - Wiring: `internal/loomcli/wiring.go:765-768` and `:907` set it on a pair run with an origin record. `internal/loomcli/darnwiring.go:280` sets it for tree_scope.
  - Nil is legal in `internal/testkit/envkit/envkit.go:67`.
  - Covered.
- **`exempt` passes a prose-only diff.** Its readers, `arrival` and `final`, call `exempt` unchanged. Covered.
- **Descriptions of the gate's passes.**
  - Covered: `internal/loomshed/doc.go`, `internal/shedrecipe/doc.go`, `docs/overview.md`, `contracts/specs/loom-discussion-spec.md`, the `entries_gate.go` doc comments.
  - **Not covered**: the comment above the `red-first` row in `contracts/recipes/darn-recipe.yaml:136-145`.
  - Fine as they stand: `contracts/specs/loom-run-calls-spec.md:76`, `contracts/stencils/burler/burler-review-format.md:52`, the sampler and arras recipe comments, `internal/gatecli/redfirstdoc.go`.
- **Darn bug-entry fragment.**
  - The new sentence is added.
  - **Not covered**: the fragment's surrounding test requirement and its Root-Cause trailer paragraph now contradict that sentence.
- **PATTERN rules.**
  - `PATTERN-code-conventions`: the extension is one named constant, `proseExtension`. Covered.
  - `PATTERN-gitrepo-client-boundary`: git runs through `gitrepo.ChangedPaths`. Covered.
  - `PATTERN-fabric-boundary`: `loomshed` reads git on the worktree through `gitrepo`. `internal/loomshed/verifygate.go:333` (`IsAncestor`) already does the same, so this is no new departure.
  - No PATTERN change is declared, and none is needed.
- **Commit message.** One commit. Its `Root-Cause:` trailer names the defect (the gate never read the diff), not a symptom. It has no `Pattern-Departure:` or `Loosened-Check:` trailer, and needs none. Covered.

**Findings:**

1. **MEDIUM · consistency · `contracts/stencils/darn/darn-fragment-bug-entry.md:8-9,17-18,22-26`**
   - The fragment still says without exception that the fix's test must fail before the fix (lines 8–9), and line 17's new sentence contradicts that.
   - The sentence also sits right after line 16's rule that a diff adding no test holds the handoff, which a prose-only diff would otherwise meet.
   - The Root-Cause paragraph (lines 22–26) asks for "the cause its test confirmed" and the template `&lt;the defect in the code that the failing test confirmed&gt;`. A prose-only fix has no test and no code defect, so the writer cannot fill the template.
   - Fix: scope the test sentence and the trailer wording to a fix that changes code, and say what a prose-only fix's `Root-Cause:` names, such as the defect in the prose.
2. **LOW · consistency · `contracts/recipes/darn-recipe.yaml:136-145`**
   - The comment above the `red-first` row lists every way the gate passes (no `bug` label, `No test seam`, `No bug fixed`, a language row whose red-first kind is `none`), but not the new prose-only pass.
   - It also says "A diff that adds no test holds the run", which a prose-only diff now does not.
   - Fix: add the prose-only pass to the comment.

Tool calls:
1. grep for `NewRedFirstGate(` callers, the red-first wording in `internal/gatecli/redfirstdoc.go`, `contracts/specs/loom-run-calls-spec.md:70-80`, other red-first stencils and specs, and `Root-Cause` mentions. The manifest had none of the callers or the other prose sites.
2. grep for readers of the bug-entry fragment, stencils that ask for a test seam, and the `nilLegal` map in `internal/testkit/envkit/envkit.go`. These check the affected set beyond the manifest.

I created no throwaway repository.
