# Real-GitHub intake test filters out a pinned open issue once recorded

The real-GitHub test of `unrecordedOpenIssuesOf` read `Knatte18/lym-test` when it held only pull requests,
so it could check only that the listing came back empty.
It never saw the board's recorded-issue filter drop an issue, nor a trust verdict on a real open issue.
The repository now holds issue #5, an open issue with one comment that is kept open for this test.

`TestUnrecordedOpenIssuesOf_RealGitHub` in `internal/beamcli/dobbyintake_realgithub_test.go` now:

- reads the token's login and issue #5, and fails loudly if #5 is no longer an open issue with one comment;
- checks the listing holds #5, judged untrusted exactly when the issue's author or its comment's author is not the token's login, and leaves pull request #2 out;
- records #5 on a fresh hub's board through `boardengine`'s `ImportIssue`, the writer intake itself uses;
- checks the listing afterwards equals the first listing less #5.

## Design decisions

- The listing is checked to hold #5 rather than to equal exactly `[#5]`, so another open issue on the public repository does not fail the test.
  The second listing is still compared exactly, against the first less #5.
- The expected verdict comes from the authors `ReadIssue` returns, compared to the token's login, rather than from the `Untrusted` field the code under test computes.
- The comment on the repository constants in `internal/hubissues/hubissues_realgithub_test.go` no longer says the repository holds no issue.

## Merge danger

**Door:** two-way
**Blast radius:** beamcli
