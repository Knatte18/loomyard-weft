# Issue-read tests run against real GitHub

GitHub's answers to the issue reads were only ever simulated by hand-written HTTP servers,
so a change in how GitHub answers them would pass every test.
This change adds two network tests that read the public `Knatte18/lym-test` repository, as `TestReview_RealGitHub` in `internal/prreview` does.
Neither test creates an issue or a comment.

## What changes

- `internal/hubissues/hubissues_realgithub_test.go` adds `TestRepo_ReadsRealGitHub`.
  It reads pull requests #2 (open) and #3 (closed, with a comment) through `GetIssue` and `ListIssueComments`,
  and checks each field's shape rather than fixed contents: number, state, pull request mark, URL, title, author, creation time,
  and comments oldest first, as many as the pull request counts.
  It also checks that `ListOpenIssues` leaves the open pull request out.
  With `GH_TOKEN` or `GITHUB_TOKEN` set, a `TrustVerdicts` subtest reads the token's login and checks `ReadIssue` and `ReadOpenIssues`.
  It checks that each verdict is untrusted exactly when an author differs from that login,
  and that the fresh reads carry the same comments and issues the plain calls returned.
  Without a token that subtest is skipped, naming why.
- `internal/beamcli/dobbyintake.go` splits `unrecordedOpenIssues`:
  it still resolves the hub's repository URL and opens it,
  then hands the `hubissues.Repo` to the new `unrecordedOpenIssuesOf`, which reads the board and filters the open issues it records.
  Behaviour is unchanged.
- `internal/beamcli/dobbyintake_realgithub_test.go` adds `TestUnrecordedOpenIssuesOf_RealGitHub`.
  It runs that filter over a hubforge hub's board against `lym-test`, and expects an empty listing with the open pull request left out.
  It needs a token, since the read judges authors against the token's login, and is skipped without one.
- The `no-fake-other-modules` study's outcome, in its preamble and the research index, notes the new test.

Both tests sit in the network tier, beside the existing hand-written servers, which stay for the fast tiers.

## Design decisions

- `lym-test` holds no issue, only pull requests, and opening one would be a write to GitHub.
  The tests therefore read pull requests through the issue calls, and the recorded-issue filter runs over an empty listing.
  A filter test over a real open issue waits on a pinned issue in that repository.
- The beamcli test calls `unrecordedOpenIssuesOf` with the repository opened directly.
  A hubforge hub records its own code URL as its binding, which wins over its origin remote, so the hub cannot point at `lym-test`.
  `unrecordedOpenIssues` keeps only the URL resolution, which other tests already cover.
- Driving dobbyengine's intake cases through `dobbyengine.Run` over beamcli's wiring is left out.
  `Run` needs every dependency of the dobby's loop, and those cases also need a recorded LLM session and a live orch, neither of which exists yet.

## Merge danger

**Door:** two-way
**Blast radius:** beamcli
