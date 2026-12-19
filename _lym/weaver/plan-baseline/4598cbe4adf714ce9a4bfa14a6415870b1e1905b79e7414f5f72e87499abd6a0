# Card 7 — shedrecipe-construction-table

**Create:**
- `plan:internal/shedrecipe#constructionFailure` -> `type constructionFailure struct`
- `plan:internal/shedrecipe#TestEveryEntry_Construction` -> `func TestEveryEntry_Construction(t *testing.T)`

**Edit:**
- `internal/shedrecipe#minimalEntry`
- `internal/shedrecipe#minimalEntries`
- `internal/shedrecipe#TestSamplerSessionEntry`

**Delete:**
- `internal/shedrecipe#TestEveryEntry_RejectsUnknownConfigKey`

**Uses:**
- `internal/shedrecipe/doc.go`
- `internal/shedrecipe#emptyConfig`
- `internal/shedrecipe#assertErrContains`

**After:**
- `6-shedrecipe-rig`

**Intent:** Turn `internal/shedrecipe/conformance_test.go`'s sweep over every registry name into the package's one construction table (D4).

`TestEveryEntry_Construction` replaces `TestEveryEntry_RejectsUnknownConfigKey` in the same file.
It is `tier0`, `t.Parallel`, and adds about 2 seconds to one `tier0` run, from which the deleted sweep and the per-row construction tests the cut card removes take back more.
It keeps the sweep's frame: one subtest per name of `Names()`, failing when a name has no row in `minimalEntries`, building the row's minimal env and config and requiring a producer and no error,
then requiring that an added `bogus_key` is refused with an error naming it.

`minimalEntry` gains a list of `constructionFailure` values, each a name, a change to the minimal env or config, and the field or key the refusal names.
`minimalEntries` fills, for each name, the failures the entry's own tests assert today:
a nil seam, a blank or relative path, an empty slug, and an unknown row, seat or nested key.
They are read from the `ConstructionFailures` tests and the conformance-kind rows of `TestDarnWriteEntry_ConstructionFailures`, `TestDescribeEntry_ConstructionFailures`, `TestDiscussionWriteEntry_ConstructionFailures`,
`TestPlanWriteEntry_ConstructionFailures`, `TestMultiLLMEntry_ConstructionFailures`, `TestAheadCheckEntry`, `TestRaddleEntries`, `TestRecordSeedEntry`, `TestRecordWriteEntry`, `TestSamplerSessionEntry`,
`TestPRReviewEntry`, `TestWeaverEntry`, `TestDriftEntries`, `TestCommandEntry`, `TestSimpleEntries_UnderfilledEnv`, `TestWebsterEntry_SeamFields`, the `TestLifecycleEntries_Rejects` tests,
`TestBouncerEntry_ConstructionFailures`, `TestBurlerHalfEntries_ConstructionFailures`, `TestBurlerHalfEntries_StrictUnknownKeys`, `TestBurlerHalfEntries_RelativePathException`, and the `ConstructionFailures` subtests of `TestPartsWriteEntry` and `TestPartsPlanWriteEntry`.
Each failure row asserts the build is refused with an error naming the field or key, a value Go fills, never the refusal's wording.
A row-specific validation that is no conformance kind, such as a model spec, a reference, a color segment or a timeout, stays in its entry's own test.
The construction tests listed above stay in this card; the cut card deletes the ones the table now covers.
The comment in `internal/shedrecipe/entries_samplersession_test.go` that says `TestSamplerSessionEntry` leaves the built producer and the unknown key to `TestEveryEntry_RejectsUnknownConfigKey` names `TestEveryEntry_Construction` instead (D8).

**ImpactSummary:** One test of `internal/shedrecipe` is replaced by a wider one over the same registry sweep; no production code changes.
