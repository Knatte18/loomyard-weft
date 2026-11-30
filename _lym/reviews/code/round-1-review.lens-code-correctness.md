```yaml
lens: code-correctness
outcome: reported
```

Task: trace each function and branch the diff changes for correctness (code-correctness lens).

**Cases run**
- `startOrder`, no holds (`nil`): `Owners{Holds: nil}.HoldOf` returns false for every slug, so places come out as before the diff. Correct.
- `startOrder`, one adopt hold, released tasks A then B under the prime: `HoldOf` holds both, so neither gets a place and both Queue cells are empty. The dobby agrees: `HeldBy` is set from the same `HoldOf` (`internal/battencli/dobbyreads.go:505`), so `heldByEntry` is true. Correct.
- `startOrder`, adopt-fix hold with `FixTask` B, queue A, B, C: A is held, B gets place 1, C is held. The dobby starts B only. Correct.
- `startOrder`, open front task F held by an adopt hold, plus task G in the same parent: F is skipped, so `places[F]` is 0 and G is skipped by the front rule. The dobby reduces candidates to [F], and F is held, so it starts nothing. They agree. Correct.
- `startOrder`, the fix task is also the open front: F gets place 1 and the others are held by the hold. The dobby starts F past `beam.max_runs`. Correct.
- `startOrder`, a task with a pending dependency under an adopt hold: the dependency check `continue`s first. Either way it gets no place, as before. Correct.
- `startOrder` now takes `rendered` where it used to take `newBoardView`'s `entries`. `RenderOrder` (`layer.go:198`) keeps the same tasks in a different order. `startOrder` re-sorts them with `QueueOrder`, and `ParentBeam` builds a by-slug map, so the result is unchanged. Correct.
- `queueCell`: a slug with no place gives `""`, place 3 gives `"3"`, and an unreleased task gives `""`. Correct.
- `renderFiles` sets `board.startPlaces` before any row renders. The README and the project files share the same `board`. Correct.
- `buildView` (`view.go:123`) no longer gets `startPlaces`. It reads only `b.queue` (`view.go:216`), and `queueCell` has its one caller at `render.go:722`, a board-file row. Correct.
- `renderOwnerWrite(boardDir, store)`: every caller passes the non-nil store it just saved. If `LoadConfig` fails, it still logs and returns nil as before. If `Render` or `RenderToDisk` fails, the error is wrapped and returned. Correct.
- Board critical section (`board.go:217`): renders with `store.holds` as the store stands after `fn` and the save. Correct.
- `SetStatusPushed` and the registry write paths: they render from the saved store. Correct.
- Hold writes (`WriteHold`, `WriteAdopt`, `FixHold`, `ClearHold`): each changes `store.holds` and then goes through `saveAndRenderOwnerWrite`, so the render sees the new holds. After `ClearHold` sets the holds to nil, the cells get their numbers back. Correct.
- `FabricReplay.Apply` (`replay.go:590`): renders after `changeHolds` applies the commit's hold changes onto origin's holds, so it uses the replayed holds. Correct.

**Findings**

None.

**Tool calls**
- Read `view.go` `buildView`, the `queueCell` callers and `Queued`, to confirm that the view projection does not read the start places the diff stopped computing for it. My context did not hold `view.go`'s use of the board.
