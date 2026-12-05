---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent; this report leaves it out.

## Changes

Commit 27dd384e8 `gatecli: fix F2, F3` holds both fixes, since they share `internal/gatecli/targetlist.go`.

- F2: `renderTargetList` computes `commonDir := strings.Join(common, "/")` once.
  In the over-limit branch it returns the count and noun alone when `commonDir` is empty, and otherwise `under commonDir`.
  Added the row `AbsoluteTargetsInManyTopDirectories_CountAlone` to `TestRenderTargetList` (nine targets `/a/x` to `/i/x`, want `9 targets`).
- F3: the doc comment now says a target that names the common directory counts under that directory itself,
  and that the count and noun stand alone only when the directories exceed the limit and the targets share no directory.
  The review's two-clause wording was split across two sentences, since `lym loom lint-comments` refused a mid-phrase line break.
- Red-check: `TestRenderTargetList/AbsoluteTargetsInManyTopDirectories_CountAlone` ran through `lym gate test ./internal/gatecli --tier 0`
  with the old `len(common) == 0` check restored and failed with `"9 targets under "; want "9 targets"`.
  The fix was restored and `git diff` showed only the intended change before the commit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
