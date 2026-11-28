```yaml
lens: code-scope
outcome: reported
```

**Per change → decision**

Decisions (board entry `## Goal`; the record carries no `Added after Discussion` entries):
- G1 — a verb, run by hand, that re-applies the stored placement to the hub's open lym windows.
- G2 — each goes back to its home desktop and zone, tiled.
- G3 — through the same KWin script path and lock the opening placement uses.
- G4 — it moves only lym windows of the hub.
- G5 — it reports what it moved and what it could not place.
- O1 (Open) — name and home of the verb, one worktree or the whole hub: left to the writer; chosen `lym reed retile`, whole hub.
- O2 (Open) — whether a desktop-bar button runs it: left to the writer; chosen none (summary.md "Design decisions").

Changes:
- C1 `internal/kwinplace/retile.go` (Flow.Retile, planRetile, leftReason, gridStands, recordRetiled, report types, reason constants) → G1, G2, G3, G4, G5.
- C2 `ApplyOrder.Placed` → `Moved` and `apply.js` moving a list → forced by C1 under G3 (retile reuses the apply script to move several windows in one apply); `flow.go:283` caller, `flow_test.go`, `scripts_test.go`, `contract_test.go` are forced edits of C2.
- C3 `internal/reedcli/retile.go` (`retileHubWindows`, `retileCmd`) plus `cli.go` pre-run skip and `AddCommand` → G1, O1.
- C4 `placewindowchild.go:96-110` `windowPlacementMode` extraction → forced by C3 (retile needs the same per-worktree mode lookup); the dropped "then open the window again" error text is forced by sharing it.
- C5 `docs/overview.md:349`, `kwinplace/doc.go`, `reedcli/doc.go` → forced by C1/C3 (docs they make stale).
- C6 `kwinplace/retile_test.go` → forced test of C1.

Per decision → changes:
- G1: C1, C3.
- G2: C1, C2.
- G3: C1, C2.
- G4: C1 (partially; see finding).
- G5: C1, C3.
- O1: C3.
- O2: no code, by the writer's choice (no button); nothing missing.

No change traces to no decision; every goal point is built.

**Findings**

1. **MEDIUM — scope — `internal/kwinplace/retile.go:292-311`**
   Summary: G4 is built in a narrower form than the entry states: the entry says the verb "moves only lym windows of the hub", but the diff rebuilds each home desktop's grid with the desktop's other windows (non-lym windows and other hubs' lym windows, collected as `others`) placed into new zones, so `apply.js` unmanages and re-tiles them into resized zones (`apply.js:59-68`, `146-151`). The diff restates the promise as "never moved off its desktop" (`retile.go:195`, `doc.go:64`, verb Long at `reedcli/retile.go:196`) — a narrowing of the entry's wording with no `Pattern-Departure:` trailer or `Added after Discussion` entry.
   Evidence: `retile.go:292-297` (others = every non-minimized window on the desktop), `retile.go:311` (others put in the order's zones), `apply.js:59-68` (every tile's windows unmanaged) and `apply.js:146-151` (zones re-managed); decision record Goal `## Idea` line 3.

No tool calls were made; all evidence was in the inherited context.
