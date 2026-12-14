```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything outside the touched lines that the diff's changes force.

**Per change, the affected set found:**

- **`freeTiles` signature gains `moving`** (`snapshot.go:106`): every caller is covered.
  - `planner.go:163`, `seat.go:241` and `retile.go:238` all pass the new argument.
  - No test or other package calls `freeTiles` directly; the grep found none outside the package's own files.
- **`freeTiles` behaviour (untiled windows now cover tiles):**
  - `doc.go`: covered; the package doc's free-tile rule is updated.
  - `TestPlan` rows: covered.
  - `TestRecordings_PlanTakesTheFirstFreeTileOfARecordedDesktop`: covered. Its expectation changed 4→5, and the comment matches the recorded geometry of run f62ded807de3. Window `a00b4684` overlaps 565×400 of tile 4 (573×480), so it covers tile 4. The placed window `f485327c` sits over tile 5 and is excluded.
  - `TestRecordings_SeatPutsTheLooseWindowsOfARecordedDesktopIntoItsFreeTiles` (`recordings_test.go:196-237`): still correct. The three loose windows are seeded hub windows, so they are in `moving`; the free tiles still start at index 4, and the comment "the free tiles begin at the fifth" still holds.
  - Harness tests in `flow_test.go`, `retile_test.go`, `seat_test.go` and `homeread_test.go`: unaffected. Their windows have zero frames and cover nothing; only the new cases set a `Frame`.
  - `docs/overview.md:376,2191` and `desktophook/template.yaml:3`: generic wording that does not state the rule, so nothing to change.
  - `reedcli/doc.go:52`: generic, nothing to change.
  - **`internal/reedcli/retile.go:95`: not covered.** This is the operator help of `retile`, and it still states the old rule.
- **`PlanInput.Window` field:**
  - `flow.go:330` passes `window.InternalID` (covered).
  - `arm.go:68-76` (pre-launch) leaves it empty, which matches the field doc and the change description (covered).
  - `planner_test.go:373` and `recordings_test.go:129` pass it (covered).
- **`placed` const moved to package-level `recordedPlaced`** (`recordings_test.go:104`): every use is updated, including line 193.
- **Repository rules:**
  - No PATTERN change is declared and none lands, as expected.
  - File lengths stay well under 1000.
  - The new tests are rows in existing tests and use `tiergate`.
  - No `_test`-only helper landed in a production file.
- **Commit messages and departures:**
  - There are no `Pattern-Departure:` and no `Loosened-Check:` trailers.
  - The recordings expectation change 4→5 is a corrected expectation, not a loosened check: its comment explains the new rule, and the tile is pinned exactly.
  - The `Root-Cause:` trailer on 496fb8e names the defect the diff removes (`freeTiles` counting only the tile's windows list).
  - The second commit c71098e has a subject only; nothing to judge.

**Findings:**

1. **LOW, consistency**, `internal/reedcli/retile.go:95`. The operator help of `lym reed retile` still states the old free-tile rule. It reads "A tile is free when no open window that is not minimized sits in it." The same help uses "sits in no tile" (line 105) to mean held by a tile. A reader therefore takes "sits in it" as "the tile holds it", which misses the new rule: an untiled, non-minimized window covering more than half of the tile also takes it. The record's Design says "A retile follows the same rule", and `doc.go:31-33` was updated while this help was not. The fix is to add a sentence matching `doc.go:31`, for example: "Nor is it free while an open window that is not minimized and that no tile holds stands over more than half of it." Evidence: `internal/reedcli/retile.go:95,105`; `internal/kwinplace/doc.go:30-33`.

No throwaway repository was created.

Tool calls:
- Grep for `freeTiles`/`PlanInput{` users outside the changed files and for `Frame` in harness tests. My context had the production callers but not whether any test called `freeTiles` or set frames that the new rule would now count.
- Read `recordings_test.go:196-262`, the seat recordings test. Its expectation depends on the new `moving` set, and the manifest had read only lines 1–140.
