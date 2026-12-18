```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Affected sets, per change:**
- **Gate rule `gateRuleAnswers` (`internal/shellguard/rows.go`):** golden `settings-golden.json` has 32 identical insertions, which is covered. `doc.go` is updated, which is covered. The gatecore and gatecli detach messages ("the tree changed since the run started") match the rule's wording, which is covered. The four stencils that held copies drop them, which is covered.
- **`makeChangeList` three-part join (`internal/darnengine/spec.go`):**
  - `darn-template-write` comment is updated, which is covered.
  - The `wiring_darn_test.go` Step 4 wants (`3. Test with`, `3. Run no`, gate calls) are still in the heads, which is covered.
  - `wiring_darn_test.go:257` names `darn-fragment-make-change-gated` only as error text, which is covered.
  - Research doc line refs are historical by its preamble, which is covered.
- **New fragments and engine blocks (registry, markers_test, govalues_test, jobtexts tables):**
  - Every new stencil is registered and has a markers row, which is covered.
  - Both engines' `await-ready` exist, which is covered.
  - `engine-foreground-timeout` is still used by `beam-template-piecer`, so the block keeps a caller, which is covered.
  - `PATTERN-stencil-ownership.md:51-52` (nesting depth) holds for fix-rules → worktree-root → engine blocks, which is covered.
- **Detached-process ban moved to the edit directive:** the arbiter and conflict templates carry `edit_directive`, and the phrase row is added. Covered.
- **Webster/Weaver implementer steps moved to `implementer-fragment-card`:**
  - Cross-references ("the reads rule below", "the commit rule below", "the rules for every card below", "step 2's rule" at `webster-body-implementer.md:114`) all resolve, which is covered.
  - `rename_tools` is still filled by both renderers (`websterengine/render.go:166,274`; Weaver's `render.go`), which is covered.
  - `implementer-spec.md` is updated, which is covered.
  - The Pattern-Departure trailer-shape line is ordered awkwardly; see finding 4.
- **Gate fixer fragments:** the bodies' marker comments and `markers_test` rows lose `worktree_root`, which is covered. The Webster verify-fix trailer-shape pointer is dropped and not covered; see finding 3.
- **Fan fragments:** `burler-cluster-fan`, `burler-fix-self-check` and `twill-directive` drop their copies, which is covered. `burler-fix-self-check` step 4 still restates part of the dispositions rule; see finding 1.
- **Worktree-root fragment:** used by the fix rules and the Webster implementer. The Weaver batch keeps an inline copy; see finding 2.
- **Declared PATTERN changes:** the directive declares none, so nothing applies. **Commit trailers:** the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, so nothing applies.

**Findings:**

1. **LOW, consistency** — `contracts/stencils/burler/burler-fix-self-check.md:26-27`
   - Step 4 still restates the dispositions rule: "weigh each finding twice, its premise and the change it proposes", and "Severity decides how a finding is reported, not whether it is weighed."
   - `fan-fragment-dispositions.md:7-8` now owns both, and `pattern/PATTERN-one-job-text.md:13` says an including text "restates none of them".
   - Fix: keep only "give it one of the three dispositions of the Fix-everything rule above".

2. **LOW, consistency** — `contracts/stencils/weaver/weaver-template-batch.md:106`
   - The Weaver batch keeps its own copy of the working-directory rule: "Your session's working directory already is the worktree root: run every Bash command from there and give paths in Bash commands worktree-relative".
   - The diff created `loom-fragment-worktree-root` for "a session that changes code in a task's worktree" (`loom-fragment-worktree-root.md:1`), and the Webster implementer includes it.
   - Fix: include the fragment, with Weaver passing `worktree_root`, or record why Weaver keeps its own wording.

3. **LOW, design (stencil wording)** — `contracts/stencils/webster/webster-body-verify-fix.md`, The rules section
   - The removed line gave the trailer's shape: "in the shape `loom-plan-spec.md`'s `## Pattern-Departure trailer` section defines".
   - `gatefix-fragment-commit-rules.md:8` names no shape. The Webster verify fixer loses a rule the answer key did not ask to drop.
   - Fix: add the shape pointer to the commit-rules fragment, or keep it as a body line after the include.

4. **NIT, consistency** — `contracts/stencils/webster/webster-body-implementer.md:78`
   - "A PATTERN departure's trailer takes the shape…" comes before the `implementer-fragment-card` include, whose **PATTERN departures** bullet (`implementer-fragment-card.md:39`) states the trailer rule. The shape is given before the rule it qualifies.
   - Fix: move the line after the include.

Tool calls:
1. Grep for darn Step 4 references in docs, tests and pattern files, plus the stencil directory listing: the manifest lacked the callers and tests of `makeChangeList`.
2. `wiring_darn_test.go` wants, and a grep of tests for the moved phrases: to check that the tests asserting the changed texts still hold.
3. Users of `engine-foreground-timeout`, engine-block docs, and the `PATTERN-one-job-text` and `PATTERN-stencil-ownership` backgrounds: the manifest lacked the rule documents.
4. Grep of cross-references to the moved Webster and Weaver steps, and of the trailer-shape wording: to find references the move left stale.

No throwaway repositories were created.
