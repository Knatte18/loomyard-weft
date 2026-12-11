```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads, asserts or describes it, and report any member the diff leaves wrong.

**Per change: the affected set, covered or not**

1. **The prime Tick moves from `dobbydeps.go` into `primeTick` (`internal/beamcli/dobbyprime.go`).**
   - Callers: `dobbyengine` loop.go:936 passes the tick's real `Now`. That matches the reader's own interval check. Covered.
   - Tests: `dobbydeps_integration_test.go` (139, 327, 420, 428, 433) calls `primeDeps.Tick` with `TickInput{}`. A zero `Now` minus a zero `last` is 0, which is under the interval, so no read starts and no test reaches KWin, D-Bus or tmux. Their assertions still hold. Covered.
   - The file header of `dobbyprime.go` is updated. The `beamcli/doc.go` dobby section gains the read. Covered.
2. **The ratchet entry for `dobbydeps.go` is lowered to 1329** (`cmd/lym/filelength_test.go:31`). `wc -l` gives 1329. Under `PATTERN-file-length`, a file on the ratchet may only shrink, with its entry lowered. Covered.
3. **New `kwinplace.Flow.RecordMovedHomes`, `HomeReadRequest`, `RehomedWindow`, `planMovedHomes` and `sessionWindow`.**
   - The one caller is `reedcli.recordMovedWindowHomes`.
   - It reuses `rehome`, `setHome`, `homeIn`, `Settled`, `lockPlacements`, `writePlaces`, `windowsUpFrom`, `zoneHolding` and `desktopOf` without changing them. No existing caller of these is affected.
   - The `Entry` doc ("LastDesktop is the desktop it was last placed or seen on") still holds.
   - The new behaviour is stated in the `kwinplace/doc.go` timer paragraph. Covered.
4. **New `reedcli.WindowHomeReader` and `NewWindowHomeReader`.**
   - The one caller is `primeTick`.
   - It reuses `retileFlow` and `sessionClientPIDs` without changing them; their callers are untouched.
   - The `reedcli/doc.go` paragraph is added. Covered.
5. **Behaviour: a hand move into a tile now rehomes the window within minutes.**
   - The `retile` long help (`internal/reedcli/retile.go:102`) is updated. Covered.
   - The `kwinplace/doc.go` sentence "Nothing watches a placed window..." is amended. Covered.
   - The `Retile` godoc and the `updatePlaces` godoc say nothing about when a home is recorded, so nothing in them goes stale.
   - A grep for wording like "only when lym places", "home recorded" or "Nothing watches" found nothing else stale in Go or docs.
   - `docs/overview.md:375` lists the parts of `internal/kwinplace` and leaves out the new read. Not covered: see finding 1.
6. **PATTERN rules touched.**
   - `PATTERN-child-processes`: KWin calls go through `execLogged`, which logs and waits. Covered.
   - `PATTERN-lym-files`: the places path comes through `PlacesPath` and `lymdirs`, as before. Covered.
   - `PATTERN-test-speed`: the new test uses `tiergate.Require(t, 0)`. Covered.
   - `PATTERN-daemon-wakeups`: the diff adds no new wait loop. Covered.
   - No declared PATTERN changes are rendered, so none is owed.
7. **Commit messages** for 34f061d, 7d36c07 and 5a7287 carry no `Pattern-Departure:` or `Loosened-Check:` trailer. No departure from a rule needs one, and no existing test is loosened. Covered.

**Findings**

1. **LOW**, class `consistency`, at `docs/overview.md:375`.
   - Summary: the package tree line for `internal/kwinplace` lists its parts as "the plan…, the flow…, and the retile…". It leaves out the new timed read that records a hand-moved window's new home. The repository's map of the package now misses one of its responsibilities.
   - Evidence: `docs/overview.md:375`, set against `internal/kwinplace/homeread.go:1` and `internal/kwinplace/doc.go:81`.
   - Fix: add the read to that tree line, for example "…, the retile that puts a hub's windows back in their places, and the timed read that homes a window moved by hand where it stands".

No other member of the affected set is left wrong.

**Tool calls**
- `sed`/`grep` over `docs/overview.md`, `PATTERN.md` and `pattern/`: my context lacked the docs that describe window placement and the prime dobby.
- `grep` over `docs/overview.md` for kwinplace, retile and the prime dobby's duties: my context lacked the overview's package tree lines.

I created no throwaway repositories.
