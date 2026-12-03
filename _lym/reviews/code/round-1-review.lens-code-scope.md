```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and listed the goal points no change builds.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds six "What to do" points and the record has no `Added after Discussion` entries.
- G1: check for a dirty tree before the lints, or name the dirty paths.
- G2: name `lym loom lint-comments` with the gate's base in the cold fixer prompt and in the writer prompts of gated rows.
- G3: make `lym gate test --gate <key>` lint comments from loom's verify gate base, or print that it did not lint them.
- G4: tell the cold fixer to commit each reported fix before a wider gate, and tell it its time budget.
- G5: say how a fixer treats a test failure outside its report.
- G6: consider not charging a comment-lint-only rejection against the attempt budget.

**Per change**
- C1, the dirty check in `internal/loomshed/verifygate.go` NewVerifyGate before the headroom and comment lints, with its doc lines: G1.
- C2, the `dirtyResult` findings text ("the gate ran no lint and no verify command") and its doc: forced by C1.
- C3, `commentLintFindings` naming `lym loom lint-comments --base <lintBase>`: G2, through the findings that reach the writer re-prompt and the fixer report.
- C4, the `TestVerifyGate_RoundScenario` first-round rewrite: forced by C1 and C3.
- C5, the comments base in `internal/gatecli`, with its callers and tests:
  - covers `runLints(..., commentBase)`, `commentLintBase`, the run.go call sites and `doc.go` "Lint steps";
  - also covers the `failurereport_integration_test.go` signature updates and the `TestGateTest_DiffBaseDerivation` step;
  - traces to G3.
- C6, the time budget, which traces to G4:
  - `PromptInputs.Timeout`, `timeBudgetText` and the `time_budget` marker in `gatefix-frame-cold.md`;
  - the frame sentence "Your time budget is …";
  - the `Timeout:` lines in detachfixer, loomcli, weaverengine and websterengine;
  - the markers_test row and the `TestRenderPrompt` assertion.
- C7, the frame section "Comment line findings" naming `lym loom lint-comments` with the report's `--base`: G2.
- C8, the commit-before-wider-gate rule in `gatefix-body-darn.md` and `webster-body-verify-fix.md`: G4.
- C9, the unlisted-failure rule in the same two bodies (name it in the reply and stop): G5.
- Unrequested scope: none.

**Per decision**
- G1: C1, with C2 and C4 forced. Built.
- G2: C3 and C7. Built for the cold fixer. For writers it is built only through the gate findings in their re-prompt; see F3.
- G3: C5. Built only for keys that declare a `comments` lint, and its base differs from loom's after a parent merge; see F1 and F2.
- G4: C6 and C8. Built.
- G5: C9. Built.
- G6: no change. The goal asks only to consider it, and the summary records the decline with a reason. Not a gap.

**Findings**

1. **F1. MEDIUM, class scope.** Location: `internal/gatecli/run.go:95,218` and `internal/gatecli/failurereport.go:123-148`.
   - Summary: G3's "or print that it did not lint them" is not built for a key that declares no `comments` lint. In this hub that is `darn-write`, the very key the issue names.
   - What happens: a `--gate darn-write` call still runs no comment lint and prints nothing saying so. A fixer's pass therefore still says nothing about the comments loom's gate rejects.
   - Evidence:
     - `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/gate.yaml:67`, `darn-write: {tiers: [0, 1], scope: own, reports: []}`, holds no lints.
     - `internal/gateslot/template.yaml:37`: only the `card` key lists `comments`.
     - `runLints` only loops over the key's `Lints`.
   - Fix: when a `--gate` key's `Lints` lacks `comments`, print a line saying the call did not lint comments. The line should name `lym loom lint-comments --base <commentLintBase>` as the check.

2. **F2. MEDIUM, class scope.** Location: `internal/gatecli/failurereport.go:160-173` (`commentLintBase`).
   - Summary: G3 asks for "the same base as loom's verify gate", but after a parent merge the gate key's lint base can differ from the darn gate's.
   - Why it differs:
     - The key's lint takes the merge base with the local parent branch, from `parentMergeBase` at `internal/gatecli/scope.go:1011-1029`.
     - The darn gate takes `taskMergeBase` at `internal/loomcli/subjects.go:120-145`: the merge base with the merge record's `MergedTip`, whose doc says "The local parent branch can lag a tip the task merged."
     - With a lagging local parent, the key lints from an older base. It then reports comment lines the parent brought in, and its way forward names a `--base` other than the one the gate's findings name.
   - Fix: derive the comments base the way `taskMergeBase` does: the merge record's `MergedTip` first, then the parent branch as the fallback.

3. **F3. LOW, class scope.** Location: `internal/loomshed/verifygate.go:295-296`.
   - Summary: G2 asks to name `lym loom lint-comments` "in the writer prompts of gated rows". The diff delivers it only inside comment lint findings.
   - Effect: a writer sees the verb only after a rejection that already cost an attempt. No writer stencil names it up front.
   - Evidence: the summary's "No writer stencil was changed." The goal text is in `_lym/discussion/decision-record.md` "What to do", bullet 2.
   - Fix: name `lym loom lint-comments --base <merge base>` in the Darn-Write and Code-Burler-Fix writer stencils' gate guidance, or have the parent record that findings-only delivery meets the point.

I made no tool calls and created no throwaway repositories.
