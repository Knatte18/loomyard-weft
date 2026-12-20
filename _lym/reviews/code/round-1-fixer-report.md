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
---

## Changes

Production edits are comments only.
Edits to `_lym/landing/test-cut-figures.md` are in the working tree and not committed by this round.

- **F1:** `internal/loomshed/redfirstrules_test.go` builds the unjudged rows from `redFirstRunFacts` and drops the runner-crash row.
  `TestRedFirstGate_GitCases` gains a crashed-runner row, with a `checkLog` and a `wantTerminal` step field.
  The unverified point holds: with `unjudged` dropped from `redFirstRunFactsOf`, the row failed with `passed true, terminal false`.
  No other check went looser: the dropped row's assertion moved to the new row.
- **F2:** four rows in `TestDecideDecisionRoute` and one in `TestDecideSoftCap`.
  Each failed with its branch broken.
- **F3:** a `StateCancelled` row in `TestStep_ResumeFromHaltedStates`, named in the figures file.
  Both unverified points hold: the table's assertions pass for a cancelled seed, and the row failed once `StateCancelled` left `State.valid`.
- **F4:** the omitted tests and their holders are listed under each package in the figures file.
- **F5:** the figures line names the `StateAwaiting` row.
- **F6:** `Loosened-Check:` trailers on a new commit with no file change.
- **F7:** the header of `internal/shedverbs/step_test.go` names the flow and the two tables.
- **F8:** headers on the five files, and a doc comment on each named rule table that lacked one.
- **F9:** an introductory comment on each step-constant group.
- **F10:** the shedrecipe section says 8107.

From the self-check:

- `TestStep_ResumeFromHaltedStates` now reads the status during the producer call and asserts running state, empty error and wait, row A and the seeded history.
  All its rows failed with `resumeWriteDue` ignoring the state.
  The figures file names it as the holder of `TestRun_ResumeWritesRunningBeforeCallingTheProducer`.
- Two more `Loosened-Check:` trailers, for `TestRun_AlreadyRunningStateWritesNothingExtra` and the `PostStep` result of `TestStepCmd_PostStepOrderingAndScope`.
- A doc comment on `TestGotoAdmitted`.

The `lym gate test --guards` calls over the changed packages passed, and `TestRedFirstGate_GitCases` passed in tier1 on its own.
`lym loom lint-comments` reported nothing.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW (`PostStep` result assertion dropped without a trailer): fixed.
- fix-code-consistency, LOW (a pure table named as holder of the resume-write tests): fixed.
- fix-code-consistency, LOW (`TestGotoAdmitted` has no doc comment): fixed.

The consistency fork left F6's folded tests only partly compared with their holders.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
