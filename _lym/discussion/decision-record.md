## Goal

```markdown
## Seen (operator, 2026-11-30)

- Each beam of a project has its own virtual desktop (VD) from the start.
  OSL-1046 cannot resume from hibernate or sleep, so the operator restarts it every time.
  `lym machine start` ("start all hubs") would bring everything back, but today every window lands on the same desktop.
- Runs started from the loomyard orch, whose window is on desktop B2, should open on B3. Some open on B2, and some on B4.
- The run desktop (B3) should adjust its tiling itself to the number of windows on it.

## Operator decisions (2026-11-30)

- Which VD each beam has is remembered across shutdown and restart.
- A run window opens on its beam's run desktop.
- The run desktop retiles itself to the number of windows on it.

## Causes found in code

- Restart: `internal/kwinplace/places.go` keeps each worktree's `Home` desktop in `<BoltDir>/.lym/window-places/places.json`, keyed by KWin desktop id.
  A home whose desktop id no longer exists is dropped (`flow.go:430`, `places.go:230-232`); nothing checks or recreates the ids after a reboot.
  `openWindows` in `internal/machinecli/start.go:345-386` opens one window per prime and beam and places each, but never creates or reassigns desktops.
  The machine default `desktop.window_placement` is `off`, which leaves every window where KWin opens it.
- Runs on B2: a placement that gives up leaves the window on the active desktop, with no retry:
  the window does not show within 10 s (`flow.go:78, 250-253`), the placement lock is not free within 120 s (`flow.go:81, 273-291`),
  or every desktop counts as full (`planner.go:654-656`).
  The parent wait also falls back to the current desktop as anchor (`flow.go:224-228, 310, 318-321`; `parentwait.go:34-53`).
- Runs on B4: a desktop counts as full at `Rows*Cols` windows, and the count takes every normal window on it, browsers, VS Code and other hubs included (`planner.go:610-619, 636-639`).
  At 1920x1080 the grid is 1x3 (`planner.go:471-473, 488-493`), so B3 fills fast and runs spill to B4.
- A stale `Home` or `LastDesktop` in `places.json` can override the orch's current desktop (`planner.go:512-517, 621-623`),
  and `desktop.window_command`, run after placement, can snap the window into the active desktop's grid (`internal/reedcli/placewindowchild.go:92-94`).
- Retile: a new window re-grids only its target desktop inside its own placement (`flow.go:342-349`).
  When a window closes nothing re-grids; `lym reed retile` (`internal/reedcli/retile.go:39-71`) runs only by hand.
  The grid size comes from the screen alone, not from the number of windows.

## Change

- Remember each worktree's desktop by a key that survives a reboot, such as its position or name, not only KWin's id.
- On `lym machine start`, create missing desktops and place every prime, beam and run window on its remembered desktop.
- A run window always goes to its beam's run desktop; a failed placement retries instead of staying on the active desktop.
- Count only lym's own windows toward a desktop's capacity.
- Retile a run desktop whenever a lym window opens or closes on it, with the grid chosen from the window count.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): When a desktop is full, and how the grid is sized

Decision: Operator decision (2026-11-30), relayed by the orch: (1) Only lym's own windows count toward a desktop's capacity. (2) The grid fits the number of windows on the desktop: two windows take half the screen each, not two of ten tiles. (3) The hard-coded caps of 5 columns and 2 rows go; the only bound is the smallest tile, set per machine by the existing desktop.tiling.min_tile_width and min_tile_height (defaults 500 and 600 logical pixels stay). A desktop is full when one more window would need a tile smaller than that. (4) When the run desktop is full, the next run window goes on to the next desktop, as today.

Rationale: The operator asked what full means and wanted it set by numbers; agreed to the orch's proposal on 2026-11-30.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 3: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-3-review.md; fixer report: _lym/reviews/code/round-3-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 3)
  - other-hub-windows-lose-zones (class decision, severity MEDIUM, open in rounds 1, 2, 3)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
