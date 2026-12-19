# Card 29 — loomshed-write-flows

**Create:**
- `plan:internal/loomshed#TestWriteRows` -> `func TestWriteRows(t *testing.T)`
- `plan:internal/loomshed#TestDependencyAwait_Flow` -> `func TestDependencyAwait_Flow(t *testing.T)`
- `plan:internal/loomshed_test#TestRaddle_Flow` -> `func TestRaddle_Flow(t *testing.T)`

**Uses:**
- `internal/loomshed#writeDiscussionFixture`
- `internal/loomshed#seedPlanFormatFixture`
- `internal/loomshed#newDarnFixture`
- `internal/loomshed#newRecordWriteFixture`
- `internal/loomshed#newRecordSeedFixture`
- `internal/loomshed#planInnerProducer`
- `internal/loomshed#planCommitRecorder`
- `internal/loomshed#newAwaitFixture`
- `internal/loomshed_test#newRaddleFileFixture`

**After:**
- `25-loomshed-await-rule`

**Intent:** Add the package's `tier0` flows (D4): the write rows, the dependency await and the raddle.

`TestWriteRows`, in `internal/loomshed/discussionwrite_test.go`, about 2 seconds in one `tier0` run:
one table over Discussion-Write, Plan-Write, Darn-Write, Record-Write and Record-Seed, each driven through its producer's `Call` once to Done and once to Stuck,
asserting the outcome, the pointer's path and reason, and the record or commit each row writes on Done.

`TestDependencyAwait_Flow`, in `internal/loomshed/dependencyawait_test.go`, about 0.5 seconds:
one flow over the await fixture that parks on a pending dependency, unparks and merges the parent once nothing is pending, and settles the record on the next pass,
asserting each pass's outcome, the plan-ahead record's marks and the commits of the marks.

`TestRaddle_Flow`, in package `loomshed_test` in `internal/loomshed/raddlefile_test.go`, about 1 second:
one flow over the raddle-file fixture from a staged proposal to filed board entries, asserting the outcome, the filed entries and the raddle state each step leaves.

`TestPlanGateFindings` stays as the kept plan gate flow that builds its index through `planglyph.NewSlottedIndex`,
so `internal/loomshed` keeps its entry in `cmd/lym/treesitterlink_integration_test.go`'s allowed links.
