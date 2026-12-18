---
dispositions:
  - id: F2
    disposition: fixed
---

## Changes

- F2: `_lym/landing/summary.md`, `## Design decisions`: the bullet on a halted child with a live driver strand now holds only for a strand live when a pass first saw the halt.
  It adds that a strand appearing after a `none` revived marker is revived only at the next status write or due re-step, which never comes for a hand-back halt.
  No code changed, no test added.
  `lym loom validate-description` returns ok.
- Self-check follow-up: the earlier bullet in the same file (the `none` marker bullet) now says a pass that runs still revives such a strand once, and that a quiet halt gets no such pass.
  It was added after the fix-proposal lens flagged line 32 as reading against the new bullet.
- No commit: both edits are under `_lym`, which this round never commits.

F1 is a `decision`-class finding held by the parent, so it is left out of the dispositions.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, line 32 reads against the new bullet; fixed as proposed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
