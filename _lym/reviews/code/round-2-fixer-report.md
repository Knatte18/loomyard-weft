---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commits 9f1b591c0, 657f89359):
  - `Board.View` in `internal/boardengine/board.go` now reads the modes with `readBeamModes(b.boardPath, tasks, b.out)` and passes them to `buildView`, so the live page shows the resolved account cell.
  - Dropped the two sentences naming the live page's own-account fallback from `internal/boardengine/doc.go` and `docs/reference/claude-accounts.md`.
  - Self-check follow-up: `checkExpected` in `internal/boardengine/expect.go` passed nil modes too, and its view supplies the fresh entry of a stale refusal to the page. It now reads the modes the same way.
- No test added or changed, so no red-check. The finding is a display fix, and no test pinned the old nil.
- Gate: `lym gate test ./internal/boardengine ./internal/boardserve` passed (tier0, 1032 passed, 0 failed) after each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, MEDIUM: `View` now pays the `BeamModes` read on every call, including the write paths that need no account.
  Fixed as proposed: the review asked for this change, no code bounds the cost, and a split of `View` is a design change beyond this finding.
  The failure path returns nil modes, so the write paths degrade to the old behaviour.
- fix-proposal, LOW: `doc.go` no longer says the live page reads the modes.
  Fixed as proposed: the remaining lines say an entry the modes lack shows its own account field, and `board.html` shows the view projection's account, which holds for the live page.
- fix-affected-set, MEDIUM: `expect.go:61` still passed nil modes.
  Fixed: it now calls `readBeamModes` (commit 657f89359).
- fix-affected-set, LOW: `view.go:89` and `view.go:126` still describe the nil case.
  Fixed as proposed (no change): both stay accurate for a nil `modes`.
- fix-affected-set, LOW: the warning at `internal/hubgeom/beammodes.go:203` says the board files show each entry's own account.
  Fixed as proposed (no change): it stays accurate and sits outside the finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
