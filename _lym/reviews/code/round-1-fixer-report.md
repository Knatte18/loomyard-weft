---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed change was made, with two additions the self-check showed it needs. The Windows script keeps the earliest start it has seen of the reported name, so an older process exiting does not make the program look newly started. A change of the program list clears ChosenAt when no choice stands, so a count chosen before a program was listed does not override it."
  - id: F2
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
---

## Changes

- F1: `ShareSettings.ChosenAt`, `GamingReport.Age` (a negative age is refused), `chosenSinceStart` in `lymnet/peerengine/gaming.go`, and the age in `Get-Playing` and `Send-Playing`.
- F2: `readHostShare` takes a file that does not decode as no report.
- F4: `Update-Preference` sets the preference at the first settings, and `GamingWatch.Limits` is gone.
- F5: the farm window is looked for in every round of the feed.
- F6: `SliceMeter.Read` reports that the farm user runs no process when its slice is missing.
- F7: the view gives the terminal its mode back before it re-execs.
- F8: `ShareKeys.Press` ignores the bytes of an escape sequence.
- F9: `gamingLine` says gaming mode has moved the farm when only the CPUs differ.
- F10: `lym peer gaming` returns `overridden`, described in `doc.go` and the verb's help.
- F11 and F12: the comments, the two docs and the two refusals the findings name.

### Red checks

All ran `TestTheFarmWindowsKeysChooseTheCountAndItsLinesShowTheShareReadBack` in tier0, and each break was restored.

- F2: with the decode error returned again, the test failed at its first key press with `unexpected end of JSON input`.
- F8: with the `[` sequence not opened, the typed count became 311 and was refused.
- F1: with the age ignored, "once the feed reports the program again" failed.
- F6: with the slice check disabled, "while the farm user runs nothing" failed.
- F1, list change: with `ChosenAt` not cleared, "after the list changed" failed.

`internal/peercli/cli_test.go` only lost `Limits` from a wanted value.

### Not verified

- The PowerShell changes (F1, F4, F5) were read and never run, since no Windows machine is at hand.
- How far the WSL clock drifts after a sleep of Windows (F1).
- How soon WSL stops the distribution once its last session ends (F5).
- F7 has no test and was not tried on a terminal.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the verb's help lacked `overridden`: fixed as proposed.
- fix-code-consistency, LOW, the window's gaming line was described as lowering only: fixed differently, in the doc comment and `docs/gate-farm.md`. `_lym/landing/summary.md` is left, since a later session writes it anew.
- fix-proposal, LOW, a pick was dropped when the oldest process of the program exited: fixed with the earliest seen start, in the Windows script. A script run that starts anew still sees only the surviving processes.
- fix-proposal, LOW, the start estimate moves with the delivery delay: disputed, see below.
- fix-proposal, LOW, a pick overrode a program listed after it: fixed by clearing `ChosenAt` at a list change.

## Disputed

- Self-check finding of fix-proposal, the start estimate `now - age` moving between reports.
  Ground: `every fix worse`.
  `chosenSinceStart` (`lymnet/peerengine/gaming.go:192`) compares the pick with a start that is late by the delivery delay.
  A margin in that comparison would let a count chosen shortly before a program starts override gaming mode for it.
  Keeping an earlier override across reports would lose the restart that `lymnet/farmserve/watchshare_test.go:171` asserts.
  The case needs a pick within seconds of the program's first report and a later delivery slower than that.

## Deferred

## Handed to the parent

## Rulings
