```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set's agreement with its sibling callers, tests, docs and cross-references (fix-code-consistency).

Findings whose set I left unchecked: none. I reran the free-tile-rule search (F1, F3) and the caller search (F1, F5). For F2 and F4 I checked from context, where `freeTiles` is the only place that decides covering. Every caller of `freeTiles`, `firstFreeTileFor`, `planSeats` and `planRetile` matches its new signature, and `docs/overview.md` only mentions a "free tile" without defining it in any line the search matched.

1. LOW. The added help sentence in `internal/reedcli/retile.go:95-97` ("Nor is it free while an open window that is not minimized and that no tile holds stands over more than half of it").
   - The help gives no exception for the window that stands there, but the same retile puts that window into the tile, both in the home pass and in "Last, each of the hub's windows that sits in no tile…".
   - Evidence: `firstFreeTileFor` sets `others[id] = true`, and `AWindowStandingOnTheOnlyTileOfItsHomeTakesItOverAnEarlierKey` asserts `{"w2", 0}` over `w2`'s own frame.
   - `doc.go` carries an exemption sentence; the help has none. The review's proposed wording omitted it.

2. LOW. `internal/kwinplace/doc.go`, "The windows a placement or retile is about to put into tiles cover no tile. A retile finding no tile for one of them leaves it where it is, and it then covers like any other."
   - A window dropped from `moving` can still be given a tile in a later pass, and it covers for every other window while it is about to be put there. It never covers for itself.
   - So neither sentence holds as written for that window. In the new `TestFlow_SeatUntiled` row, `w4` is snapped into a tile and still covers that tile against `w2`.
   - The self-exemption is stated only in `firstFreeTileFor` and in the change description's design decisions.

3. LOW. The order rule in `retile.go:110` ("take its free tiles in reading order, in order-key order, while there are free tiles"), `doc.go` ("take its free tiles in order-key order while there are free tiles") and the help's "in their remembered order".
   - With the per-window exemption, a later-key window standing over the only tile gets it while the earlier-key window is reported full. An earlier key no longer implies first claim.
   - Evidence: the new retile row, `Retiled: t2`, `NotPlaced: t1 reasonFull`.
   - None of the three places states this exception.

Tool calls (none created a throwaway repository):
- `git grep` for free-tile wording across the repo: my context lacked the docs and other packages that might state the rule. Its output was truncated and dominated by unrelated "covers" hits.
- `git grep` for the changed function names and `reasonFull`: my context lacked a repo-wide caller list after the edit.
- A narrower `git grep` of free-tile wording in `.md`, `.go` and `.yaml`: needed because the first output was truncated.
