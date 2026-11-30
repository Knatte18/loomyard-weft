```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function the diff adds or changes on concrete inputs.

**Per function or branch: the case run, and the verdict**

- `readOtherPlaces(nil)`: returns an empty, non-nil slice. Correct.
- `readOtherPlaces` on a Bolt dir whose `.lym/window-places` directory is absent: `lock.AcquireReadLock` fails with `ErrNotExist`, so `ReadJSON` reads without the lock, finds no file and yields `Places{}`. Correct.
- `readOtherPlaces` on a file that does not decode: it warns and yields `Places{}`. Correct.
- `readOtherPlaces` while the other hub holds its places write lock: every `RecordReport` and `recordRetiled` runs under the machine-wide placement lock, whose path comes from `standalonestate.UserStateDir` (`runner.go:100`, `flow.go:110`), so none of them overlaps this read. `RecordOpen`, `Settle` and `recordUnplacedWindow` take the write lock only briefly. No writer of a places file waits for the placement lock while it holds its places lock, so there is no lock-order deadlock. Correct.
- `hubWindowsOn`:
  - Placed window absent from every other hub: unchanged.
  - Another hub's window on the target that is not minimized: counted. With capacity 2 the target is full, so the placement passes it.
  - Another hub's minimized window: skipped before the match.
  
  Correct.
- `rememberedIn`:
  - `hubs` nil or empty: false.
  - One hub whose entry matches the window by PID and title: true.
  - An entry with title `""`: `Matches` needs a Konsole window with the same PID, the same rule the hub's own entries already follow (`snapshot.go:63`).
  
  Correct.
- `Plan` and `targetOrder` with another hub's window on the target (`flow_test` `AnotherHubsWindowKeepsItsZone`): that window has no order key, so it stands after the hub's homed windows and before the placed one. Zones `[w60, w1]` and grid 1×2. Correct.
- `hubWindowIDs`:
  - Own places only, with `others` nil: same set as before.
  - One window named by both the own places and another hub's: the map dedups it.
  - `append([]Places{places}, others...)` allocates a fresh slice, so the caller's slice is never written.
  
  Correct.
- `Retile` with capacity 3, two of the hub's windows coming to d2, and two of another hub's windows sitting on d2: `otherWindows` counts w60 and w61, so room is 1. `trimToRoom` keeps t1 and leaves t2 out as `reasonFull`. The zones are `[w1, w60, w61]`, only w1 is moved, and the report names only the hub's worktrees. Correct.
- `putBack` with the `hub` map now holding other hubs' windows: their ids are never in `moving`, `givenBack` or `stranded`, so they are never moved and keep their zones after the moved windows. Correct.
- `recordRetiled` and `reportUpdateFrom`: both still iterate only the hub's own places, so no entry of another hub is written, rehomed or renumbered. Correct.
- `Regrid` with one of the hub's homed windows and one of another hub's windows on d2: the members are the hub's window alone, and `gridOrder` gives `[w2, w60]`. `gridStands` compares tiles with these zones, so an earlier untiled window of the other hub forces an apply. Correct.
- `Regrid` on a desktop where only another hub's windows remain: there are no members, so it returns nil and leaves the old grid with its empty zone. That matches its doc comment ("holds no window to grid … left untouched") and the summary's design note, and it does not untile anything. Correct as documented.
- `Regrid` on an overfull desktop: the hub's members come first and the zones are cut to capacity, so another hub's window past capacity gets no zone. This only happens on a desktop already over capacity, which no placement creates. Before the diff such a window got no zone at all. Not a regression.
- `otherHubBoltDirsIn`:
  - Record absent: `readEntries` reads it as no entries, so the result is nil.
  - Record holds `{`: `ErrDecode`, which is logged, and the result is nil.
  - Own hub recorded under the same path: left out by `filepath.Clean` equality.
  - Own hub recorded under a different spelling: it would come back as an "other" hub. I traced that case: its entries are already counted, and the placed window is excluded by its internal id first, so there is no wrong result.
  
  The hub path comes from `lymcwd`, which resolves symlinks (`window.go:64`, then `kwinplace.Spawn`, then the `--hub` flag). Correct.
- `otherHubBoltDirs` when `UserStateDir` fails: it warns and returns nil, and placement goes on with the hub's own windows. Correct.

**Findings**

- **F1.** LOW · consistency
  - Locations: `internal/kwinplace/flow.go:42` and `internal/kwinplace/retile.go:33`.
  - The `OtherBoltDirs` doc says other hubs' windows "keep their zones". In fact a placement orders the placing hub's homed windows first and the other hub's windows after them as they stand, so another hub's windows can shift to a different zone index.
  - Evidence: `internal/kwinplace/planner.go:261-288`. `targetOrder` gives other hubs' windows no order key, so they always sort after the placing hub's homed windows.
  - They stay tiled, and their relative order is kept. "keep a zone" is accurate; "keep their zones" claims more.

There are no BLOCKING or MEDIUM correctness findings.

Tool calls:
1. `snapshot.go` `Window.Matches` and `child.go`/`window.go` hub-path source: needed to settle title/PID matching across hubs and how the `--hub` path is spelled, neither of which was in context.
