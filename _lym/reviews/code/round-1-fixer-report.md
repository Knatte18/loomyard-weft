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

# Fixer report, round 1

## Changes

- **F1** (`643d7f11a`, `b88337110`): `cappedCall` in `internal/gatecli/detachfront.go` returns `frontCall{}, false` for a run agent's call that lists the tmux tier and names no package.
  The call runs in-process, where `tmuxTierRefusal` refuses it under the go scoper.
  The comment above `cappedCall` names the case.
  Added `TestCappedCall_LeavesAnUnrefusedTmuxTierCallToTheInProcessRun` to `internal/gatecli/cli_test.go`, with a control row that caps a call naming a package.
  Red-checked: with the guard disabled the `tmux_tier_naming_no_package` row failed.
- **F2** (`7eef70f07`, `b88337110`): `gateslot.HiddenLinesMid` is new, and `hiddenLinesLine` in `internal/gatecli/failurereport.go` builds the marker from it and `ReportCutPrefix`.
  `ReportedFailures` skips that marker, so `ReportedFailure.Lines` holds only the failure's own output.
  `internal/runplan/verifyparse.go` keeps the first `failureTailMaxLines` lines through the new `capHead`, and `capTail` is unchanged.
  Added two rows to `TestParseVerifyFailures` in `internal/websterengine/verifyparse_test.go`: a 45-line failure whose tail is its first 40 lines, and a short failure whose tail holds no marker.
  Red-checked: with `capTail` back in place the long row failed; with the marker skip disabled the short row failed.
  The long row alone cannot catch the skip, since the head cut hides the marker.
  The review left unverified whether `failuretrace.Locations` and the triage rely on the tail's end; the forks read every consumer of `VerifyFailure.Tail` and found none that does.
- **F3** (`a27ea4a45`): `TestReadTRXResults` has a row with a failure of `failureKeptLines + 3` lines, expecting the first `failureKeptLines` and `dropped` 3.
  Red-checked: with `dropped` forced to 0 in `internal/gatecli/trx.go` the row failed with `dropped = 0; want 3`.
- **F4**: `_lym/landing/summary.md` reads `**Door:** one-way`, and a design decision names the meaning change of a tier's `filter`.
  `lym loom validate-description` passes.
  Not committed, since `_lym` belongs to the loop.

Gate repair: the comment above `TestCappedCall_LeavesAnUnrefusedTmuxTierCallToTheInProcessRun` wrapped mid-sentence.
It is now one sentence per line, with no change to the test.

Gate: `lym gate test --tier 0` over `gatecli`, `gateslot`, `websterengine` and `runplan` passed before this repair.

## Self-check

- fix-consistency: no report findings, no findings.
- fix-proposal: no findings.
- fix-code-correctness, MEDIUM, F2 has no test: fixed, with the two `TestParseVerifyFailures` rows.
- fix-code-correctness, LOW, F1 guard untested: fixed, with the `cappedCall` test.
- fix-code-correctness, LOW, `HiddenLinesMid` comment over 120 characters: fixed, split into two sentences.
- fix-affected-set, MEDIUM, F1 guard untested: merged with the fix-code-correctness F1 finding, fixed.
- fix-affected-set, LOW, F2 marker skip has no row: merged with the fix-code-correctness F2 finding, fixed.
- fix-proposal noted that a dotnet hub's tmux-tier call naming no package now runs uncapped, a cost the review's `fix` names: no change.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
