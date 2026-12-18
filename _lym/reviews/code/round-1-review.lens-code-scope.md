```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the record's goal points and its `Added after Discussion` entry, both ways.

**Decisions**
- **G1**, the board entry's goal: have the implementing gates run the guards tier.
- **G2**, the board entry's goal: every test a run adds or changes runs once in its tier, or is reported as not run, so the review sees it.
- **AaD**, the 2026-12-18 `Added after Discussion` entry, with three parts:
  - **A**: mark the dead-code guard `darn-guards upkeep`.
  - **B**: a `--gate` key of scope own gets the edited-tier run and the unrun-changed-test lines.
  - **C**: a passing verify gate writes the unrun lines to a file in the verify dir, and the Code-Review prompt and rubric tell the reviewer to read it.

**Changes and what they trace to**
1. **Guard marker.** `cmd/lym/testonlycode_linux_test.go` now carries `//lym:only darn-guards upkeep`, and `pattern/PATTERN-test-only-code.md` and `pattern/PATTERN-test-speed.md` were updated to match. Traces to A and G1; the pattern edits are forced by the marker change.
2. **Scope own runs the edited tier and names unrun tests.**
   - Code: `internal/gatecli/scope.go` (the `ownScope` block, `mergedModules`, the doc and field comments) and `internal/gatecli/run.go` (printing without the scope-form guard).
   - Comments and messages: `internal/gatecli/cardtiers.go`, `internal/gatecli/changereach.go` warnings, `internal/gatecli/doc.go`, `internal/gatecli/stepsdoc.go`, `internal/gateslot/template.yaml`.
   - Test: the new step in `TestGateTest_ScopeFlows`.
   - Traces to B and G2. The comment, doc and template edits and the test are forced by it.
3. **`internal/gatecli/scopecards.go` split out of `scope.go`.** Forced by change 2: `scope.go` grew, and the commit message names the file-length cap (`PATTERN-file-length`).
4. **Record lifecycle.**
   - New code: `gateslot.UnrunTestsPrefix` and `UnrunTestLines`, `verifytree.WriteUnrunTests` and `ReadUnrunTests` with their doc in `internal/verifytree/doc.go`, and `recordsUnrun` with `recordUnrunTests` in `internal/loomshed/verifygate.go`.
   - Wiring: `internal/shedrecipe/entries_gate.go` passes `true`, `internal/shedrecipe/entries_gatefixer.go` passes `false`, and the `internal/shedrecipe/seam_enforcement_test.go` comment is updated.
   - Tests: the loomshed and webstercli call sites are updated, and `TestVerifyGate_Scenario` gains a new step.
   - Traces to C and G2. The prefix constant in `internal/gatecli/cardtiers.go` and the test call-site updates are forced by it.
5. **Review consumption.**
   - Code: `RubricNotes.UnrunTests` and the `unrun_tests` fill in `internal/shedadapters/rubric.go`, and `reviewRubricNotes` reading the record in `internal/shedrecipe/entries_burler.go`.
   - Stencils: the full rubric's new dimension and `## Changed tests left unrun` section, and one new dimension line in the brief rubric.
   - Tests: the `TestReadRubric` row and the allowlist in `contracts/stencils/rubric_test.go`.
   - Traces to C and G2. The tests and allowlist are forced by it.

None of the changes traces to no decision.

**Decisions and the changes that build them**
- **G1:** change 1.
- **G2:** changes 2, 4 and 5, with gaps (findings 1 and 2).
- **A:** change 1.
- **B:** change 2, with gaps (findings 1 and 2).
- **C:** changes 4 and 5, partial for the Bouncer rows (finding 3).

**Findings**

1. **MEDIUM, scope.** Location: `internal/gatecli/scope.go:408`, together with `internal/loomcore/treescope.go:32`. The tree-scoped Darn-Write verify call gets none of B's edited-tier run or unrun lines.
   - Evidence: `darnTreeScope` (`internal/loomcli/darnwiring.go:150`) returns `TreeScopedCommand(keyCall, targets)`, which appends explicit targets (`internal/loomcore/treescope.go:33`).
   - With explicit targets, `withGateScope` returns before applying the key's scope (`internal/gatecli/scope.go:138`), and `computeScope` returns `scope{form: scopeTargets}`, so `changesRead` stays false.
   - The gate then writes an empty record on that pass (`internal/loomshed/verifygate.go`, `recordUnrunTests(verifyDir, res.Log)` with no matching lines), so the review reads `none`.
   - This hub sets `tree_scope` (`tools: ./tools/...` in `_bolt/_lym/config/darn.yaml`), so a change only under a configured tree leaves the decision unbuilt.
   - Fix: give the tree-scoped command the same changed-test naming, or record the gap in the change description.

2. **MEDIUM, scope.** Location: `internal/gatecli/scope.go:408`. When `gate.risk.high_paths` widens a key of scope own, that key's call gets neither the edited tier nor the unrun lines.
   - Evidence: `ownScope` requires `!highRiskChange(...)`, and the new block at `internal/gatecli/scope.go:446-451` runs only under `ownScope`.
   - So a darn-write or code-burler-fix call on a high-risk change names no unrun changed test.
   - B reads "a --gate key of scope own gets …"; the `internal/gatecli/doc.go` hunk states the same without the exception.
   - Fix: apply the edited tier and unrun lines whenever the key's configured scope is own, or name the bound in `internal/gatecli/doc.go`, `internal/gatecli/stepsdoc.go` and the change description.

3. **LOW, scope.** Location: `contracts/stencils/loom/loom-rubric-code-review-brief.md:43`. C reaches the Code-Bouncer rows only as a dimension name, without the record.
   - Evidence: the brief rubric adds "Changed tests left unrun" as a dimension but has no `{{.unrun_tests}}` section.
   - `Bouncer.rubricNotes` (`internal/shedadapters/bouncer.go:1866`) does not fill `UnrunTests`.
   - So the Code-Bouncer's seed and judge, which are part of the Code-Review segment C names, get the dimension without the record it reads.
   - Fix: give the brief form the section, and fill `UnrunTests` in `Bouncer.rubricNotes` (or pass it through config).

Tool calls: none. Throwaway repositories created: none.
