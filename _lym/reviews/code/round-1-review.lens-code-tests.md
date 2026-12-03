```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **The open listing leaves pull requests out.** If this broke, the intake would take a pull request in as an issue and write a wrong board entry.
   - At tier4, `TestRepo_ReadsRealGitHub` pins it: the `ListOpenIssues` loop fails on PR #2 (`internal/hubissues/hubissues_realgithub_test.go:78-82`).
   - At tier0, `TestListOpenIssues_PaginatesAndExcludesPullRequests` pins it (`internal/hubissues/hubissues_test.go:111`).
   - `TestUnrecordedOpenIssuesOf_RealGitHub` asserts it again, through `ReadOpenIssues`.
2. **The trust verdict.** This guards untrusted text from reaching the intake agent unmarked.
   - At tier0, `TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin` and `TestReadOpenIssues_JudgesEachIssueApart` pin it with literal expectations (`hubissues_test.go:483-517`, `527-543`).
   - At tier4, the `TrustVerdicts` subtest checks it on PR #3, but only against a copy of the production formula (finding 1).
   - The open-issue verdict loop runs over an empty listing, so it checks nothing.
3. **The recorded-issue filter in `unrecordedOpenIssuesOf`.** If this broke, an issue the board already records would be taken in again as a duplicate entry. No test pins it.
   - The beamcli test runs over an empty listing, so the `recorded[...]` branch never runs (`dobbyintake.go`, the loop after `ReadOpenIssues`).
   - This is no finding: the record's `Added after Discussion` entry "Real reads use lym-test's pull requests, with no pinned issue" explicitly defers a filter test over a real open issue to a board note.
4. **Comments come oldest first, as many as GitHub counts.**
   - At tier4, `TestRepo_ReadsRealGitHub` pins it (`hubissues_realgithub_test.go:114-124`).
   - At tier0, `TestListIssueComments_PaginatesOldestFirst` pins it (`hubissues_test.go:228`).
5. **The split of `unrecordedOpenIssues` keeps its behaviour.**
   - Its URL resolution and `Open` call are not critical, so a missing test there is no finding.
   - `unrecordedOpenIssuesOf` is reached from `main` through `unrecordedOpenIssues`, so `PATTERN-test-only-code` holds.

**Narrow tests:** none to merge. `TestUnrecordedOpenIssuesOf_RealGitHub` calls an unexported beamcli function, so `TestRepo_ReadsRealGitHub` cannot hold it, and the record asks for it in so many words: "runs unrecordedOpenIssues over the empty listing". Flagging it as redundant would be a finding against the answer key.

**Findings**

1. **Tautological verdict expectation.**
   - Severity: LOW. Class: design.
   - Location: `internal/hubissues/hubissues_realgithub_test.go:53-60`, used at lines 142 and 153.
   - Summary: the test helper `untrustedFor` computes the expected `Untrusted` value with the same formula as production `untrusted` (`internal/hubissues/hubissues.go`, `func untrusted`). Any author is unequal to the login, and an empty author counts as other. So the tier4 assertion "untrusted exactly when an author is not the token's login" passes whenever production and test share a mistaken rule.
   - Independent value: PR #3's authors are fixed on GitHub. Assert `want := !(every author of PR #3 == login)` from a pinned author literal for `realClosedPull`, or drop the verdict-equality assertion and rely on the tier0 literal rows. The tier0 rows already pin the rule, so the cost is low.
   - Evidence: `hubissues_realgithub_test.go:53-60`, `:142`, `:153`; `hubissues.go` `untrusted`; tier0 literal rows at `hubissues_test.go:494-496`.

Tool calls:
- `grep` of the test list and `Untrusted` assertions in `internal/hubissues/hubissues_test.go`. The manifest named only `trustServer`'s location, not which tier0 tests pin the verdict with literals.

No throwaway repositories were created.
