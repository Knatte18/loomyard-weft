# kwinplace: log where a placed window stands after its move

A successful window placement logged its plan and nothing after the move,
so the log of a placement that KWin did not carry out read the same as that of one it did.

A placement that moves its window now also logs `kwinplace: placed the window` at Info.
The line carries `desktop`, `output`, `tile` and `tiled` as KWin reports them after the apply,
beside `planned_desktop`, `planned_output` and `planned_tile`.
A placement that leaves the window where it opened logs no such line.

To supply `output`, `apply.js` now reports each window's output name, held in the new `AppliedWindow.Output`.

## Reading the line

- `tile` is an index among the target desktop's tiles, and `-1` means none of them holds the window.
  `tiled` is true when a tile of any desktop on the tiling screen holds it.
- `desktop` is `all` for a window on every desktop, and joins the names with commas for a window on several.
- A window missing from the apply's report is logged with `desktop` and `output` as `not reported`,
  `tile=-1` and `tiled=false`.
- The line is for diagnosis only: a mismatch with the plan neither fails nor retries the placement.

## To run by hand

`TestContract_TheRealKWinAppliesAsRecorded` in `internal/kwinplace/contract_test.go` now also asserts
that each moved window is reported on the tiling output.
It needs a Plasma 6 Wayland desktop and has not been run for this change.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
