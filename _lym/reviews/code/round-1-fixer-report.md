---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit `dac399074`): `logPlaced` in `internal/kwinplace/flow.go` logs `tiled` after `tile`, false when the report leaves the window out.
  Its doc comment says `tiled` reports whether any tile of any desktop of the tiling screen holds the window;
  "of the tiling screen" is added to the proposed wording, since `apply.js` reads only that output's tiles.
  The three moved rows of `TestFlow_PlaceCountsFromTheParentOrchWindow` expect `tiled`.
  The fix's unverified fact holds: the captured log renders the bool as `tiled=true`.
- F2 (commit `a50532399`): the sentence on the post-move log in `internal/kwinplace/doc.go` follows "Under that lock it queries, plans, applies and records."
- `_lym/landing/summary.md` names `tiled`; `lym loom validate-description` passes.

Red check: with `placed.Tiled` negated in `logPlaced`,
`NextStartsAfterTheOrchsDesktop`, `SameStartsOnTheOrchsDesktop` and `AWindowKWinLeftUntiledLogsNoTile` each failed on the `tiled=` text of the log.
The break was restored before the next commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the change description lists the placed line's fields without `tiled`: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
