---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "editPullRequest stops after a failed first Status, and restores in a defer under context.WithoutCancel with restoreTimeout, instead of a restore hook run through t.Cleanup. The defer runs on every return and panic, keeps the restore reading inside the scenario so a replay drives it too, and t.Cleanup covers no more, since neither runs on a test timeout or a killed process. A failed restore is a t.Errorf naming the pull request, its title and its body."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer report

## Changes

All findings chain into one group through the files they share, so they are one commit.
A second commit holds the self-check fixes.
A third rewraps the comments those two added that broke mid-sentence, one sentence per line, with no code change.

- F1: `scenarios_test.go` edits nothing after a failed first `Status` and restores in a defer.
- F2: `{pr-title}` and `{pr-body}` are bindings; compare mode compares each reading's step, failure and value.
  A title or body under six bytes fails the run.
  A run also fails when the pull request already held the scenario's text.
- F3: write mode saves nothing when a step failed.
- F4: error texts and kept headers get request paths and `#<number>` placeheld, and the replay binds headers.
- F5: a recorded failure replays with its bare text.
- F6, F7, F8: new tier0 tests and rows in `recordings_test.go`.
  The summary keeps "change order", since the test now pins it.
- F9: `keptHeaders` holds the redirect and rate-limit headers.
- F10: `placeholdPath` matches runs of segments and places owner and repo by position under `/repos/`.
- F11: a retried 401 is dropped; a failed body read is kept, and its error is returned unwrapped so the replay's text matches.
- `export_test.go` exposes the six-byte limit to the real-GitHub test.
- `_lym/landing/summary.md` is updated where these changes made it stale.

The first commit carries a `Loosened-Check` line for `TestRecordings_RealGitHub`.
`lym gate test ./internal/testkit/ghrec` passed after each of the three changes.
`TestRecordings_RealGitHub` was skipped there and has not been run, so no restore, compare or write path of it has executed.

## Self-check

- fix-consistency 1, LOW, `record.go` header stale after the 401 drop: fixed (the header no longer says every answer).
- fix-consistency 2, LOW, `Exchange.Err` doc: fixed.
- fix-consistency 3, LOW, skip message omits the six-byte need: fixed.
- fix-consistency 4, LOW, `placeholdReferences` doc wording: fixed.
- fix-affected-set 1, LOW, `X-Github-Otp` not kept: fixed.
- fix-affected-set 2, LOW, short whole query value stays literal: fixed with own change.
  Query values are placeheld except the number, which would also match a page number.
  An error text that quotes a query still keeps a short value there.
- fix-affected-set 3, LOW, no scenario row over a real `pullrequest.Client`: deferred, see below.
- fix-proposal 1, LOW, rate-limit headers make a replay depend on the clock: disputed, premise false for a recording write mode saves.
  The recording client is go-github too and runs the same `checkRateLimitBeforeDo` (go-github v75 `github/github.go:1064`),
  so a `Remaining: 0` answer mid-scenario fails the next step and nothing is written; after the last answer no request follows.
- fix-proposal 2, LOW, free-text title and body rewrite unrelated answer text: fixed with own change, merged with the next line.
- fix-code-correctness 1, LOW, same defect: fixed.
  Write mode replays the new recording over its scenario and saves only one that replays.

## Disputed

None among the review's findings.

## Deferred

- No tier0 row drives a scenario over a real `pullrequest.Client` (part of F6's premise, outside its `fix` key).
  `TestRecordings_Replay` runs no subtest until a recording exists, and making one needs a repository the operator names.
  `editPullRequest`'s new stop and restore behaviour is unexercised for the same reason.

## Rulings

None.
