---
dispositions:
  - id: F8
    disposition: fixed-differently
    reason: "Made every proposed change, and added one sentence after the proposed build-change wording: a strand that dies before then is replaced too, at its owner's next run. The proposed bound alone is incomplete, since statuspane.StrandCurrent (internal/statuspane/build.go) also rejects a strand that is not live."
---

## What changed

F8, in `_lym/landing/summary.md` only:

- `## What changes`: `RevivalWrap` takes `filter`, which runs once the stored wrap is removed and before the new wrap.
  `SetRevival(rewrite)` replaces `SetRevivalFilter`, and a rewrite error launches nothing.
  Added the control-character refusal.
- `## Design decisions`: the revived status and runs strands stay tented until the lym build changes, with the added sentence on a dead strand.
- `## Tests`: updated the `TestRevivalCmd` and `TestRevivalLine` bullets, and added the control-character refusal and the two tests of the relaunched line.

No code or test changed, so there is no commit and no red-check.
`lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the build-change bound is imprecise): fixed-differently.
  Kept the build-change wording and added the dead-strand sentence, in place of the lens's rewording.

## Disputed

## Deferred

## Rulings
