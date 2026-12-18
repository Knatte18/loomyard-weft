---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

F3 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- **F1** (`d1d4b69e9`): the commit subject, `_lym` path limit and `Pattern-Departure:` trailer rules moved into the new fragment `gatefix-fragment-commit-subject`.
  `gatefix-fragment-commit-rules` and `gatefix-body-card` include it; the card body keeps only its own staging and leave-uncommitted rules.
  The fragment is registered in `stencils.go` and `markers_test.go`, and the `jobtexts_test.go` phrase row "says what the fix repairs" now names it as owner.
- **F2, F4** (`b57b6a09f`): `appendFixerTreeFindings` in `internal/gatecli/detachfixer.go` writes both stderr lines and reports whether it wrote any.
  `fixAndRerun` and `settleLiveFixer` both call it; `settleLiveFixer` reads the earlier run's `tree.json` from the directory of `live.ReportPath` and ends the call with exit 1 when it finds a line.
  `cardWorkGone` finds paths dirty before the fixer and clean after it.
  `TestRunWithFixer` gained a row for card work the fixer committed or reverted, and a subtest for a settled live fixer.
  The two existing rows' `cardWork` values changed so each row isolates one line.
  Red-check: with `appendFixerTreeFindings` returning on `left` alone and the `settleLiveFixer` check disabled, `TestRunWithFixer/CardWorkTheFixerCommittedOrRevertedFailsAPassingRerun` failed with exit 0 for 1,
  and `TestRunWithFixer/LiveFixerOfAnEarlierRunLeavingEditsOutsideTheCardsWorkEndsTheCall` failed with exit 0, one gate call and no line.
  Both breaks were restored and `git diff` came back empty.
- **F5**: `_lym/landing/summary.md` blast radius is now `loom`; `lym loom validate-description` answers ok.
  The file lies under `_lym`, so it has no commit.

`lym gate test --guards ./internal/gatecli ./contracts/stencils` passed before the last two comment rewrites in `detachfixer.go`; `lym loom lint-comments --base 020debf4a` passes after them.

## Self-check

- fix-code-correctness, MEDIUM, deferred: a settled live fixer's check also blames edits the implementer made after the earlier run ended.
- fix-code-correctness, LOW, deferred: the check is one-shot, since the record is marked terminal first.
- fix-code-correctness, LOW, deferred: an earlier run that died after rewriting its tree record leaves nothing to compare.
- fix-code-consistency: no findings.
- fix-proposal: no report; the fork was not spawned, because the fork pass was lost to an interruption and one pass is allowed per session.

## Disputed

None.

## Deferred

- fix-code-correctness findings 1 to 3, all on the `settleLiveFixer` check that F2 asked for.
  Reason: a later call cannot learn the tree at the moment the earlier fixer ended, so the comparison can blame the implementer's later edits, runs once, and sees nothing when the earlier run rewrote its tree record.
  Closing them needs the fixer's end-of-run tree recorded in the fixer record, a new stored field beyond this round's findings.
  The parent decides whether to accept the gap or ask for that field.

## Handed to the parent

None.

## Rulings

None.
