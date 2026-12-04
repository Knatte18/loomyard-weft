# Real-GitHub test of the intake filter over a pinned issue

`TestUnrecordedOpenIssuesOf_RealGitHub` could not exercise the recorded-issue filter or the trust verdict of `unrecordedOpenIssuesOf`.
`Knatte18/lym-test` held only pull requests, so the listing was always empty.
The repository now holds issue #5, an open issue with one comment, kept open for this test, and the test reads it.

## What changes

The change touches tests and their comments only; no production code changes.

- `internal/beamcli/dobbyintake_realgithub_test.go`: the test now
  - checks that #5 is an open issue, not a pull request, with one comment, both written by `Knatte18`;
  - lists the unrecorded issues and requires #5 in the listing with `Untrusted` set exactly when the token's login is not `Knatte18`, and pull request #2 out of it;
  - records #5 on the hub's board through `boardengine.ImportIssue`, carrying the same `Untrusted` verdict;
  - lists again and requires the earlier listing less #5.
- `internal/hubissues/hubissues_realgithub_test.go`: a comment now says the repository holds open issues.

## Design decisions

- The expected trust verdict is derived from the token's login at run time, so the test passes for the repository owner's token and for any other token.
- The test fails early with a message naming the pinned issue when the repository no longer matches, rather than reporting a misleading filter failure.
- The test requires the pinned issue and the absence of pull request #2 instead of the exact listing, so other open issues in `lym-test` do not break it.
- The test calls `boardkit.InstallReplay`, which registers the board and hub-event Bolt replayers that a test binary never registers itself, so recording the issue can replay.

## To check by hand

The test runs only under the real-GitHub test gate and skips without `GH_TOKEN` or `GITHUB_TOKEN`; it was not run against GitHub in this change.
Run it once with a token and confirm it passes and that issue #5 and pull request #2 are still open.

## Merge danger

**Door:** two-way
**Blast radius:** tests
