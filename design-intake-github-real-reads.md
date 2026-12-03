# Issue-read tests run against real GitHub

`intake-github-real-reads` · Note · enhancement, board, testkit

Depends on: [`prreview-real-github-test`](design-prreview-real-github-test.md), [`intake-github-stand-ins`](design-intake-github-stand-ins.md)

## Seen (2026-12-03)

`intake-github-stand-ins` built only the board half of its record.
Its GitHub half stays open: `trustServer` in `internal/hubissues/hubissues_test.go` and `GET /user` plus author logins in boardcli's `fakeInbox` are hand-written GitHub answers,
and no test reads issues from real GitHub.
The trust verdict needs at least one open issue by the token's own login and one issue or comment by another account.

## Idea

Once `prreview-real-github-test` has added the network tier, test the issue reads against real GitHub there.
Open questions for the operator before it runs:

- which repository the reads run against, a dedicated test repository holding such issues or a public one asserting only fields and the verdict's shape;
- how the test finds its token;
- whether the hand-written servers go, or stay for the fast tiers as `prreview-real-github-test` keeps its own.
