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
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
---

# Fixer report

Every finding is fixed, in one commit per file group.

## Verification

- `lym gate test` (tier0) over `internal/vscode`, `boardserve`, `boardengine`, `boardcli`, `runproc` and `fabricengine`: 2167 passed, 0 failed, 456 skipped.
- `lym gate test --tier 1` over `boardcli` and `fabricengine`, filtered to `TestBoardServeScenario` and `TestRegenerateHubWorkspace`: 32 passed, 0 failed, 0 skipped.
- The JavaScript in `board.html` was not run or syntax-checked: no test executes it, and `node` is not installed here.
  F2, F3, F4 and F20, and the page halves of F9 and F19, rest on reading the code.

## Changes

- F1: constants `lymBinaryName` and `tasksSchemaVersion` in `internal/vscode`.
- F2, F3, F4, F20: `board.html` ticks the replace box on typing, keeps a vanished project on offer,
  leaves a stale form's revision behind after a successful row action, and hides the no-answer line once the server answers.
- F9, F19: `applyWrite` returns the record warning, the answer carries it and the page shows it;
  the failed read-back message says the write was saved; the page treats an ok answer with no entry as a removal.
- F6, F8, F14: rows and assertions in `server_test.go`; F8 and F13 in `view_test.go`.
- F5: the spawned server's stdout goes to the log, and the refusal is reworded.
  The `lym board serve: <error>` stderr line in `cli.go` is also removed:
  with stdout in the same log it repeated the JSON error line, and its comment was no longer true.
- F7: the serve scenario reads the hub's process records. `runproc.List(dir, owner)` is the signature the finding left unverified.
- F10: `Run` appends the pid line to the log file itself.
- F11, F22: two rows in `TestExpectingRevision`.
- F12: the call runs over a bare location, as the tier0 run shows.
- F15, F17: comments in `runproc`; the same board-server exception is stated in `EndSubject`'s doc and the package doc.
- F16: board bullet in `docs/overview.md`.
- F18: comment limited, and both writers remove the file when `hardenFile` fails.
- F21: new `TestRun` row.
- F23: the listing and the build resolve the anchor the same way, so the path is reached only when the anchor changes between them.
  The new case breaks the marker from the workspace-content hook's hub-file call.

## Disputed

None.

## Deferred

None.

## Rulings

None.
