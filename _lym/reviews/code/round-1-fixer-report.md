---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Recordings and a replaying test are added, but the test expects B4, not B3 as proposed. The tiling screen is 2293x960 logical, so with the default 500x600 smallest tile a desktop takes four windows, and B3 held five at 12:31 and six at 12:37. The live runs also applied both windows to B4."
  - id: F2
    disposition: deferred
    reason: "The cause is found and is not in apply.js: B3 held more of the hub's windows than its grid takes, so those past the capacity got no zone. Giving every window a zone needs either a grid under the configured smallest tile or moving windows someone put there, which is the run parent's choice."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed text says the stand-in anchor change explains the window sent to B4 with no home. The recordings disprove that: no window titled ORCH [ly:P0] root is shown at 12:31 or 12:37, so the anchor is the current desktop with or without the change, and B4 follows from B3 being full. The summary now says the change neither explains nor fixes the reported layout."
  - id: F4
    disposition: fixed-differently
    reason: "The test over the recorded states shows Plan passes the full B3. The row with a changed caption and the change to hubWindowsOn are not made: that row fails by construction, since a window is matched by its title, and every caption on B3 in the recordings still has the launch-title shape. Counting by PID and class would count any Konsole window of a PID an outlived places entry still names; the OtherCaption row of TestWindow_Matches pins that such a window does not match."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

**For the run's parent: the branch's change does not address the board entry's report.**
It fixes a real but different defect (see F2 and F3).

## What the evidence shows

Read from the KWin journal and the hub's logs on Neve for 2026-11-30:

- A desktop takes one row of four on this screen. B3 held more than that, so the planner was right to place on B4.
- The prime's window was not shown under its `ORCH` title at 12:31 or 12:37.
- Windows reached B3 with no placement putting them there.
- The machine's window command, `/home/knatte/.local/bin/arrange-to-tiles.sh`, releases every window in a zone that runs under the panel, which is each bottom-row zone of a two-row grid. This released the two loose windows at 12:18.
- A grid build at 12:20 took four windows and left three outside its zones. By 12:30 two of the seven had closed from the left-out and tiled sets, one each, and no grid build of B3 followed.
- The journal shows two-row grids (2×4, 2×5) on B3 that no apply report built. With them on screen, B3 looks as if it has room.

## Changes

- F1, F4 (`8e9c10ff3`): added `testdata/recordings/neve-query-over-capacity` (runs fdba7f37b488, 488818c1ef66, f62ded807de3) and `neve-apply-over-capacity` (run 702b70de123c), and `TestRecordings_PlanPassesADesktopOverCapacity`. The test's places entries are rebuilt from the recorded captions and the board entry's list of homes.
  - Red-check: with the capacity skip in `Plan` disabled, both rows (`FiveWindows`, `SixWindows`) failed on the `Plan()` mismatch of `Target`.
  - Limit: the test shows the full desktop is passed over, not that each window on it was counted.
- F3: rewrote the root-cause account in `_lym/landing/summary.md`, dropped the 2560×1440 / 5×2 figure, and marked the `tabtitle` claim unverified. `lym loom validate-description` passes.
- F5 (`4ea3dcd4e`): `TestPlacementRequest` compares the exact parent title and has a task-under-a-beam row. hubforge can add a beam; the handle comes from the seeded board entry.
  - Red-check (tier 1): titling the prime instead of the parent failed `TaskUnderABeamIsTitledByTheBeam` with `"ORCH [tst:P0] root"; want "ORCH [tst:P1] b"`.
- F6 (`294f05e7f`): added the every-desktop row to `TestStandInAnchor`.
  - Red-check: with the `desktopOf(window) != ""` check removed, the row failed with `StandInAnchor() = ""; want "d1"`.
- F7 (`7f8ef3f89`): reworded the `ReportUpdate.Fallback` doc.
- Self-check fixes (`444affcff` and the summary): file header and test doc, the watch condition in `## Not covered`, the caption claim, and which facts the recordings do not hold.

- Comment-wrap repair (`380436116`): the doc comment of `TestRecordings_PlanPassesADesktopOverCapacity` had a line broken inside a sentence. It now breaks at sentence ends; no code or assertion changed.

Gate: tier 0 and tier 1 passed for `internal/kwinplace` and `internal/reedcli`; tier 0 passed again for `internal/kwinplace` after the self-check fixes and after the comment-wrap repair.

## Self-check

- fix-code-correctness: no findings. Its noted limit on what the recorded-state test shows is recorded under Changes.
- fix-consistency, MEDIUM, watch condition in `## Not covered`: fixed.
- fix-consistency, LOW, `recordings_test.go` header: fixed.
- fix-consistency, LOW, caption claim and rebuilt entries: fixed.
- fix-proposal: no findings.
- fix-affected-set, LOW, summary facts not held by the recordings: fixed.
- fix-affected-set, LOW, watch condition in `## Not covered`: fixed (same as the consistency MEDIUM).

## Disputed

## Deferred

- F2: the first bullet of `## Not covered` stays, since it is still true. The parent's choices:
  - accept that windows past a desktop's capacity stay outside its zones, and close the entry's report as explained;
  - have a placement or regrid move the excess windows to a desktop with room;
  - let a grid go under the smallest tile, or lower `tiling.min_tile_width` / `tiling.min_tile_height` on this machine so that a two-row grid is within capacity.
- F2, related and outside the repository: `arrange-to-tiles.sh` is what releases bottom-row windows. Lowering the tile height would make lym build two-row grids, whose bottom zones run under the panel; `apply.js` keeps such a window tiled, but the script run afterwards would release it.

## Rulings
