```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. Each changed function or branch was traced step by step with concrete inputs.

**Per function or branch: the case run, and whether it is correct**

1. `logPlaced` (flow.go:363–376), moved window reported on one desktop. Input: `Desktops ["d2"]`, `Output "DP"`, `Zone 0`. `desktopLabel("d2")` gives `"B1"`, so the line logs `desktop=B1 output=DP tile=0` beside the planned values. **Correct.**
2. `logPlaced`, window on every desktop. Input: `Desktops []`, or nil when the field is absent. `labels` stays empty, `Join` gives `""`, and `cmp.Or` gives `"all"`. **Correct**, and it matches the doc comment.
3. `logPlaced`, window missing from `report.Windows` (nil slice). `IndexFunc` returns -1, so the line logs `desktop="not reported" output="not reported" tile=-1`. **Correct.**
4. `logPlaced`, window on two desktops. Input: `["d1","d2"]` gives `"B0,B1"`. **Correct.**
5. `logPlaced`, `Output ""`, which comes from a script line without the field or from a KWin window whose `output` is null. The line logs `output=` with an empty value, as the `AppliedWindow` comment says. **Correct.**
6. `logPlaced`, plan untiled. Input: `plan.Tile -1` gives `planned_tile=-1`. **Correct.**
7. `logPlaced`, KWin put the window on another desktop, B3, inside one of B3's tiles. apply.js:123–128 computes `zone` only over `tiles = tilesOf(rootTile(output, target))`, so `Zone=-1`, while `Tiled=true` (apply.js:110–117, 135). The line logs `desktop=B3 tile=-1`, which reads as "untiled", although the window stands in a tile. It is consistent with the doc comment ("an index among the target desktop's tiles, -1 for none of them"). But the line drops `Tiled`, so it cannot report the tile the window stands in. **Imprecise** (finding F2).
8. `logPlaced`, window on the target desktop but on another output. Its id is in no tile of `rootTile(output, target)`, so `Zone=-1` and `output=&lt;other&gt;`. **Correct**: the output field shows the mismatch.
9. `placeLocked`, `f.Apply` returns an error (flow.go:345–353). The function returns `err` before `logPlaced`, and `run.applied` stays false. No "placed" line is written even if the script already moved the window, for example when the report fails to parse or times out after the move. No report exists to read KWin's view from, so logging nothing is defensible, and the error propagates. **Correct**; nothing is swallowed.
10. `placeLocked`, `run.record` fails after the apply. `logPlaced` runs first (flow.go:355–356), so the line survives and the record error is returned. **Correct.**
11. apply.js:134, `output: w.output ? w.output.name : ""`. With `w.output` null the value is `""`, otherwise the screen name. The value is read right after `sendClientToScreen` (apply.js:91) and `tiles[i].manage(w)` (apply.js:101) in the same script run. **Possibly stale** (finding F1).
12. `AppliedWindow` JSON tag `output` (snapshot.go:142) matches the script key `output`. `ParseApplyReport` decodes it, and an old recording without the key decodes to `""`. **Correct.**
13. The `appliedReport` fake (flow_test.go:283–300). A moved window that is not snapped now gets `Zone -1` and `Tiled false`; a snapped one gets `Zone=snap.Tile` and `Tiled true`. Production reads `Zone` only in `logPlaced` and `Tiled` nowhere. `reportUpdateFrom` reads only `Desktops` and `Frame` (flow.go:432–435), and `landedOn` reads only `Desktops` (retile.go:200). So the other users of the fake (recordings_test.go:185, 225; retile and seat tests) exercise the same paths as before. **Correct.**
14. `TestFlow_PlaceCountsFromTheParentOrchWindow`, the hoisted `wantLog` check (flow_test.go:70–72). The rows that leave the window keep both of their old substrings. The moved rows now assert the new line. **Correct.**

**Findings**

- **F1 — LOW, design.** Location: `internal/kwinplace/snapshot.go:136` and `internal/kwinplace/apply.js:134`.
  - Summary: `Output` is read in the same script run as the move, and that move also sets the window's geometry. The `AppliedWindow` comment already warns that `Frame` may lag right after the apply. A window's output follows its frame geometry, so when a move across outputs waits on the client to commit its new size, the read can return the old output. The new comment documents `Output` with no such caveat. The placed line could then report a wrong output for a placement that worked, which is the confusion the Goal sets out to remove.
  - Evidence: snapshot.go:139 ("Frame may lag the window's place when read right after the apply"), apply.js:91, 101 and 134.
  - Not verified on live KWin: the summary says `TestContract_TheRealKWinAppliesAsRecorded`, the test that pins it, was not run.
  - Fix: run that contract test on a live session, or state in the `Output` comment and the log doc that it may lag like `Frame`.
- **F2 — LOW, design.** Location: `internal/kwinplace/flow.go:371–375`.
  - Summary: the line logs `tile=placed.Zone`, which is an index over the target desktop's tiles only, and omits `placed.Tiled`. A window KWin left in a tile of another desktop therefore logs `tile=-1` and reads as untiled. The Goal asks for the tile the window stands in.
  - Evidence: apply.js:123–128 (zone computed over the target desktop's tiles), apply.js:135 (`tiled` computed over every desktop), flow.go:371.
  - Fix: add `"tiled", placed.Tiled` to the line, or log `Zone` only when the reported desktop is the target.

Tool calls: none. No throwaway repository was created.
