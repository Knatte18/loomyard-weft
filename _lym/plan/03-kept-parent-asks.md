# Card 3 — kept-parent-asks

**Create:**
- `plan:internal/burlerengine#updateParentAsks` -> `func updateParentAsks(files ParentReviewFiles, mutate func(record ParentAskRecord, found bool) (ParentAskRecord, error)) error`
- `plan:internal/burlerengine#seedParentAsks` -> `func seedParentAsks(files ParentReviewFiles) (ParentAskRecord, bool, error)`
- `plan:internal/burlerengine#keepParentAsks` -> `func keepParentAsks(files ParentReviewFiles, record ParentAskRecord) error`
- `plan:internal/burlerengine_test#TestParentAsks_KeptCopies` -> `func TestParentAsks_KeptCopies(t *testing.T)`
- `plan:internal/burlerengine_test#TestParentAsks_KeptCopiesAcrossProcesses` -> `func TestParentAsks_KeptCopiesAcrossProcesses(t *testing.T)`

**Edit:**
- `internal/burlerengine#TestMain`
- `internal/burlerengine#ParentReviewFiles`
- `internal/burlerengine#ParentReviewFilesOf`
- `internal/burlerengine#ReadParentAsks`
- `internal/burlerengine#RecordParentAsk`
- `internal/burlerengine#MarkParentAskPosted`
- `internal/burlerengine#EndParentAsk`
- `internal/burlerengine#ClearParentAsk`
- `internal/burlerengine#SettleParentAsk`
- `internal/burlerengine#AnswerParentAsk`
- `internal/burlerengine#ExpireParentAsk`
- `internal/burlerengine/doc.go`

**Uses:**
- `plan:internal/lymdirs#KeptDirName`
- `plan:internal/lymdirs#KeptAsksDirName`
- `internal/burlerengine#ParentReviewFiles.ReportPath`
- `internal/burlerengine_test#recordParentAsks`
- `internal/burlerengine_test#answeredParentAsk`
- `internal/state#UpdateJSON`
- `internal/state#WriteFile`

**Intent:** D3 as narrowed by the decision record's added entry of 2026-12-02: the Code-Review and Drift parent asks through `ParentReviewFiles` keep a tracked copy of the ask record and of every report, written in the record's one locked update, and a missing live record is seeded from the copy.

- `ParentReviewFiles` gains `Kept string`, the asks subdirectory of the kept directory. `ParentReviewFilesOf(anchorPath)` sets it to `anchorPath` joined with `lymdirs.LymDirName`, `lymdirs.KeptDirName` and `lymdirs.KeptAsksDirName`, as it already joins `lymdirs.DotLymDirName` for the live directory. An empty `Kept`, as in a hand-built value, keeps no copy and seeds nothing. Its doc comment drops "None is tracked" for the live files and names the tracked copies. The copies are `asks.json` and `ask-<n>.report.yaml` inside `Kept`, the live files' own names.
- `updateParentAsks` is the one locked update every writer goes through: it calls `state.UpdateJSON(files.Record, files.Lock, …)`, and inside the callback:
  - when the live record is absent (`found` false) and `Kept` holds a record copy, it seeds first: it decodes the copy (a copy that does not decode is an error naming the copy's path, with the way forward: restore it from the records branch with git, or remove it to start the asks afresh), writes each tracked report copy back to `files.ReportPath(number)` and sets every seeded ask's `Report` to that live path, before `mutate` sees the record. So every reader after an adopt or takeover sees the earlier asks and reads each done ask's report, and a new ask numbers past the copy's latest.
  - it then runs `mutate`. When `mutate` answers the unchanged sentinel `errParentAskUnchanged` after a seed, the callback returns the seeded record with a nil error instead, so the seed is written.
  - before returning a record to write, it calls `keepParentAsks(files, record)`: it writes through `state.WriteFile` (lock `lock.TrackedFileLockPath(target, ".lock")`, never `files.Lock`, which the callback already holds) a copy of the report of every ask number in the record whose `Report` is set and whose live file at that path exists, read from that path, and only after every report copy the whole-file record copy, encoded from the value about to be written. A report copy whose bytes already stand is not rewritten. A done ask whose live report is absent keeps the report copy that stands, written when the ask was answered, and the update goes on, so the re-ask the parent seat makes after a dropped report is recorded. A live report that exists but cannot be read, and a failed copy write, fail the update, so nothing is written live either; the error names the path and the way forward: clear what blocks that path, then run the step again.
  So a tracked record copy never names a done ask whose report copy was not written while its live report stood, the last write under the lock leaves the record's final state, and a killed write leaves the earlier consistent pair.
- `seedParentAsks` serves the read path: `ReadParentAsks` reads as today, and when it finds no live record and a record copy stands, it runs `updateParentAsks` with an identity mutate and returns the seeded record.
- `RecordParentAsk`, `MarkParentAskPosted`, `EndParentAsk`, `ClearParentAsk`, `SettleParentAsk`, `AnswerParentAsk` and `ExpireParentAsk` swap their `state.UpdateJSON` call for `updateParentAsks`, with their callbacks unchanged. `AnswerParentAsk`'s report is written inside its callback before the copy runs, so its copy is taken in the same update. `SettleParentAsk` reads `ask.Report`, which a seed has rewritten to the live path, so a round settle after the live record and reports were deleted copies the report beside the review and succeeds.
- The file comment of `parentreview.go` and the "Parent-review asks" section of `internal/burlerengine/doc.go`, which today calls the record never-tracked, say the record and reports are mirrored under the kept directory.

Tests cover D3's criteria:
- `TestParentAsks_KeptCopiesAcrossProcesses` (tier 1, in a new tier1 file of the package, `parentreview_integration_test.go`): record an ask, answer it in this process, then expire a second recorded ask from a second process: the test re-executes its own binary (`os.Args[0]`) with an environment variable naming the anchor, and waits for it. `TestMain` checks that variable before the tests run: when it is set, it expires the named anchor's latest ask through `ExpireParentAsk`, exits 0 on success and non-zero with the error on stderr otherwise, and runs no test. Afterwards the record copy decodes equal to the live record and the answered ask's report copy equals the live report.

`TestParentAsks_KeptCopies` (tier 0, subtests, in `parentreview_test.go`) holds the in-process rows:
- delete the live `asks.json`: `ReadParentAsks` returns the earlier asks; a newly recorded ask takes the next number; the earlier report copy stands unchanged.
- delete the live record and the live report: `SettleParentAsk` of the done ask returns the copy path beside a review file and that copy holds the report.
- block the report copy path (`Kept/ask-<n>.report.yaml`) with a directory, then answer ask n: the call fails, its error names that path, and the record copy, as it stood before, does not name ask n done. A writer that copied the record before the reports would leave a record copy naming the done ask, so the row fails on the wrong order.
Adds about 0.1 s to a tier0 run.

The shedadapters row "a previous round done whose report is missing asks" (`internal/shedadapters/parentseat_test.go`), which drops the live report and then records a new ask, and the burlerengine gate row "a done ask whose report is missing is a gate error" (`internal/burlerengine/parentreview_test.go`) stay unchanged: `keepParentAsks` skips a done ask whose live report is absent.

D3's criterion on archived `parent-review/round-*` directories holds without a new row: no card changes `reportengine`'s decoding of them, which `TestParseParentReviewRound` and `TestParentReviewRoundNumber` in `internal/reportengine/archivedrecords_test.go` pin, and the copies sit outside the reviews root.

**ImpactSummary:** Every exported writer and the reader of the ask record in `parentreview.go` route through one new update helper; signatures stay, and a dropped live report still lets an update through, so the callers in loomcli, driftengine and shedadapters and their tests change nothing. `TestMain` gains the child-process branch.

**Commit:** 3: Keep tracked copies of the parent-review ask record and reports
