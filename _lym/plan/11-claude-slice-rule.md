# Card 11 — claude-slice-rule

**Create:**
- `internal/shuttleengine/claudeengine/slicerule.go`
- `internal/shuttleengine/claudeengine/slicerule_test.go`
- `plan:internal/shuttleengine/claudeengine#sliceFacts` -> `type sliceFacts struct`
- `plan:internal/shuttleengine/claudeengine#sliceReason` -> `func sliceReason(settings BatchingNudgeConfig, f sliceFacts) string`
- `plan:internal/shuttleengine/claudeengine#TestSliceReason` -> `func TestSliceReason(t *testing.T)`

**Edit:**
- `internal/shuttleengine/claudeengine#sliceBreach`
- `internal/shuttleengine/claudeengine#TestBatchingNudge`

**Uses:**
- `internal/shuttleengine/claudeengine/doc.go`
- `internal/shuttleengine/claudeengine#judgeBatching`

**Intent:**
Move the read-slice rule of `sliceBreach` (`batchingnudge.go`) into `sliceReason` in the new production file `internal/shuttleengine/claudeengine/slicerule.go` (D2), with the file's line count and modification time as facts.

- `sliceFacts` holds whether the line count could be read and the count, whether the file could be statted and its modification time, and the time of the latest earlier message that read the file, zero when none read it or its time is unknown.
- `sliceBreach` keeps its reads, `shuttleengine.CountLinesUpTo`, `os.Stat` and the scan back over the earlier messages, fills the facts and returns `sliceReason`'s answer.
  A stat that runs before the short-file check is harmless, since a stat has no effect and the rule checks the count first.
- `sliceReason` checks in today's order: `""` for an unreadable count, then `sliceShortReason` for a file under the settings' slice lines, whether or not its stat failed, then `""` for an unstatted file, then `sliceReadReason` when an earlier read is not older than the modification, and `""` for every other case.

`internal/shuttleengine/claudeengine/slicerule_test.go` holds `TestSliceReason`, a `tier0` table test whose rows build `sliceFacts`: a short file, a short file whose stat failed, a file at exactly the slice lines, an unread long file, an earlier read of an unchanged file, a file changed since, an earlier read of unknown time, an unreadable and an unstatted file.
`TestBatchingNudge` keeps one sliced-read row that fires through `Claude.BatchingNudge`, proving the wiring, and the rows whose branch lies outside `sliceBreach`:
`SlicedReadByLimitAloneFires`, `SlicedReadByOffsetPastTheFirstLineAloneFires`, `ReadFromTheFirstLineAloneIsSilent` and `WholeReadOfAShortFileIsSilent`, which reach both answers of `input.sliced()`,
and `ReadSliceSwitchedOffIsSilent` and `LookupChainOutranksReadSlice`, which reach `judgeBatching`'s switch and breach order.
Its rows that `sliceBreach` alone decides, the count and modification-time rows, become rows of `TestSliceReason`.
`LastLineWithoutANewlineCounts` is dropped: it re-checks `shuttleengine.CountLinesUpTo`'s own answer, which `TestCountLinesUpTo` in `internal/shuttleengine/filetail_test.go` pins.
It runs in under 0.1 seconds of one `tier0` run.

**ImpactSummary:** One unexported function delegates its rule to a new pure function; its one caller `judgeBatching` is untouched, and `TestBatchingNudge` loses its slice rows to the new table.
