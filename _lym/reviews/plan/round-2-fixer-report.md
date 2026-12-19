---
dispositions:
  - id: F6
    disposition: fixed
---

# Fixer report, plan review round 2

## Changes

F6, fixed as proposed.
The premise holds: `renderPackage` (`cmd/testtiming/redundancy.go`) prints a test count, a candidate table, a Kept list and a no-coverage list, and no covered block.

- `_lym/plan/09-root-cut.md`, `14-claude-cut.md`, `20-codex-cut.md`, step 1: records the whole candidate table, the `Covering tests` column included.
- Step 2 of the same cards: a listed candidate deleted for a held rule goes only when every covering test stays.
  Any other deletion names the staying test or row reaching the same branch, or why it guards nothing.
- Step 5 of the same cards: the restore instruction is gone, the after run is recorded evidence only, and `grep` checks the covering tests.
- `_lym/plan/00-overview.md`, Deletion by report: the same rule, and the after run is no longer called the proof.

Unverified, as the review names it: that the covering-test rule leaves enough deletable tests for each card's bar.
No report can be run on the tree the cards will leave.
A candidate the rule holds back can still be folded into a staying test as a row, which lowers the top-level count.

## Departure from the recorded decision

The decision record's entry "Deletion goes by the redundancy report, one card per package" calls the run after the cut the proof,
and has the coder delete every listed test whose rule a kept row or flow holds.
The plan now calls that run recorded evidence only, since it cannot show lost coverage,
and also requires the covering tests of such a candidate to stay.
The parent should see both before the plan is approved.

## Self-check

- fix-consistency, LOW, the covering-test rule also bound listed wording pins and other guard-nothing tests: fixed differently, the rule now applies only to a candidate deleted for a held rule.
- fix-claims, MEDIUM, the step 5 `grep` failed on a candidate folded into a row and named no action: fixed as proposed.
- fix-affected-set, MEDIUM, the same `grep` defect: fixed, merged with the fix-claims finding.
- fix-proposal, LOW, listed guard-nothing tests had no way out: fixed, merged with the fix-consistency finding.
- fix-proposal, MEDIUM, the covering-test rule narrows the recorded decision: disputed (every fix worse).
  The proposed remedy lets any candidate with a cut covering test go on a code reading of one branch, which step 2 already requires of a held rule, so F6's check would bind nothing.
  A candidate it holds back can still be folded into a row.
  The departure is named above.

## Disputed

None of the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
