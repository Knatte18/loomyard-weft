---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: decision
    origin: lens:code-tests
    location: internal/hubissues/hubissues_realgithub_test.go#untrustedFor
    summary: The TrustVerdicts subtest derives its expected Untrusted value through untrustedFor, which repeats production untrusted's formula over the read's own output, so a rule shared by both passes.
    fix: "Two choices. (a) Accept the formula check as the verdict's shape, which the Goal's Decided bullet asks for in place of fixed issue contents; the tier0 rows TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin and TestReadOpenIssues_JudgesEachIssueApart in internal/hubissues/hubissues_test.go already pin the rule with literal expectations. (b) Pin pull request #3's author and comment authors as literal constants in hubissues_realgithub_test.go, assert the read's authors equal them, and compute the expected verdict from those literals and the token login rather than from the read. Choice (b) asserts fixed contents, which that Decided bullet rules out. Unverified: that the test still fails once untrusted is broken under either choice."
---

### [LOW] The real-GitHub verdict check repeats the production formula

**Location:** `internal/hubissues/hubissues_realgithub_test.go:53-60`, used at lines 142 and 153.

**Issue:** `untrustedFor` judges the same authors with the same rule as `untrusted` in `internal/hubissues/hubissues.go`: any author unequal to the login, an empty author included, makes the read untrusted.
It runs on the output of the code under test, so a mistaken rule shared by the test and production passes.
That matches the rubric's tautological-test bullet.
An independent expected value would need the pull request's authors pinned as literals,
and the Goal's Decided bullet asks for the verdict's shape, not fixed issue contents.
The finding therefore goes to the parent as a choice.
The tier0 tests pin the rule with literal rows, so the gap is small.

## Handler notes

- Both new tests ran on this tree with `lym gate test --tier 4 ./internal/hubissues ./internal/beamcli`.
  The run had no token, so `TestRepo_ReadsRealGitHub` passed with its unauthenticated reads.
  Its `TrustVerdicts` subtest and `TestUnrecordedOpenIssuesOf_RealGitHub` skipped, each naming the missing token.
  The authenticated path did not run here.
- Calling `unrecordedOpenIssuesOf` instead of `unrecordedOpenIssues` makes the change the parent's entry asks for.
  `fabricengine.HubRepoURL` returns the recorded `.lym-warp` binding before origin.
  `hubforge` commits its own binding, so only a hand-written binding record could point the unsplit function at `lym-test`.
  The board filter and the verdicts sit in `unrecordedOpenIssuesOf`.
  The URL resolution that stays behind is covered by `internal/fabriccore/warpbinding_test.go` and `internal/boardcli/cli_test.go`.
  The change description's reasons hold.
- Over the empty listing, each assertion catches a narrow set of breaks.
  The `ListOpenIssues` loop fails if pull request #2 gets in.
  The beamcli test fails if the board load or the token and listing reads fail, or if a pull request gets in.
  The recorded-issue filter branch never runs, which the parent's added entry defers to a pinned issue.
  The doc comments claim no more than that.
- Tier fit: both tests open with `tiergate.Require(t, 4)`.
  The hub's tier4 is `manual` and `diff_only`, and the token handling follows `TestReview_RealGitHub`.
  Each skip names the missing token.
- The research outcome lines are accurate, match between the preamble and the index, and keep `status: acted-on`.
  `mail-board.md`'s rows still describe their stand-ins, and the rule leaves the rest of the report as it was, so they need no change.
- F1 came from the code-tests lens as class `design`.
  It is kept as `decision`, because its one independent fix asserts fixed issue contents, which the Goal's Decided bullet rules out.
