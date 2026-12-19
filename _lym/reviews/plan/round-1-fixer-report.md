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
---

## Changes

- **F1, `06-root-gated-flow.md`:** both attach cases now run over records seeded with `seedAttachRun`: a finished run that reads running with its outputs present, and a respawning run with its outputs missing and a strand `strandRemovable` accepts.
  The finished case asserts `OutcomeDone`, a passed gate and one gate call, since a running record holds no earlier outcome and the attach evaluates the gate itself.
  The fact the review left unverified holds: `seedAttachRunOpts` sets the strand, output files and outcome both cases need.
  Added the reused helpers to the card's `Uses`.
- **F2, `00-overview.md`, cards 9, 14 and 20:** each cut card has its line and test bar against the before table, with card 9's planned candidates.
- **F3, `11-claude-slice-rule.md`:** the offset-1 and whole-read rows stay, and `LastLineWithoutANewlineCounts` is dropped as a lower package's answer.
  The fact the review left unverified holds by reading: a `sliced()` that answered true for either row would nudge on the short file and fail the row.
- **F4, `00-overview.md`, cards 9, 14 and 20:** every report run writes `.scratch/test-redundancy-test-cut-shuttle.md` and records its stderr line and candidate list before the next run overwrites them.
  The overview's sentence on the `integration,tmux` spelling now calls it the earlier one.
- **F5, `14-claude-cut.md`:** the inventory update covers what card 13 removes, naming the `envfile_integration_test.go` citation.

No test was added or changed, so no red check applies.

## Disputed

## Deferred

## Handed to the parent

## Rulings

## Self-check

- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-claims: no findings.
- fix-proposal, LOW: fixed. Card 6's finished-run case now seeds the turn end in the events file, so the harvest runs at a turn boundary.
