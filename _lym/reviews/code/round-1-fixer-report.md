---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed match, command text directly before the hint, never fires on a live pane. The incident capture (_bolt/.lym/creel/daemon.log:4623) has `⎿  Queued ·` between the two and draws the command as markdown with its backticks dropped. The reading instead requires the hint's own `⎿  Queued · ctrl+x ctrl+s to send now` line under a message line that opens with the command's name."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed two lines would grow internal/shuttleengine/run.go past its file-length ratchet (cmd/lym/filelength_test.go, 1852). One line states the same: a send left in the box or taken as a prompt is recorded, and its retry types nothing once seen to take effect."
  - id: F9
    disposition: fixed
---

## What changed

- **F1:** `QueuedInputReader.QueuedInput` takes the command text, and `commandQueued` passes it.
  `Claude.QueuedInput` reads the hint line under the command's own message line.
  `TestQueuedInput` has rows for the live layout, a wrapped hint, another queued message and a quoted hint.
  The `slashPasteEngine` fake requires the capture to end in the command's text.
  The claudeengine package doc and `_lym/landing/summary.md` describe the new reading.
- **F4:** the pending-send bullet in `pattern/PATTERN-reed-panes.md` states both writers of the record and both readings that make a retry type nothing.
- **F5:** the `pendingSend` doc names the prompt-taken record.
- **F6:** the `typeVerified` doc names the prompt-taken record.
- **F9:** once a command is seen queued, a foreign or draft box no longer fails the send, and a closed window returns nil.
  A new `checkPastedSessionCommand` row covers it.

Red checks, each run through tier 0 and seen to fail with the code broken:

- `TestQueuedInput`, rows `another message queued` and `a transcript line quoting the hint under an earlier command`: failed with `QueuedInput = true` when the hint matched anywhere in the capture.
- `TestRunner_ClearSession_PlaysScriptedSequence`, the operator's-text row: failed with `ErrForeignBoxText` without `case queued:`.
- The same test's two queued rows: failed with `ErrCommandTakenAsPrompt` when `commandQueued` passed an empty command.
  The first run of this break passed, which showed the fake was too loose; it was tightened and then failed.

## Self-check

- fix-code-correctness, MEDIUM (`typeVerified` doc claims a retry of any command types nothing): fixed.
- fix-code-correctness, LOW (`case queued:` also dropped the Enter): fixed, by moving the case below the Enter case.
- fix-code-consistency, MEDIUM (the `confirmPasted` doc says the Enter is sent): fixed by the same move.
- fix-proposal, MEDIUM (the same dropped Enter): fixed by the same move.
- fix-proposal, LOW (an operator who recalls and deletes a queued command leaves the send reporting success): disputed, `every fix worse`.
  Telling that apart needs the queued hint re-read on later reads.
  The hint also disappears when the provider starts the command, so a send would then fail on an operator's draft for a command that ran, and the retry would run it again.

## Disputed

None.

## Deferred

None.

## Rulings

None.
