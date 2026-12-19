---
dispositions: []
---

# Fixer report, plan round 3

The review holds no findings.
This round fixed the plan gate findings: `glyph-ambiguous` on cards 1 and 8, and `create-already-exists` and `redundant-file-target` on card 1.
They came from card 1's half-done move in the tree.
`lym loom validate-plan` returned `ok` after the changes.

## Changes

- `_lym/plan/01-gatecli-rig.md`: the `Create`, `Move` and `Edit` groups are now one `Custom` group of the files the move touches.
  A `Custom` target is not resolved against the tree, so the card passes both on the half-moved tree and on a clean one.
- `_lym/plan/01-gatecli-rig.md`: the Intent now says to finish a move already begun and to keep a before figure already in `.scratch/test-cut-gate-report-figures.md`.
- `_lym/plan/08-narrow-tier1-steps.md`: the six `Uses` entries are replaced by `After: 1-gatecli-rig`.
  The review's note proposes a `Uses` entry for `internal/gatecli/rig_test.go` instead.
  With card 1 no longer creating that file under `Create`, such an entry would be `path-missing` on a clean tree.

No test was added or changed, so none was red-checked.

The review's note on card 10 (the removed `fallbackCases` shortage row) is no gate finding and no review finding, so card 10 is unchanged.

The tree still holds the half-done move, which this round's write surface does not cover; card 1 finishes it.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW (card 1's `Custom` group gets no done-check and declares no `requireSlotsFree` handle): disputed, ground `every fix worse`.
  The premise holds: `internal/planglyph/donecheck.go` judges only `Create`, `Delete` and `Rename` groups.
  Restoring a `Create` of `rig_test.go` or `requireSlotsFree` raises `create-already-exists` on the current tree.
  A `Custom` group combines with no group of another type.
  The Intent still names `requireSlotsFree`, its arguments and both callers.

## Disputed

No review finding is disputed.

## Deferred with reason

None.

## Handed to the parent

None.

## Rulings

None.
