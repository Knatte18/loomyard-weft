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
---

# Round 1 fixer report

All findings are fixed in `_lym/plan`.

Removing the old card 5 (F10) renumbered every later card down by one.
Card numbers below are the new ones; the review's numbers are the old ones.

## Changes

- **F1:** card 12's `TestRun` edit and helper uses name package `farmserve`; card 7 creates those six glyphs there and uses `doc.go`.
- **F2:** card 13 was rewritten: it deletes the listener socket file, moves the called helpers into the `_linux` rig, makes the rig's `outcomeOf` generic and edits the external dial test.
  Added beyond the proposal: the moved rows name `farm-test-machine` as a literal, since `testMachine` is declared in package `farmserve_test`.
  The point the review left unverified holds: `sessionDeadline` and `farmkit.OutcomeOf` both wait one minute.
- **F3, F6:** in card 10, `weighRoot` also reports whether the after-trim mark was consumed, and `TestScheduler` gains a `weighFacts` subtable.
- **F4:** card 24 deletes the three emptied files; card 21 moves `refusalCase` into the rig.
- **F5:** cards 15 and 33 name the external tests they change and cut no other.
  Card 15's list includes `TestARevokedKeysHeldForwardKeepsItsPortsParked` and `TestRunnerMode`, which its steps trim.
- **F7:** card 13 lists the ended-context row.
- **F8:** cards 1, 6, 15, 20, 25 and 33 and the overview carry line budgets and kept tests.
  The budgets are estimates: the sizes of existing test functions were measured, the lines the earlier cards add are guesses, and no candidate's coverage was read case by case.
  `lymnet/farmserve` has the least slack: card 15 must remove 500 lines, and its uncited callers hold about 514 before the substrate trims.
- **F9:** card 3 keeps the `os.Lstat` probes and drops the `os.ReadDir` read.
- **F10:** the old card 5 was removed with `lym loom remove-card`; card 6 keeps the four producer tests.
  `TestJudgementGate` builds its own `Deps`, against the review's premise, so card 6 has it take them from `newJudgeFixture`.
  The renumbering left range ends and overview table cells stale; they were corrected by hand.
- **F11:** card 7 moves `sessionDeadline` into the rig and states which helpers it takes.
- **F12:** card 1 and the overview keep the five cited `cmd/lym` tests.

No test was added or changed in the repository, so there is nothing to red-check.

`lym loom validate-plan` passed after the last edit.
Its caller-uncovered and delete-before-reference checks ran by import-path scan, not by type load, since no gate slot was free within a minute on either try.

## Self-check

- fix-consistency 1 (MEDIUM, `weighFacts` sentence): fixed.
- fix-consistency 2 (LOW, `TestJudgementGate` and the rig): fixed.
- fix-consistency 3 (LOW, card 15's external-side sentence): fixed.
- fix-consistency 4 (LOW, `cmd/lym` table row): fixed.
- fix-claims 1 (MEDIUM, 435 lines): fixed, now about 340.
- fix-claims 2 (MEDIUM, `TestJudgementGate` and the rig): fixed, merged with fix-consistency 2.
- fix-claims 3 (LOW, `weighFacts` sentence): fixed, merged with fix-consistency 1.
- fix-claims 4 (LOW, source of the added figures): fixed.
- fix-claims 5 (LOW, card 33's kept list): fixed.
- fix-proposal 1 (MEDIUM, `TestJudgementGate` and the rig): fixed, merged with fix-consistency 2.
- fix-affected-set 1 (MEDIUM, external tests of cards 6, 20 and 25): fixed; each card states that no external-package test is cut.

## Disputed

## Deferred

## Handed to the parent

## Rulings
