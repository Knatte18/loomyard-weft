---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (fixed as proposed), commit `6c32d1642`: applied ruling `arbiter-r1-63b137`.
  - `docs/tenter-network.md`: line 121 and line 124 narrowed to the routes;
    a paragraph under `## What tenting disables` says only the four listed refuse,
    and that PR-Review's push and pull-request writes, `lym beam pr`, `lym beam ready`, `lym beam pr close` and pair teardown's close are not refused.
  - Blanket clause dropped from `internal/landingshed/deps.go`, `internal/landingshed/handback.go`, `internal/boardcli/doc.go`,
    `internal/boardcli/intake.go` (both Long texts), `internal/boardcli/intakestart.go`, `internal/selfreportcli/cli.go` (package doc and `tentedRefusal`)
    and `plugins/ly/skills/board/SKILL.md`; `tentedCloseRefusal` now reads ", which lym refuses inside a tent;".
  - Same clause also dropped from the doc comment of `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload` (`internal/boardcli/intake_test.go:618`), which the review did not list.
  - No test assertion changed: the `InsideATent` row's prefix and the selfreport row's "file the report as a board note" still match. No red-check needed.
  - Gate: `lym gate test ./internal/boardcli ./internal/selfreportcli ./internal/landingshed` passed, 1326 passed, 0 failed. `lym loom lint-comments` passed.
- Self-check follow-up, commit `cb1bb0885`: `docs/tenter-network.md` line 125 now bounds the block's routes, not every REST write;
  the new paragraph adds that a detached push refuses nothing inside a tent and waits for a pusher started outside it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: line 125 still claimed no REST write passes, against the new paragraph — fixed (`cb1bb0885`), as "The block's routes allow no ..." rather than the lens's "The `github-api` route", since the line also bounds `git-receive-pack` on the `github` route.
- fix-proposal, LOW: "Only these four refuse" left out the detached push a tent skips (`internal/runpusher/start.go:175`) — fixed (`cb1bb0885`) by a sentence naming the skip.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round as a message; F1 carried ruling `arbiter-r1-63b137` through its `fix` key and was fixed as above.
