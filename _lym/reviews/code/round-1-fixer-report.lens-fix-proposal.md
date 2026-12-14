```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as written (F2–F5; F1 was fixed differently, so it is outside this lens).

1. **LOW. Changed text: `freeTiles`, the `window.Output == tilingOutput` condition (`internal/kwinplace/snapshot.go`, F5).**
   A window that KWin assigns to the other screen can still stand visibly over a tiling-output tile, and it no longer covers that tile, so another window can be snapped under it.
   - Case: a 1200 px window straddles HDMI and DP, with 700 px on HDMI and 500 px on DP. It reports `output` `HDMI`, yet covers more than half of a 573 px-wide DP tile. The pre-fix geometry check counted it.
   - Evidence: the review's F5 says the record counts a window "on that desktop and output", so the change follows the record. The case rests on KWin assigning a straddling window to one screen by where most of it or its centre sits, which I did not verify in KWin's source.

2. **LOW. Changed text: the `retile` `Long` help, "Nor is it free while an open window that is not minimized and that no tile holds stands over more than half of it." (`internal/reedcli/retile.go`, F3).**
   The sentence states the rule without its exception, so it claims a behaviour the code does not have. The windows that retile is about to put into tiles cover no tile.
   - Case: d2 has two tiles, and hub window 2, homed on d2 with a later key, stands untiled over tile 1. Window 1, also homed on d2, is given tile 1 (index 0), the tile window 2 stands over, and window 2 moves to tile 2. The help says tile 1 is not free.
   - Evidence: `firstFreeTileFor` and `moving` exempt these windows, and `internal/kwinplace/doc.go` states "The windows a placement or retile is about to put into tiles cover no tile." The help lacks that sentence.

F2 and F4: I built no case where either is wrong or breaks something elsewhere.

No further tool calls, and no throwaway repositories created.
