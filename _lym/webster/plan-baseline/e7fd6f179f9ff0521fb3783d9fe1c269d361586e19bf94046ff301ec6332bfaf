# Card 2 — takeover-entry-seam

**Create:**
- `plan:internal/fabriclayout#TakeoverEntry` -> `type TakeoverEntry struct`
- `plan:internal/fabriccli#statusCodec` -> `func statusCodec() *fabricengine.StatusCodec`
- `plan:internal/fabriccli#runLocks` -> `func runLocks() *fabricengine.RunLocks`
- `plan:internal/fabriccli#takeoverEntryOf` -> `func takeoverEntryOf(data []byte) (fabriclayout.TakeoverEntry, bool, error)`
- `plan:internal/fabriccli#StatusCodecForTest` -> `func StatusCodecForTest() *fabricengine.StatusCodec`
- `plan:internal/fabriccli#RunLocksForTest` -> `func RunLocksForTest() *fabricengine.RunLocks`
- `plan:internal/shedengine_test#TestTakeoverEntry_DeclaresShedsTakeoverKeys` -> `func TestTakeoverEntry_DeclaresShedsTakeoverKeys(t *testing.T)`

**Edit:**
- `internal/fabricengine#StatusCodec`
- `internal/fabricengine#RunLocks`
- `internal/fabriccli#InstallRequiredSeams`
- `internal/fabriccli_test#TestInstallRequiredSeams`
- `internal/fabricengine/doc.go`
- `internal/shedengine/doc.go`

**Uses:**
- `internal/fabriccli#runRecordPaths`
- `internal/fabriccli#RunRecordPathsForTest`
- `internal/shedengine#Takeover`
- `internal/shedengine#ParseStatusTolerant`
- `internal/shedrun#StatusLock`
- `internal/fabriclayout/doc.go`
- `internal/fabriccli/doc.go`

**Intent:** Add fabric's own takeover entry and the two seam members the takeover reads and writes need, ahead of the cut in card 4, which is their first caller (D13).

`fabriclayout.TakeoverEntry` holds `Machine`, `Subject` and `At` as strings with the JSON keys `machine`, `subject` and `at`, today's JSON shape of `shedengine.Takeover`.
It is the export the record names for the layout package.

`StatusCodec` gains the field `Takeover func(data []byte) (entry fabriclayout.TakeoverEntry, found bool, err error)`, the takeover decoder seam: it fills fabric's entry from a status record's bytes, found false when the record holds no takeover entry, and an error for bytes that do not parse.
`RunLocks` gains the field `StatusLock func(l *lymcwd.Location, runID string) string`, the lock path of one run's status record in a records worktree.
Both are struct fields, so no arrow; both seams stay required, and their existing setters keep their nil and restore meaning.

`InstallRequiredSeams` installs `statusCodec()` and `runLocks()`, which build today's two adapters plus the new members: `takeoverEntryOf` decodes through `shedengine.ParseStatusTolerant` and copies the three fields of `Status.Takeover`, and `StatusLock` is `shedrun.StatusLock`.
`StatusCodecForTest` and `RunLocksForTest` sit in `internal/fabriccli/export_test.go` beside `RunRecordPathsForTest`, returning those two constructors' values.

Tests:
- `TestInstallRequiredSeams` (tier1, not parallel, as today) gains the adapter rows, over a status file shed's own writer wrote, `state.UpdateJSON` of a `shedengine.Status` as the test already does:
  one with a `Takeover` set decodes to the same three values with found true; one without a takeover reads found false; bytes that do not parse return an error.
  It also asserts `RunLocksForTest().StatusLock(pair, slug)` names the lock the test's own write took.
- `TestTakeoverEntry_DeclaresShedsTakeoverKeys`, tier0, in `internal/shedengine/takeoverentry_test.go`, a file of the `shedengine_test` package card 1 creates that holds tier0 tests only, carries `//lym:seam internal/shedengine#Takeover` and `//lym:seam internal/fabriclayout#TakeoverEntry`.
  It reflects over both structs and fails when their field sets' JSON keys differ, the parity the record's criterion asks for.
  About 0.05 seconds added to one tier0 run.

`internal/fabricengine/doc.go`'s "Required seams" paragraph now says the seams supply the run-records paths, the run locks (the prime run lock and a run's status lock) and the status codec, its takeover decoder included.
`internal/shedengine/doc.go`'s status codec section also names `ParseStatusTolerant`'s `Takeover` field as the source of the codec's takeover decoder, beside `StatusLastMachine` and `StatusRecorded`.

**ImpactSummary:** Two struct fields and one layout type are added; the only production change of behaviour is the installer filling the new fields, and no caller reads them until card 4.
