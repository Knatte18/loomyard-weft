# Card 16 — codex-slice-rule

**Create:**
- `internal/shuttleengine/codexengine/slicerule.go`
- `internal/shuttleengine/codexengine/slicerule_test.go`
- `plan:internal/shuttleengine/codexengine#sliceFacts` -> `type sliceFacts struct`
- `plan:internal/shuttleengine/codexengine#sliceReason` -> `func sliceReason(settings BatchingNudgeConfig, f sliceFacts) string`
- `plan:internal/shuttleengine/codexengine#TestSliceReason` -> `func TestSliceReason(t *testing.T)`

**Edit:**
- `internal/shuttleengine/codexengine#sliceBreach`
- `internal/shuttleengine/codexengine#TestBatchingNudge`

**Uses:**
- `internal/shuttleengine/codexengine/doc.go`
- `internal/shuttleengine/codexengine#judgeBatching`

**After:**
- `11-claude-slice-rule`
- `15-codex-rig`

**Intent:**
Move the read-slice rule of `codexengine`'s `sliceBreach` (`batchingnudge.go`) into `sliceReason` in the new production file `internal/shuttleengine/codexengine/slicerule.go` (D2), as card 11 does for `claudeengine`.

- `sliceFacts` holds whether the read's item is recorded, whether its path resolved against the read's cwd, whether the line count could be read and the count, whether the file could be statted and its modification time, and the start of the latest earlier cell whose shell call read the file, zero when none did or its time is unknown.
- `sliceBreach` keeps `resolvePath`, `shuttleengine.CountLinesUpTo`, `os.Stat` and the scan back over earlier cells, filling the facts in that order and skipping a read once an earlier fact already decides the answer; it returns `sliceReason`'s answer.
- `sliceReason` returns `""` for an unrecorded read, an unresolved path, an unreadable or unstatted file; `sliceShortReason` for a file under the slice lines; `sliceReadReason` when an earlier read is not older than the modification; and `""` otherwise.

`internal/shuttleengine/codexengine/slicerule_test.go` holds `TestSliceReason`, a `tier0` table test over `sliceFacts` rows for each of those arms.
`TestBatchingNudge` keeps one line-range read row that fires through the hook entry, the relative-path rows, which reach `resolvePath`, and the rows whose branch lies outside `sliceBreach`: `ReadSliceSwitchedOffIsSilent`, which reaches the hook entry's switch, and `LineRangeReadWaitsForItsItem`, which reaches `awaitRollout`'s wait for the item.
Its rows that `sliceBreach` alone decides become rows of `TestSliceReason`.
It runs in under 0.1 seconds of one `tier0` run.

**ImpactSummary:** One unexported function delegates its rule to a new pure function; its one caller `judgeBatching` is untouched, and `TestBatchingNudge` loses its rule rows to the new table.
