---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (`4e10c29a7`): recorded all four files under `internal/testkit/tmuxrec/testdata/` again from real tmux 3.6 with `lym gate test --tier 2 ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write testdata`, and committed them as the recorder wrote them.
  Besides pids, times and ages, the recorder's answers differ in places: a window name reads `bash` where it read `tmux` in `session-ends.json`, and one pane capture in `session-paste.json` no longer holds the echo line above the prompt.
  The fact the review left unverified holds: the tier0 and tier1 runs passed over the re-recorded files for `tmuxrec`, `loomcli`, `battencli`, `landingshed`, `loomrecipe`, `battenrecipe`, `shedbuild`, `shedrecipe` and `envkit`.
- **F2** (`564387f45`): `Replay` counts the calls it answers, and `PlayOutside`'s cleanup fails a test whose replay no call reached; the doc comment says so.
  A replay that only refused calls reports those calls alone.
  The fact the review left unverified holds: the notice tests and the PR review mail test passed at tier1 with the check in place.
- **F3** (`564387f45`): added `internal/testkit/tmuxrec/playoutside_test.go` (tier0), with rows for an answered call, an unanswered call and no call.
- **F4** (`3f5316c0a`): the inventory row names `prreview_mail_integration_test.go`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, `_lym/landing/summary.md` says the recordings were not recorded again: deferred.
- fix-consistency, LOW, `_lym/landing/summary.md` omits the no-call failure of `PlayOutside`: deferred.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

Both items are in `_lym/landing/summary.md`, a run record outside this fixer's write surface; whoever owns the change description needs to update it.

- The bullet "The placeholder went into the stored recordings without re-recording them" is now false, as is "Their source lines stay as recorded": all four files were recorded again from real tmux in `4e10c29a7`.
- The `PlayOutside` description names only the failure on an unanswered call; it now also fails a test whose replay no call reached.

## Rulings

None.
