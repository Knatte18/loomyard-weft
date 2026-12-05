# Card 6 — farm-results-send

**Create:**
- `plan:internal/farmserve#junitFileName` -> `const junitFileName = "junit.xml"`
- `plan:internal/farmserve#junitFilePath` -> `func junitFilePath(runDir string) string`
- `plan:internal/farmserve#resultsFileChunks` -> `func resultsFileChunks(runDir string, limit int64) ([]farmwire.ResultsChunk, error)`
- `plan:internal/farmserve#TestResultsFileChunks` -> `func TestResultsFileChunks(t *testing.T)`

**Edit:**
- `internal/farmserve#runRequest`
- `internal/farmserve#runSession`
- `internal/farmserve#runSession.run`
- `internal/farmserve#connection.startRun`
- `internal/farmserve_test#TestRunnerMode`

**Extends:**
- `internal/farmserve/doc.go`

**Uses:**
- `plan:internal/farmwire#JUnitFileEnv`
- `plan:internal/farmwire#ResultsChunk`
- `plan:internal/farmwire#FrameResultsChunk`
- `plan:internal/farmwire#MaxResultsFileBytes`
- `internal/farmwire#MaxChunkBytes`
- `internal/farmserve#connection.send`

**Intent:** Make the farm write a `JUnitResults` run's file outside its tree and send it back ahead of the run's result (D3).

`junitFilePath` is `junit.xml` in the run directory's `lymdirs.FarmRunTmpName` directory,
the run's temporary directory, which `cmd/lymfarm` names as the runner's `Tmp` and the run's `TMPDIR`.
It lies outside the tree, so the stray-file check never sees it, and the server empties it with the run directory.
`runRequest` adds `farmwire.JUnitFileEnv=<junitFilePath(opts.RunDir)>` to the attempt's final env `Set` when the request asks for the file,
so neither a sent entry nor the tier's env changes it; a request that does not ask sets no such variable.

`resultsFileChunks` opens that file through `os.OpenInRoot` on the run directory, so no link leads outside it,
refuses anything but a regular file, and refuses a file over limit.
It splits the file into `ResultsChunk` values of at most `farmwire.MaxChunkBytes`, the last one marked `Last`;
an empty file gives one chunk with no data.
`runSession` gains `sendResults func([]farmwire.ResultsChunk)`, nil to send none.
`runSession.run` calls it once the runner gave a result for a request that asks for the file,
with `resultsFileChunks(s.dir.path, farmwire.MaxResultsFileBytes)`, before its deferred empty of the run directory.
A missing, linked or oversized file sends nothing and is logged, and the caller reads the missing file as no verdict (card 8).
`connection.startRun` sets `sendResults` to send each chunk as a `FrameResultsChunk` of the run through `connection.send`,
so they go out before the goroutine's `sendRunEnd`, in order.
A chunk the caller does not take is the caller's to drop; the farm learns nothing of it.

`TestResultsFileChunks` is tier0, with rows over files in a temp directory:
a file of two chunks and a bit splits at `MaxChunkBytes` with the right offsets and `Last` on the third;
an empty file gives one empty last chunk;
a missing file, a symlink to a file outside the run directory and a file over a small limit each return an error.
It adds about 0.1 seconds to one `tier0` run.
`TestRunnerMode` (tier1) widens its `ACommandGetsTheRunsEnvironmentOverTheSentOne` subtest:
a request that sets `JUnitResults` gets `LYM_JUNIT_FILE` at `junitFilePath` of the run directory, over a sent entry of that name.
`TestSocketWithAFarm` covers the send end to end once card 7 relays it.
`doc.go`'s Runs section says a run that asks for its JUnit file sends it in results chunks ahead of its end frame, at most 32 MiB,
and its runner section names the variable.

**ImpactSummary:** The farm server's run path gains one env entry and an optional send before the run's end; runs that do not ask for the file behave as before.
