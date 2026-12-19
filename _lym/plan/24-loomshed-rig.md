# Card 24 — loomshed-rig

**Create:**
- `plan:internal/loomshed#newScratchRepo` -> `func newScratchRepo(t *testing.T) string`

**Edit:**
- `internal/loomshed#TestCleanGate`
- `internal/loomshed#TestVerifyGate_NoticesTheParentOnceItsBudgetIsSpent`
- `internal/loomshed#TestVerifyGate_TerminalOnlyForARunnerCrash`
- `internal/loomshed#TestVerifyGate_DarnFormRunsTheFailedTestsAloneFirst`
- `internal/loomshed#TestPatternBaseReader`
- `internal/loomshed#newCitationRepo`

**Move:**
- `internal/loomshed#plantWebsterBegun`
- `internal/loomshed#plantWeaverBegun`
- `internal/loomshed#archiveWebsterRecord`
- `internal/loomshed#archiveWeaverRecord`
- `internal/loomshed#plantCorruptState`
- `internal/loomshed#verifyLogs`
- `internal/loomshed#mustRead`
- `internal/loomshed#exists`
- `internal/loomshed#writeTestFile`
- `internal/loomshed#writeCitationFiles`
- `internal/loomshed#fakeWebsterRun`
- `internal/loomshed#fakeWeaverRun`
- `internal/loomshed#writeBatcherConfig`
- `internal/loomshed#planInnerProducer`
- `internal/loomshed#planCommitRecorder`

**Uses:**
- `internal/loomshed/doc.go`

**Intent:** Grow `internal/loomshed/fixture_test.go` into the package's one rig (D3), with one scratch-repo builder for its git tests.

`newScratchRepo` (new, in `internal/loomshed/fixture_test.go`) makes a temp directory, runs `git init -b main`, sets `user.email` and `user.name`, commits one file with `gitkit.CommitFile`, and returns the directory:
the four lines each git test of the package now repeats inline.
The listed tests and `newCitationRepo` call it in place of their own lines; each test's other git steps stay.
The git tests the gate-flows card replaces keep their inline lines until it deletes them.

The listed helpers, declared in the file that first needed them and called from other files too, move into `internal/loomshed/fixture_test.go` unchanged, with their doc comments.
A move within package `loomshed` changes no caller.
The external test package's raddle fixtures stay in `internal/loomshed/raddlefile_test.go` and `internal/loomshed/raddlecheck_test.go`, which cannot reach the internal rig.

No `tier1` git call is added: each test makes the same git calls as before through the builder.

**ImpactSummary:** Six git tests of `internal/loomshed` call one shared builder; fifteen helpers change file; no production code changes.
