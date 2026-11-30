```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the F1 change set against its surroundings.

1. **MEDIUM**: `RetileReport.Overflowed []RetiledWindow` (`internal/kwinplace/retile.go`) reuses a type whose docs now state the opposite of what the field holds.
   - `RetiledWindow` is documented as "a window of the hub that sits in its zone on its home desktop", and `Desktop` as "the name of the window's home desktop" (retile.go:43-47).
   - An `Overflowed` entry's `Desktop` is `move.to.Name`, a desktop the window moves to away from its home or having none. In the test, `{"t3","B2"}` is homed on `d1`.

2. **MEDIUM**: the "left where it is" lists were not updated, although such windows can now move.
   - `Retile`'s doc says "It is also left when it is minimized, has no home that is still a desktop, or has a home with no zone left for it."
   - The retile paragraph of `doc.go` says "It also leaves a window that is minimized, has no home that is still a desktop, or whose home has no zone left for it."
   - The CLI help in `internal/reedcli/retile.go` says "A window is left where it is ... when it has no home desktop or its home is no longer a desktop, and when its home has no zone left."
   - `spill` moves a window with no home, a gone home or a full home off an overfull desktop. `AWindowPastTheLastDesktopsCapacityGetsANewDesktop` moves `t4` and reports it `reasonNoHome`. Each of the three texts now contradicts the new "first moves" sentence beside it.
   - The same applies to `doc.go`'s "so a window moved by hand that a later placement rehomed stays where it was moved". It can now be moved off if that desktop is over capacity.

3. **MEDIUM**: a window still being placed loses its zone in the spill's builds, and the stated convention was not reconciled with this.
   - `spill` passes `gridOrder` the `settledHubWindowIDs` set, so an unsettled window on a source or destination desktop gets no zone. This includes an unsettled window of this hub or of another hub. `apply.js` `buildGrid` unmanages every tile first, so the window is left loose.
   - `Regrid`'s doc says "A window whose placement still runs ... keeps its zone after them", and also "So does a window another hub of the machine remembers."
   - `Regrid` now runs `spill` first. Its own later build covers only `desktop`, so other spill desktops keep the loose window.
   - `summary.md`'s "A window still being placed takes no room" also holds only for the spill. `Plan`'s `hubWindowsOn`, `planRetile` and `Regrid` still count unsettled windows.

4. **LOW**: `RetileReport.Overflowed`'s doc says "Such a window is in one of the other lists too."
   - This is false on the two new early returns in `Retile`: ctx ended after `spill`, or the re-query failed. There the report holds `Overflowed` with the other three lists empty.

5. **LOW**: `doc.go`, `summary.md` and the `Regrid` doc overstate or understate when windows move.
   - `doc.go` says "A placement, a retile and a watch's regrid first move...", and `summary.md` says the same. A placement whose own mode is `off` returns before `spill` (`flow.go` `placeLocked`).
   - `Regrid`'s doc still says "A desktop that no longer exists or holds no window of the hub to grid is left untouched." The paragraph now begins by moving windows on any desktop, so "left untouched" holds only for the final build.
   - The CLI help's "A window whose placement runs or is off, and another hub's window, is not moved so" leaves out a mode that cannot be read, which `doc.go` and `summary.md` include.

6. **LOW**: the watch's descriptions still say it retiles only the desktop the window left.
   - The texts are `RegridAfterClose`'s doc ("builds again the grid of the desktop..."), `watch.go`'s file header, `watch-window`'s `Short` and the doc of `regridAfterWindowCloses` (`internal/reedcli/watchwindowchild.go:35,85`), and the `place-window` file header.
   - Through `Regrid`, the watch now also moves windows between any desktops and can create desktops.
   - `doc.go`'s watch paragraph is also unchanged, though its new capacity paragraph covers the behaviour.

Tool calls:
- One `grep` over `watchwindowchild.go`, `watch.go`, `child.go`, `parentwait.go`, the desktop template, `docs/overview.md`, both `retile.go` files and `doc.go`. I needed it because `watchwindowchild.go` was not in context, and to get line numbers for the sibling texts.
