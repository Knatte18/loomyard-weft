# Issue-read tests run against real GitHub

`intake-github-real-reads` · Task · enhancement, board, testkit · running · Code-Burler-Review

## Seen (2026-12-03)

`intake-github-stand-ins` built only the board half of its record, and its Code-Review accepted a gap unconverged: dobbyengine's intake seam tests did not move onto beamcli's real wiring.

- `trustServer` in `internal/hubissues/hubissues_test.go` and `GET /user` plus author logins in boardcli's `fakeInbox` are hand-written GitHub answers,
  and no test reads issues from real GitHub.
- `TestHubIntakeDeps_ReadsTheBoard` (`internal/beamcli/dobbyintake_integration_test.go`) drives the real `Level`, `Notes` and `EntriesCreated` seams over a board written through boardengine.
  No beamcli test reaches `unrecordedOpenIssues`, neither its recorded-issue filter nor its trust verdicts:
  a test feeding it hand-written `hubissues.IssueRead` values was removed in the run as a forbidden stand-in.
- dobbyengine's `intakeHarness` keeps its List, Level, Notes, EntriesCreated and Post closures.
  Their rows in `docs/research/no-fake-other-modules/mail-board.md` name the route: the cases move to beamcli through the exported `dobbyengine.Run`.
  A case whose tick starts an agent also needs the real listing, one that runs an agent a recorded LLM session, and one that reads a posted line a live orch.

`prreview-real-github-test` (`117e102cd`) has landed the network tier's first real-GitHub test, `TestReview_RealGitHub` in `internal/prreview`:
it reads a pinned open pull request of the public `Knatte18/lym-test`,
unauthenticated unless `GH_TOKEN` or `GITHUB_TOKEN` is set.
It also added `gate.tiers.<tier>.diff_only`, so a `--gate` call runs such a tier only over the packages the diff reaches.

## Decided (orch, full autonomy, 2026-12-03)

- The reads run against the public `Knatte18/lym-test`, as `TestReview_RealGitHub` does, and assert the issues' fields and the trust verdict's shape, not fixed issue contents.
  The test creates no issue or comment on GitHub.
- The token comes from `GH_TOKEN` or `GITHUB_TOKEN`, as in `TestReview_RealGitHub`.
  Without one, the test runs the unauthenticated reads and skips the trust-verdict rows with a stated reason.
- The hand-written servers stay for the fast tiers, as the `prreview` tests keep theirs.

## Idea

- Test the issue reads against real GitHub in `tier4`, `unrecordedOpenIssues`' filter and verdicts included.
- Drive dobbyengine's intake cases through `dobbyengine.Run` over beamcli's `hubIntakeDeps` on a hubforge hub at tier1, and delete the matching `intakeHarness` closures.
