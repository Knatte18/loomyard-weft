```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow or prose-asserting tests.

**Per critical behaviour, the test that pins it**

1. **The verify gate refuses a dirty tree before its lints.** This is the bug fix (#383): before it, the gate returned a lint finding the worktree had already fixed.
   - Pinned by `TestVerifyGate_RoundScenario`, first round (`internal/loomshed/verifygate_integration_test.go:450-468`). The round commits a wrapped comment, fixes it without committing, and expects `uncommitted changes` and `a/wrapped.go`, with no `a/wrapped.go:3`.
   - On the old code the gate returned the `a/wrapped.go:3` lint finding, so this assertion fails there.
   - The darn form reaches the same check (`verifygate.go:126-132`). No separate test is needed.
2. **The gate's comment-lint findings name `lym loom lint-comments --base <lint base>`.**
   - Pinned by the same round's second `runGate` (`verifygate_integration_test.go:472-477`). It expects the literal `` `lym loom lint-comments --base <initial>` ``.
3. **`lym gate test --gate <key>` lints comments from the parent merge base, so it reads committed comments, and names that base in its way forward.**
   - Pinned by the new step in `TestGateTest_DiffBaseDerivation` (`internal/gatecli/scopes_integration_test.go:730-741`). It commits a wrapped comment on a clean tree and expects exit 1, `lib/wrapped.go:3: wrapped break`, and `--base <mergeBase>`.
   - The old code linted against HEAD, so this step fails there.
   - It is a step in the existing broad test, not a new top-level test.
4. **The cold fixer prompt states the time budget it is given.** This is not critical: no wrong landing, data loss or record corruption follows if it breaks.
   - Covered anyway by `TestRenderPrompt` (`internal/gatefixer/prompt_test.go:52`).
   - The callers' `Timeout` wiring and the other `timeBudgetText` branches have no tests. Under the lens rules that is not a finding.
5. **`commentLintBase` falls back to HEAD and prints a line when the merge base can't be read.** This is a single branch and not critical, so there is no finding.

**Findings**

- **LOW | consistency | `internal/gatefixer/prompt_test.go:52`**: The new assertion checks a stencil's static prose. The wanted string `"Your time budget is 25 minutes"` includes the frame's wording `Your time budget is` (`contracts/stencils/gatefix/gatefix-frame-cold.md:34`), not only the value the code renders. Rewording the stencil breaks the test without any behaviour changing.
  - Fix: assert the rendered value alone, `"25 minutes"`. It comes from `timeBudgetText` and is a worked literal from the test input `25 * time.Minute`.

**No finding**

- The first round of `TestVerifyGate_RoundScenario` no longer checks that an untracked wrapped comment stays out of the lint findings.
- The new code fails any untracked file as a dirty path before the lint runs, which the new `uncommitted changes` assertion checks. That is stricter than the old check, not looser.
- No narrow test the diff adds could be folded into a broad one.

Tool calls: none. I created no throwaway repository.
