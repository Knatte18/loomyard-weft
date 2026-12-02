# Issue-read tests drop their hand-written GitHub servers

`intake-github-stand-ins` · Note · enhancement, board, testkit

## Seen (2026-12-02)

`intake-agent-guard` added hand-written GitHub answers: a `trustServer` in `internal/hubissues/hubissues_test.go`, and `GET /user` plus author logins in boardcli's `fakeInbox`.
PATTERN-test-stand-ins asks for one GitHub stand-in; the orch accepted the gap (its review F3), since the operator rejected recorded replays as going stale.
The inventory `docs/research/no-fake-other-modules/mail-board.md` already lists the hubissues and boardcli rows for a later sweep.

## Idea

The sweep of those rows covers the new `trustServer` and `fakeInbox` additions, and tests them against real GitHub on the network tier, as `prreview-real-github-test` does for the PR-review verb.
