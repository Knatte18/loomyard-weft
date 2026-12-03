# Read pull requests and open issues from real GitHub in network tests

The issue reads in `hubissues` were tested against hand-written GitHub answers only,
and the intake's listing of unrecorded open issues in `beamcli` had no test.
Two network tests now run them against the public `Knatte18/lym-test`, so a change in how GitHub answers can fail a test.
Both only read, and the hand-written servers stay for the offline tests.

- `TestRepo_ReadsRealGitHub` checks that `ListOpenIssues` leaves open pull request #2 out.
  It reads pull requests #2 and #3 through `GetIssue`, checking their fields.
  It checks that `ListIssueComments` returns as many comments for #3 as the pull request counts, oldest first.
  With a token it also runs `ReadIssue` and `ReadOpenIssues`, and checks their trust verdicts against the token's login.
  Without a token in `GH_TOKEN` or `GITHUB_TOKEN`, it reads unauthenticated and skips those verdict checks.
- `TestUnrecordedOpenIssuesOf_RealGitHub` runs the intake's listing over a forged hub's board and expects it to be empty.
  It is skipped without a token.

The one production edit splits `unrecordedOpenIssues`:
it still resolves the hub's repository, then calls the new `unrecordedOpenIssuesOf(repo, boardDir)`,
which lets the test name the repository to read.
Behaviour is unchanged.

The research report `no-fake-other-modules` and its index line record the new real-GitHub coverage.

## Design decisions

- `lym-test` holds pull requests and no issue, and the tests open none, so they read pull requests by number
  and assert fields and the verdict's consistency rather than fixed contents.
- Over an empty open-issue listing, the filter that drops issues the board already records never runs against real data,
  and no per-issue verdict from `ReadOpenIssues` is checked.
  Covering them needs a pinned open issue.
- `dobbyengine`'s intake cases stay on `intakeHarness`.
  Moving them to `beamcli` through `dobbyengine.Run` needs the whole loop's dependencies,
  including a recorded LLM session and a live orch for some cases, which do not exist yet.

## To check by hand

- Run both new tests with `GH_TOKEN` or `GITHUB_TOKEN` set.
  They were run without a token, so the `TrustVerdicts` subtest and `TestUnrecordedOpenIssuesOf_RealGitHub` skipped,
  and the authenticated reads have not run.
- Low severity, left as is: in `internal/hubissues/hubissues_realgithub_test.go`,
  `untrustedFor` derives the expected `Untrusted` value with the same rule as production's `untrusted`,
  over the output of the code under test, so a mistake in a rule both share would pass.
  An independent expectation would mean pinning pull request #3's authors as literals.
  The offline tests `TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin` and `TestReadOpenIssues_JudgesEachIssueApart`
  pin the rule with literal expectations.

## Merge danger

**Door:** two-way
**Blast radius:** beamcli
