# Keep desktops within their grids and anchor on the parent's window

Windows can reach a desktop without a placement,
and those past the number its grid takes were left outside every zone.

A worktree's window under mode `next` with no remembered home should go to the first desktop with room
after its parent window's desktop.
The prime's window can be opened without placement, so the places file holds no entry of it.
Such a placement waited out the short absent-parent wait
and anchored on the desktop the operator was viewing, even while the prime's window was shown on another.

This change moves the excess windows on to later desktops, and fixes the anchor.

## The reported layout

On 2026-11-30 desktop B3 on Neve showed three windows tiled and two loose,
and a new run window went to B4 although B3 looked to have room.

Some of KWin's reports of that day are recorded under `internal/kwinplace/testdata/recordings`,
in `neve-query-over-capacity` and `neve-apply-over-capacity`.
The times of the applies, the absence of other applies and the window command's releases below
were read from the machine's journal, which those recordings do not hold.

- The tiling output is 2293×960 logical pixels, which with a 500×600 smallest tile takes one row of four.
- B3 held five of the hub's windows at 12:31 and six at 12:37, and both placements went to B4.
  `TestRecordings_PlanPassesADesktopOverCapacity` plans over those two states and also gets B4.
  The places file of that time was not kept, so the test rebuilds its entries.
- No window captioned `ORCH [ly:P0] root` was shown at either time.
  The anchor was the current desktop B2, and the anchor fix would not have moved it.
- Each of B3's windows carried a caption of a task's launch title, `T# [ly:P#] <slug>`.
  Without the places file, the captions are not compared with the titles it held.
- Windows reach B3 without a placement: `kwinplace-shared-desktop-hubs` was applied to B4 at 12:31
  and was on B3 at 12:37 with no apply report between.
  The journal shows `arrange-to-tiles.sh`, the machine's window command, running twice in that interval,
  at 12:36:49 filling five of eight zones and at 12:36:58 filling six.
  B3 at 12:37 had an eight-zone grid with two windows loose in its bottom row.
  Both runs were probably on B3, with the window arriving between them.
  The command moves no window between desktops, so what moved it is not known.
- The two loose windows of the reported layout had been released from bottom-row zones of a two-row grid
  by `arrange-to-tiles.sh`, which the journal logged at 12:18.
  A grid build at 12:20 took four windows, the capacity, and left them and a third outside its zones.
  By 12:30 the third and one of the four had closed, and no grid build of B3 followed,
  which left three tiled and two loose.

## Change

- A placement that put its window in a grid, a retile and the regrid after a window closes
  move the hub's windows past a desktop's capacity to the first later desktops with room,
  creating desktops when none has.
  Each desktop they leave or reach gets its grid built.
- A placement does so after placing its window, so the move takes none of the room the new window was planned into.
  A retile leaves room for the windows it is taking home, and does not move those on.
- A desktop keeps the windows homed on it first, in order-key order.
  A moved window keeps its home and order key.
- `lym reed retile` lists the moved windows under `overflowed`.
- `kwinplace.Request` gains `ModeOf`, so a placement leaves alone the windows of worktrees whose mode is off.
- `kwinplace.Request` gains `ParentTitle`, the title the parent's window opens with.
  The `place-window` child sets it from the console window title of the parent worktree.
- `StandInAnchor` takes that title.
  When the places file holds no entry of the parent, the anchor is the desktop of the one Konsole window whose caption holds it.
  With no such window, or more than one, the current desktop still stands in.
  A parent with an entry anchors as before.
- A window placed from such an anchor still takes no home, as with every stand-in anchor.

## Design decisions

- Excess windows move off the desktop, since a grid never goes under the smallest tile.
- Another hub's windows, and those still being placed or of a mode that is off or unreadable, are never moved.
  A window still being placed takes no room in that move, since it sits wherever it opened.
- The parent's window is found by its title only while the parent has no entry.
  An entry's own PID and title stay the stronger match, and its home still outranks the current desktop.
- The title match requires exactly one Konsole window, so a title that two windows share never picks a desktop.
- The prime window's title names the root project and does not change.
  Any other parent's title carries handles that may have changed since its window opened.
  Such a parent with no entry then finds no window and falls back as before.
- A desktop's windows are still counted by PID and title.
  The recorded reports show no window on the full desktop whose caption had lost its launch title.
  Whether Konsole's `tabtitle` profile property keeps a caption fixed under every program is unverified.

## Not covered

- A window moved by hand onto a desktop with room sits outside that desktop's zones
  until a placement targets the desktop or a placed window last recorded there closes.
  `lym reed retile` zones it there only if the desktop is the home of a window the retile grids,
  and takes it away instead if its own home is another desktop with room.
- A desktop over its capacity stays so until a placement, a retile or a regrid after a close runs,
  and beyond it when the windows past the capacity are ones that are never moved.
- The prime's window still gets no places entry when it was opened without placement.

## Tests

- `TestStandInAnchor` gains rows for a parent with no entry:
  one titled Konsole window, none, two, one on every desktop, and a titled window that is not Konsole.
- `TestFlow_Place` gains a case that counts mode `next` from the parent's titled window.
- `TestPlacementRequest` checks the parent title of a task under the prime and of one under a beam,
  and that the prime's request carries none.
- `TestRecordings_PlanPassesADesktopOverCapacity` plans over the recorded states of B3 and expects B4.
- `TestRecordings_RetileLeavesNoDesktopOverCapacity` retiles the recorded seven windows of B3
  and expects four zoned there and three on B4, with rebuilt places entries as well.
- `TestFlow_Retile`, `TestFlow_Place` and `TestFlow_Regrid` cover the move of excess windows.

## To check by hand

The retile test over the recorded windows answers the applies itself.
On a live KDE session, put more of the hub's windows on a desktop than its grid takes and run `lym reed retile`:
the excess should land on later desktops,
with the hub's windows that are not minimized in zones on the desktop they left and the ones they reached.

## Merge danger

**Door:** two-way
**Blast radius:** desktop
