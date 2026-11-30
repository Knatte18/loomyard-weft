```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1's search (grid-building sites, `Request`/`RetileRequest`/`RetileReport` consumers, docs of the old behaviour) and check the fix covers each member.

Unchecked findings: none (F1 is the only finding). The search covered `internal`, `cmd` and `docs` only, test files excluded.

Covered: the one production `kwinplace.Request` builder sets `ModeOf`; the retile envelope carries `overflowed`; `Retile`, `Regrid` (and so the watch) and `placeLocked` all call `spill`.

**Findings**

1. **MEDIUM** — the "left where it is" statements were not updated and are now false.
   - Changed text it reaches: `Retile`'s new "first moves the hub's windows past a desktop's capacity" sentence (`internal/kwinplace/retile.go`), the new paragraph in `doc.go`, and the new sentences in the `reed retile` help.
   - Evidence: the siblings still say a window is left where it is when it "has no home that is still a desktop, or has a home with no zone left for it". This appears in `Retile`'s doc, in `doc.go`'s retile paragraph ("It also leaves a window that is minimized, has no home…") and in `internal/reedcli/retile.go`'s second help paragraph ("when it has no home desktop… and when its home has no zone left for it").
   - `planSpill` moves exactly such windows, unhomed ones first. `AWindowPastTheLastDesktopsCapacityGetsANewDesktop` moves t4, which the report also lists as `not_placed: it has no home desktop`. The `reason*` strings for these windows then describe a window that did move.

2. **LOW** — the claim that every placement moves excess windows is too wide.
   - Changed text: the `doc.go` paragraph ("A placement, a retile and a watch's regrid first move…") and the first bullet of `## Change` in `_lym/landing/summary.md`.
   - Evidence: `placeLocked` returns at `req.Mode == beamsetting.WindowPlacementOff` before it calls `f.spill` (`internal/kwinplace/flow.go`), so a placement whose mode is off moves nothing.

Outside my lens, for the correctness lens or the parent: `spill` builds both the destination and the source grids from `settledHubWindowIDs`. A window whose placement is still running, in this hub or another, therefore gets no zone, and `apply.js`'s `buildGrid` unmanages it and leaves it loose. `Regrid` documents that such a window keeps its zone.

Tool calls:
- One `grep` over `internal`, `cmd` and `docs` for grid-building sites, request and report consumers, and wording of the old behaviour; my context did not show the full set of callers and docs outside the files already read.
