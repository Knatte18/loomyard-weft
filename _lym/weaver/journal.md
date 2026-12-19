## Batch 01-reedengine-verb-family-call-tests, attempt 1

The card gate fails a package with more top-level tests and subtests than the merge base; a table row counts as a subtest when it runs through t.Run.
Card 1 therefore has no PasteSubmit or ShellWindow wrapper subtests (rows are named "PasteSubmit/<row>" and "ShellWindow/<row>/<via>"),
and TestWindowVerbs_TmuxCalls' WindowTarget subtest is one body with no children.
Card 2 ran `lym gate baseline raise` for internal/reedengine for this task.
TestWindowVerbs_TmuxCalls carries the //testtiming:keep marker of the former TestPinGeometryOptionsLocked, whose subtests are now under its Geometry subtest.
windowsize_test.go holds TestPinArgvs beside the two shared helpers.
Card 3 created a new windowtarget_test.go for TestStrandsWindowChoice after card 1 deleted the old one.
Comment lint fails a comment line over the length limit or wrapped mid-sentence.

Reads:
- `internal/reedengine/verbfamilies_test.go`: the four per-verb-family tier0 tests, one per family
- `internal/reedengine/faketmux_test.go`: the fakeTmux script, its verb names and its derived session listings
- `internal/reedengine/enginefixture_helper_test.go` lines 15-62: newTestEngine
- `internal/reedengine/strand_test.go` lines 550-566: installIfAbsentTmux
- `internal/reedengine/generation_test.go`: answerGenerations, unprobeableSession and the classification table
