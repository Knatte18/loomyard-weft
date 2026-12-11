---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The new method takes the slug reader as a parameter instead of calling c.beamSlug itself, and replaces restartExitRelaunched instead of calling it. The unverified fact is false: the start harness has no beamSlug fake and its location is no git repository, so fabricengine.PrimeName cannot answer there."
  - id: F3
    disposition: fixed
---

## What changed

Commits `b5d5e62ba` (F1, F2, F3) and `24c81e95d` (self-check).

- **F1:** `recordSessionID` clears `ExitRelaunch` when a reading replaces a recorded session id, and keeps it on a first fill.
  The `State.ExitRelaunch` comment and `internal/orchengine/doc.go` say so.
  The unverified fact holds: a Claude resume launches under the resumed id (`internal/shuttleengine/claudeengine/claudeengine.go:263`) with `--resume` and no fork,
  and `docs/research/burler/session-fork-spike.md:224` records that as the same session id.
  Codex refuses a resume (`internal/shuttleengine/codexengine/codexengine.go:117`).
- **F2:** `restartWatchedOrch(asked, fresh, readSlug)` holds the dispatch on the mark, and the `relaunch` closure passes `c.beamSlug`.
  The test is now `TestExitRelaunch_RestartsCarryTheExitNote`, with each row carrying its seeded and wanted mark and whether the note is wanted.
- **F3:** a slug read or note render that fails is logged, and the restart goes on with no note text and the mark kept.
  `launchNote.exitRelaunch`'s comment allows the empty text.

Red checks, each through `lym gate test --tier 0`, with the code restored and `git diff` empty afterwards:

- `TestWatcher_RecordsTheSessionIDItReads`: with the mark clear removed, the new-id row failed (`ExitRelaunch` true, want false).
- `TestExitRelaunch_RestartsCarryTheExitNote`:
  with the unmarked early return removed, `AFreshRestartOfAnotherSessionCarriesNoNote` failed;
  with the error returned instead of logged, `AFreshRestartGoesOnWithoutANoteItCannotMake` failed;
  with every marked restart sent with the zero note, `AFreshRestartOfTheRelaunchedSessionCarriesTheNoteToo` failed.

`lym gate test ./internal/orchcli ./internal/orchengine` passed after the last change.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `OrchRestart` doc comment not saying a note can be left out: fixed.
- fix-proposal, LOW, the same `OrchRestart` doc comment: fixed (merged with the line above).
- fix-proposal, LOW, `restartWatchedOrch` comment claiming a resumed conversation always holds the note: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
