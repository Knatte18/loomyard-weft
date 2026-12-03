## Goal

```markdown
## Seen (2026-12-02)

`intake-agent-guard` added hand-written GitHub answers: a `trustServer` in `internal/hubissues/hubissues_test.go`, and `GET /user` plus author logins in boardcli's `fakeInbox`.
`dobby-intake-triage` fed its dobbyengine intake tests hand-written values through the List, Notes, EntriesCreated, Level and Post seams,
in place of beamcli, hubissues, boardengine, hubgeom and orchcli,
and no test reaches beamcli's `unrecordedOpenIssues` or `bugNotes`, where the trust verdict and the bug-note filter live.
PATTERN-test-stand-ins asks for one GitHub stand-in and no stand-ins for other modules;
the orch accepted both gaps, since the operator rejected recorded replays as going stale.
The inventory `docs/research/no-fake-other-modules/mail-board.md` already lists the hubissues and boardcli rows for a later sweep.

## Idea

The sweep of those rows covers the `trustServer` and `fakeInbox` additions and the dobby intake seams.
It tests the GitHub reads against real GitHub on the network tier, as `prreview-real-github-test` does for the PR-review verb,
and tests `unrecordedOpenIssues` and `bugNotes` over a board written through boardengine's own writer.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): This task builds the board half only; the GitHub half waits for the network tier

Decision: This run tests beamcli's unrecordedOpenIssues filter and bugNotes over a board written through boardengine's writer, and moves the dobbyengine intake seam tests onto the real beamcli wiring wherever the seam is not GitHub. It adds no tier, no real-GitHub test and leaves trustServer in hubissues_test.go and boardcli's fakeInbox in place. The GitHub half (tier choice, test repository and token, whether the hand-written servers go) is filed as its own note, waiting on prreview-real-github-test.

Rationale: The network tier the record names does not exist on main and prreview-real-github-test, which adds it, is still in Darn-Write; adding it here would clash with that run's gate.yaml and Finalize changes, and the test repository and token question needs the operator.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - dobbyengine-intake-seams-not-moved-to-real-wiring (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
