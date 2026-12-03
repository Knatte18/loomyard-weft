# Issue-read tests run against real GitHub

`intake-github-real-reads` · Note · enhancement, board, testkit

Depends on: [`prreview-real-github-test`](design-prreview-real-github-test.md), [`intake-github-stand-ins`](design-intake-github-stand-ins.md)

## Seen (2026-12-03)

`intake-github-stand-ins` built only the board half of its record, and its Code-Review accepted two gaps unconverged:

- `trustServer` in `internal/hubissues/hubissues_test.go` and `GET /user` plus author logins in boardcli's `fakeInbox` are hand-written GitHub answers,
  and no test reads issues from real GitHub.
- `TestHubIntakeDeps_ReadsTheBoard` (`internal/beamcli/dobbyintake_integration_test.go`) hand-writes `hubissues.IssueRead` values, trust verdicts included,
  to test the recorded-issue filter split out of `unrecordedOpenIssues`.
- dobbyengine's `intakeHarness` keeps its Level, Notes and EntriesCreated closures.
  The run said moving them onto beamcli's real wiring needs a test-only exported tick entry, but the exported `dobbyengine.Run` already runs the intake step.

The trust verdict needs at least one open issue by the token's own login and one issue or comment by another account.

## Idea

- Once `prreview-real-github-test` has added the network tier, test the issue reads against real GitHub there,
  and drop the hand-written `IssueRead` values for hubissues' real reader.
- Drive dobbyengine's intake cases through `dobbyengine.Run` over beamcli's `hubIntakeDeps` on a hubforge hub at tier1, and delete the matching `intakeHarness` closures.

Open questions for the operator before it runs:

- which repository the reads run against, a dedicated test repository holding such issues or a public one asserting only fields and the verdict's shape;
- how the test finds its token;
- whether the hand-written servers go, or stay for the fast tiers as `prreview-real-github-test` keeps its own.
