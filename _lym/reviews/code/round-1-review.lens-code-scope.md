```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points under `## Goal`, and each goal point back to the changes that build it.

**Decisions.** The answer key is a decision record alone, with no plan. It has no `Added after Discussion` entries, so the goal points of `## Goal` → `## Idea` are the whole list:
- G1: now and then, read where the hub's open windows stand, and record a window that sits on another desktop than its home as homed there, so the next `lym machine start` or retile puts it back.
- G2: read on a timer every few minutes and on nothing else, with no hook before a hibernate or a stop.
- G3: find each window through its tmux clients' process trees, as the placement finds a parent orch's window, never by title.
- G4: skip a window while its placement runs, a minimized window, and a worktree whose placement mode is off.
- G5: record the desktop by id, name and position as a placement does, and make each read one locked write to the places file.
- G6: a window that is on no desktop's tile, or on all desktops, keeps its home.

**Per change:**
- **C1** `internal/kwinplace/homeread.go` (`RecordMovedHomes`, `planMovedHomes`, `sessionWindow`, `HomeReadRequest`, `RehomedWindow`) builds G1, G3, G4, G5 and G6:
  - G3: `sessionWindow` walks up from each client through `windowsUpFrom`.
  - G4: the code checks `Settled()`, `Minimized` and the mode against `WindowPlacementOff`.
  - G5: `rehome`/`setHome` inside a single `writePlaces`.
  - G6: it checks `desktopOf == ""`, the tiling output and `zoneHolding`.
  - The other skips (mode unreadable, clients not listed, a process with several windows) are the safe handling of error and ambiguity paths that C1 needs, not added scope.
  - The other-screen skip falls under G6, since `Snapshot.Tiles` holds only the tiling output's tiles (snapshot.go:721–722 in the read output).
- **C2** `internal/kwinplace/homeread_test.go` is forced by C1, as its test.
- **C3** `internal/reedcli/homeread.go` (`WindowHomeReader`, `windowHomeReadInterval` = 3 minutes, `recordMovedWindowHomes`) builds G2, with no hibernate or stop hook. It also builds the reading half of G1, through the desktop config and per-worktree modes that `retileFlow` reads.
- **C4** `internal/beamcli/dobbyprime.go` (`primeTick`), `internal/beamcli/dobbydeps.go` (Tick closure moved out) and `cmd/lym/filelength_test.go` (ratchet lowered 1334→1329):
  - The wiring builds G2.
  - Moving the closure is forced: `dobbydeps.go` is on the file-length ratchet and may only shrink, and the wiring added lines to the Tick.
  - Lowering the ratchet entry is forced by PATTERN-file-length.
- **C5** prose in `internal/kwinplace/doc.go`, `internal/reedcli/doc.go`, `internal/beamcli/doc.go`, the `dobbyprime.go` file header and the `retile` help (`internal/reedcli/retile.go:102-104`) is forced. C1, C3 and C4 make the old wording stale: "Nothing watches a placed window", and the help's "once another window is placed" as the only way a hand move takes a home.

**Per decision:**
- G1: C1, C3 (C2 tests it)
- G2: C3, C4
- G3: C1
- G4: C1
- G5: C1
- G6: C1

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Edge cases checked:
- The first read runs at the dobby's first real-time tick (`now.Sub(zero)` ≥ interval). That is the timer's first firing, not a hook on start, hibernate or stop, so it fits G2.
- A window with no home is homed where it is tiled (C1, `homeOf(entry) == ""` differs from any desktop). This fits G1's wording, "another desktop than its home". Whether it is correct, for example for an overflowed or unanchored placement, is for the correctness lens and the handler, not a scope question.

Tool calls: none. Everything this lens needed was already in the inherited context. I created no throwaway repositories.
