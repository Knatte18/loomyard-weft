# Card 3 — kept-parent-asks

**Create:**
- `plan:internal/burlerengine#updateParentAsks` -> `func updateParentAsks(files ParentReviewFiles, mutate func(record ParentAskRecord, found bool) (ParentAskRecord, error)) error`
- `plan:internal/burlerengine#seedParentAsks` -> `func seedParentAsks(files ParentReviewFiles) (ParentAskRecord, bool, error)`
- `plan:internal/burlerengine#keepParentAsks` -> `func keepParentAsks(files ParentReviewFiles, record ParentAskRecord) error`
- `plan:internal/burlerengine_test#TestParentAsks_KeptCopies` -> `func TestParentAsks_KeptCopies(t *testing.T)`
- `plan:internal/burlerengine_test#TestParentAsks_KeptCopiesHelper` -> `func TestParentAsks_KeptCopiesHelper(t *testing.T)`

**Edit:**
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
  - before returning a record to write, it calls `keepParentAsks(files, record)`: it writes through `state.WriteFile` (lock `lock.TrackedFileLockPath(target, ".lock")`, never `files.Lock`, which the callback already holds) a copy of the report of every ask number in the record whose `Report` is set, read from that path, and only after every report copy the whole-file record copy, encoded from the value about to be written. A report copy whose bytes already stand is not rewritten. A failed copy fails the update, so nothing is written live either; its error names the copy's path and the way forward: clear what blocks that path, then run the step again.
  So a tracked record copy never names a done ask whose report copy is missing, the last write under the lock leaves the record's final state, and a killed write leaves the earlier consistent pair.
- `seedParentAsks` serves the read path: `ReadParentAsks` reads as today, and when it finds no live record and a record copy stands, it runs `updateParentAsks` with an identity mutate and returns the seeded record.
- `RecordParentAsk`, `MarkParentAskPosted`, `EndParentAsk`, `ClearParentAsk`, `SettleParentAsk`, `AnswerParentAsk` and `ExpireParentAsk` swap their `state.UpdateJSON` call for `updateParentAsks`, with their callbacks unchanged. `AnswerParentAsk`'s report is written inside its callback before the copy runs, so its copy is taken in the same update. `SettleParentAsk` reads `ask.Report`, which a seed has rewritten to the live path, so a round settle after the live record and reports were deleted copies the report beside the review and succeeds.
- The file comment of `parentreview.go` and the "Parent-review asks" section of `internal/burlerengine/doc.go`, which today calls the record never-tracked, say the record and reports are mirrored under the kept directory.

Test: `TestParentAsks_KeptCopies` (tier 0, subtests, in `parentreview_test.go`) covers D3's criteria:
- record an ask, answer it in this process, then expire a second recorded ask from a second process: the test re-executes its own binary (`os.Args[0]`, `-test.run=^TestParentAsks_KeptCopiesHelper$`) with an environment variable naming the anchor and the step, and waits for it. Afterwards the record copy decodes equal to the live record and the answered ask's report copy equals the live report.
- delete the live `asks.json`: `ReadParentAsks` returns the earlier asks; a newly recorded ask takes the next number; the earlier report copy stands unchanged.
- delete the live record and the live report: `SettleParentAsk` of the done ask returns the copy path beside a review file and that copy holds the report.
- block the report copy path (`Kept/ask-<n>.report.yaml`) with a directory, then answer ask n: the call fails, its error names that path, and the record copy, as it stood before, does not name ask n done. A writer that copied the record before the reports would leave a record copy naming the done ask, so the row fails on the wrong order.
`TestParentAsks_KeptCopiesHelper` calls `tiergate.Require(t, 0)` and returns at once without its environment variable; with it, it expires the latest ask of the named anchor through `ExpireParentAsk` and fails on an error. Together they add about 1 s to a tier0 run, the re-executed child included.

D3's criterion on archived `parent-review/round-*` directories holds without a new row: no card changes `reportengine`'s decoding of them, which `TestParseParentReviewRound` and `TestParentReviewRoundNumber` in `internal/reportengine/archivedrecords_test.go` pin, and the copies sit outside the reviews root.

**ImpactSummary:** Every exported writer and the reader of the ask record in `parentreview.go` route through one new update helper; signatures stay, so the callers in loomcli, driftengine and shedadapters change nothing.

**Commit:** 3: Keep tracked copies of the parent-review ask record and reports
