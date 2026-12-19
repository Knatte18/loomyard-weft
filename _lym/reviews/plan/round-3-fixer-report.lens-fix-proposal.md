```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals this round carried out, for card 8 and for the plan gate fix on cards 1 and 8.

The review held no findings, so no fix was taken as proposed. The reviewer's card 8 note was changed: it asked for a `rig_test.go` Uses bullet, and the fixer used `After: 1-gatecli-rig` instead. I found no breakage in that change, since card 8 was the only later card naming a helper card 1 moves.

- **LOW**: `_lym/plan/01-gatecli-rig.md`, the `**Custom:**` group. The recast drops the mechanical done-check for `rig_test.go` and `requireSlotsFree`.
  - `DoneChecks` (`internal/planglyph/donecheck.go`) judges only Create, Delete and Rename groups, so a Custom target gets no verdict.
  - The plan no longer declares the `requireSlotsFree` handle and its signature. The Intent still names the function and describes how each `requireFree` calls it.
  - A half-finished card 1 is now caught only by compile, the card gate and review.
  - No later card references the handle, so nothing else breaks. This is the price of a card 1 that passes on the half-moved tree, and the fixer-report should state it.

Nothing else found. The missing path check on Custom targets means card 1 still validates if the tree is reset to clean, and card 8 no longer depends on `rig_test.go` existing.

Tool calls (3 of 6):
- Listed and grepped `internal/websterengine` and `internal/planglyph` to learn how done-checks treat Custom and `.scratch` targets, which my context did not show.
- Read `internal/planglyph/donecheck.go` to confirm which card types get a done-check, which my context did not show.
- Grepped the other card files for helpers card 1 moves, to see whether dependency links were lost; my context held only cards 1 and 8 and the overview.

I created no throwaway repositories.
