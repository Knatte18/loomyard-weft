```yaml
lens: code-affected-set
outcome: reported
```

The `code-affected-set` lens found 6 findings in the set the diff leaves wrong: 2 BLOCKING, 1 MEDIUM, 2 LOW and 1 NIT. No throwaway repository was created.

**Per change, the set found and whether it is covered**
- **`ReadOverview` narrowed to the committed form, `ReadRules` added:**
  - `pattern.Directive` and all its callers get local entries through `ReadRules`. Covered.
  - `patternlint` and `loomshed/patternplan.go` still read the committed form only, which is the intent. Covered.
  - `localpattern.go` reads the committed form only. Covered.
  - `raddlecontext.go` switched to `ReadRules`, but its doc, `raddleparser` `BoardContext.LivePattern`'s doc, the `pattern-cluster-unknown` message and the raddle agent stencil were left as they were. Not covered (F3).
  - The `overviewMarker` comment in `pattern.go` was not updated. Not covered (F6).
- **New `pattern-file` heddle target:**
  - Target table, `targetviews`, render, store validation, heddlecli `set` help, heddlecli doc, heddleengine doc, `placement-rules.md`, `docs/overview.md`, the warp_exclude template, the reinterpretation ID, the reinterpret test and the heddlecli list test. Covered.
  - The `PATTERN-heddle-instructions` background's list of render paths still names only `set` and `remove`. Not covered (F4).
  - The target name is a literal in heddlecli rather than a named constant. Not covered (F2).
- **`lym heddle import-pattern`:** cobra wiring, heddlecli doc and `docs/overview.md`. Covered.
- **Finalize applies the local PATTERN changes (`Deps.ApplyLocalPattern`):**
  - `envkit` nil-legal list, landingshed doc, `pushParent` doc and every landing path (`landUnderLock`, `landHeld`, `landPrefix`, all through `pushParent`). Covered.
  - The darn make-change stencils' route for a change found while editing does not reach the landing write. Not covered (F5).
- **Plan gate exemption:** `loom-plan-checks-spec.md`, `loom-block-plan-format.md` and `gates_test` row. Covered.
- **Directive, rubric and discussion stencils and specs:** designer, implementer, orchestrator, review-fix, judge and fixer directives, the changes fragment, code-review and plan-review rubrics, discussion advisor, `loom-discussion-spec.md` and `raddle-proposal-spec.md`. Covered.
  - The plan spec, plan template and webster master only copy the declared bullets, so they need no change.
  - `raddle-template-agent.md:139` was not updated (F3).
- **Moved functions (`landingstrands.go`, `finalize_handoff.go`):** filelength ratchet lowered. Covered.
- **Commit messages and declared changes:** neither commit has a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The reinterpret test's wanted strings grew; no check was loosened. No PATTERN changes are declared, so none need to land.

**Findings**

F1 — BLOCKING, design, `internal/loomcli/localpattern_test.go:54-64`
- **Summary:** The test's `changeStore` fake stands in for `heddlecli.ChangeStoreAndRender`, which is another module of this repository. That breaks PATTERN-test-stand-ins.
- **Detail:** The fake reproduces heddlecli's rule of saving only when the change returns nil, and `wantSaves` asserts that copied rule. The real `changeStoreAndRender` can be driven over a `hubforge` hub, as `internal/heddlecli/cli_integration_test.go:593` already does.
- **Evidence:** `pattern/PATTERN-test-stand-ins.md`: "A test that crosses into another module drives the real module." and "when another module fills the seam in production, the fake simulates that module". The fake is at `localpattern_test.go` lines 54-64.

F2 — BLOCKING, consistency, `internal/heddlecli/importpattern.go:16` (also its `Long` text at line 26, and `internal/heddlecli/verbs.go:242`)
- **Summary:** The target name `pattern-file` is repeated as a literal, while its value is the unexported constant `patternFileTarget` in `internal/heddleengine/patterntarget.go:16`. That breaks the PATTERN-code-conventions named-constant rule.
- **Evidence:** `pattern/PATTERN-code-conventions.md`: "one named constant, declared once and referenced everywhere, never a repeated literal".

F3 — LOW, consistency, `internal/loomcli/raddlecontext.go:38`
- **Summary:** The doc says LivePattern answers from `PATTERN.md`, but `ReadRules` now includes the entries of `PATTERN.local.md`.
- **Other stale members of the same set:**
  - `internal/raddleparser/check.go:138` doc: "LivePattern reports whether the run's PATTERN.md holds the entry id."
  - `internal/raddleparser/check.go:364`: the refusal text "which PATTERN.md does not hold".
  - `contracts/stencils/raddle/raddle-template-agent.md:139`: "a live `PATTERN.md` entry".
- **Evidence:** `contracts/specs/raddle-proposal-spec.md:104` was updated to say "neither the worktree's `PATTERN.md` nor its `PATTERN.local.md` holds", so these four places now disagree with the spec.

F4 — LOW, consistency, `pattern/PATTERN-heddle-instructions.md:28-29`
- **Summary:** The background lists heddle's render paths as fabric's seam, `lym heddle render`, "`lym heddle set` and `remove`" and the config reconcile. It leaves out the two new paths that render into every live worktree after a save: `import-pattern` (`finishWrite` with render set) and the landing write (`ChangeStoreAndRender`).
- **Evidence:** The bullet the diff adds to the same file says the landing writes "through the write path the `lym heddle` verbs share", but the list above it was not extended.

F5 — MEDIUM, consistency, `contracts/stencils/darn/darn-fragment-make-change.md:60` and `contracts/stencils/darn/darn-fragment-make-change-gated.md:96`
- **Summary:** "with no parent name it in the change description" offers a route that no code reads, so the local entry's change never lands.
- **Detail:** Finalize's write reads only the decision record (`internal/loomcli/localpattern.go:39-50`, through `runRecordOf(...).path`). A change named only in `summary.md` is never written, and nothing tells the operator to write it by hand. The landing notice in `finalize_handoff.go` fires only when the write fails.

F6 — NIT, consistency, `internal/pattern/pattern.go:28`
- **Summary:** The `overviewMarker` comment still says the judge's and fixer's stencils "point at PATTERN.md instead". The diff changed `Directive`'s doc to "points at PATTERN's files", and the judge and fixer stencils now name both files.

**Tool calls**
1. Grep of the stencils and specs that mention PATTERN but not `PATTERN.local.md`, the exclude-list test fixtures, the shared-libs doc and the `PATTERN-heddle-instructions` lines 24-34 (the manifest held no stencil sweep or render-path list).
2. Grep of the PATTERN lines in the unchanged plan, rubric-brief, webster, gatefix, plan-spec, raddle-agent and parts stencils (to judge whether each needs the local form).
3. Read of `loom-plan-spec.md` lines 336-346 and the LivePattern tests (to check the departure passage and the tests of the changed reader).
4. Grep of the plan spec's fence rule and of docs naming heddle targets (to check that no rule document requires a card for every declared entry).
