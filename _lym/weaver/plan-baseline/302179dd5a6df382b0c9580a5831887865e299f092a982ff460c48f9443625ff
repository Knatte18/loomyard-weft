# Card 7 — finalize-index-row

**Create:**
- `plan:internal/landingshed#Finalize.keepTaskTip` -> `func (fz *Finalize) keepTaskTip(earlier MergeRecord) error`
- `plan:internal/landingshed#Finalize.settleLanding` -> `func (fz *Finalize) settleLanding(made string) error`
- `plan:internal/landingshed#Finalize.writeIndexRow` -> `func (fz *Finalize) writeIndexRow() error`
- `plan:internal/loomcli#indexRowBase` -> `func indexRowBase(l *lymcwd.Location, recipe string) func() (shedrun.IndexRow, error)`
- `plan:internal/loomcli#driftVerdictWord` -> `func driftVerdictWord(records driftengine.Records) string`
- `plan:internal/loomcli#TestDriftVerdictWord` -> `func TestDriftVerdictWord(t *testing.T)`
- `plan:internal/landingshed#TestFinalize_LandingRecordAndIndexRow` -> `func TestFinalize_LandingRecordAndIndexRow(t *testing.T)`
- `plan:internal/loomcli#TestFinalize_IndexRowOverRealParents` -> `func TestFinalize_IndexRowOverRealParents(t *testing.T)`

**Edit:**
- `internal/landingshed#Finalize.mergeParent`
- `internal/landingshed#Finalize.landUnderLock`
- `internal/landingshed#Finalize.landHeld`
- `internal/landingshed#Finalize.landPrefix`
- `internal/landingshed#Finalize.mergeOnGitHub`
- `internal/landingshed#Finalize.pushParent`
- `internal/loomcli#landingDeps`
- `internal/testkit/envkit#nilLegal`

**Extends:**
- `internal/landingshed#Deps`

**Uses:**
- `plan:internal/shedrun#LandingRecord`
- `plan:internal/shedrun#ReadLandingRecord`
- `plan:internal/shedrun#WriteLandingRecord`
- `plan:internal/shedrun#IndexRow`
- `plan:internal/shedrun#WriteIndexRow`
- `plan:internal/shedrun#ParseIndexRow`
- `plan:internal/shedrun#IndexRowRel`
- `plan:internal/shedrun#LandingRecordRel`
- `plan:internal/shedrun#KeptDirRel`
- `plan:internal/fabricengine#LandingSearch`
- `plan:internal/fabricengine#Fabric.FindLanding`
- `plan:internal/fabricengine#Fabric.CommitTime`
- `internal/landingshed#ReadMergeRecord`
- `internal/landingshed#MergeRecord`
- `internal/landingshed#Finalize.handedOverStop`
- `internal/landingshed#recordingParentMerger`
- `internal/landingshed#fakePullRequestAPI.Merge`
- `internal/loomcli#driftRecordsDeps`
- `internal/driftengine#ReadRecords`
- `internal/driftengine#Records`
- `internal/boardengine#OpenHub`
- `internal/boardengine#Board.GetTask`
- `internal/loomengine#DiscussionDecisionRecordRel`
- `internal/loomengine#LoomReviewsDirRel`
- `internal/loomengine#LandingDirRel`
- `internal/driftengine#DirRel`
- `internal/loomcli#newQueueHub`
- `internal/loomcli#queueHub.deps`
- `internal/loomcli#queueHub.call`
- `internal/loomcli#queueHub.requireDone`
- `internal/loomcli#queueHub.commitOnParent`
- `internal/loomcli#queueHub.pushParent`
- `internal/loomcli#queueHub.recordingGate`
- `internal/loomcli#queueHub.setPullRequestMode`
- `internal/loomcli#githubOrigin`
- `internal/testkit/prkit#API.Script`
- `internal/landingshed/doc.go`
- `internal/loomcli/doc.go`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestLandingDeps_EveryFieldPopulated`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**Intent:** D5, with the parent's added entry of 2026-11-26: Finalize keeps a landing record (kept tip and landing commit) in the kept directory and writes one index row per landed run before the commit its records push carries.

New `Deps` fields, each set by `landingDeps`, so `TestLandingDeps_EveryFieldPopulated` passes unchanged. A nil seam or an empty `KeptDir` (card 4) keeps no landing record and writes no index row, as for struct-literal tests. envkit's `nilLegal` gains `Landing.FindLanding`, `Landing.CommitTime` and `Landing.IndexRowBase`, the seams whose nil keeps no landing record and writes no index row, so `NilSeams` skips them and `TestFullEnv_FillsEverySeam` passes unchanged:
- `FindLanding func(keptTip string) (fabricengine.LandingSearch, error)`: `fabricengine.Open(l)` then `FindLanding(parentBranch, keptTip)` over the task pair, whose code repository holds the parent branch.
- `CommitTime func(sha string) (time.Time, error)`: the same pair's `CommitTime`.
- `IndexRowBase func() (shedrun.IndexRow, error)`: `indexRowBase(l, recipe)`, which fills the fields Finalize does not know: `Handle` and `Title` from `boardengine.OpenHub(l.HubPath)` and `GetTask(seedSlug(l.WorktreeName))`, empty when the board holds no entry; `Recipe` from `landingDeps`' recipe; `DriftVerdict` from `driftVerdictWord(driftengine.ReadRecords(driftRecordsDeps(l)))`: empty when `ScopeFound` is false (no Drift row ran) and otherwise `off`, `deferred`, `not run`, `passed` or `failed` from the scope record and its last check. A failed board or drift read is logged at Warn and leaves those fields empty, so a read failure never stops a landing the parent-side merge already made; and `KeptRecords`, the `_lym/`-relative paths among the decision record, the reviews directory, the landing directory, the drift directory, the kept asks and landing fixer subdirectories, the landing record and the index row that exist on disk. Every source is durable, so a resume answers the same.

Kept tip, in `mergeParent`: right after `readMergeBefore` and before `fz.resolver.Resolve`, `keepTaskTip(before.earlier)` writes the task branch's tip (`before.taskHead`) into the landing record as `KeptTip`. A record with no kept tip always takes it. A record that already holds one keeps it
- when the task's tip is an ancestor of `refs/heads/<parent>` (`deps.IsAncestor`), as after a merge-in that fast-forwarded the task branch onto a hand merge; or
- when the task's tip is still the commit the last merge-in left: `earlier.MergeCommit`, or `earlier.TaskHead` when `earlier.UpToDate`.
Both exceptions need a kept tip already standing, since Parent-Align writes the same merge record (`MergeRecordPath`), so Finalize's first merge-in finds the task tip equal to Parent-Align's last merge commit and must still keep it.
So a fixer commit made after a merge-in moves the kept tip, and a fast-forward or a repeated merge-in on a resume or retry pass never does. A failed write ends the call with the error.

Landing commit, `settleLanding(made)`: made is a commit Finalize knows landed the run, empty when it knows none.
- made set: the record's `LandingCommit` becomes made and `NoLanding` is cleared.
- made empty, and the record names a landing commit that `deps.IsAncestor(commit, "refs/heads/<parent>")` shows the parent holds: kept, never re-read from the parent's head.
- otherwise the record's landing commit is treated as absent and `FindLanding(KeptTip)` (the task head when the record holds no kept tip) replaces it: its `Commit`, or none with `NoLanding` set to its `None`.
It reads and writes through card 2's record functions; an error returns.
Its call sites:
- `mergeOnGitHub`: after GitHub's merge succeeds and before the parent fetch, `settleLanding(sha)` with the SHA card 5 returns, when it is not empty. The parent-side merge then reports up to date, and the fast-forwarded parent holds the commit.
- `landUnderLock`: after the parent-side merge succeeds it keeps the `MergeResult` (today discarded) and calls `settleLanding(landed)` when the merge was not `AlreadyUpToDate` and the head read succeeded, and `settleLanding("")` otherwise. That covers a hand merge, an adopter's landing, an empty squash reported up to date with a source that is no ancestor, and a parent reset to origin past a discarded local merge.
- `landHeld`: `settleLanding("")`, unless the record holds no landing commit the parent holds and `ownLandingCommit` answers own, when it passes that commit.
- `landPrefix`: `settleLanding(own)`, the run's own chain commit.
A failed settle fails the call as a failed stop, whose error ends with the way forward `lym loom resume`; every input is durable, so the resumed landing settles the same commit.
The existing `recordLanding` calls stay as they are.

Index row, `writeIndexRow`, called in `pushParent` right after `handedOverStop` and before both the `pushRecords` branch and `LandLocally`, so Finalize's own status commit, which card 1 makes stage the kept directory, carries the row that its records push sends.
- It takes `IndexRowBase()` and sets `Slug` and `ParentBranch` from `Deps`.
- From the landing record: `LandingCommit` and `LandingTime` (`CommitTime`, RFC 3339 UTC), or `NoLanding`.
- `PullRequestURL` from the run's pull request record (`deps.PullRequest.RecordPath`) when found, else from `BeamRecord` when recorded. Both are read here, before `dropBeamRecord` runs after `pushParent`.
- It writes through `shedrun.WriteIndexRow`; a failure fails the call as a failed stop whose error names `lym loom resume`.
A run handed over, cancelled or halted before `pushParent` writes none. A resumed Finalize rewrites a byte-identical row, since every field comes from durable records.
`writeIndexRow` runs before the parent's pusher pushes the parent, so "after the parent push" in D5 is read as after the parent-side landing and its hand-off. That is the last point before the records commit `LandLocally` holds back, the one that carries the row to origin and to the archive tag.
A parent push the pusher later finds refused as protected leaves the row naming the discarded local merge; the decision record's added entry of 2026-12-02 on the protected-branch refusal accepts that, and no later step settles the row again.

Tests:
- `TestFinalize_LandingRecordAndIndexRow` (tier 0, table over `NewTestDeps`-built Finalize with `recordingParentMerger`, `fakePullRequestAPI` and fake `FindLanding`, `CommitTime`, `IndexRowBase`, `IsAncestor` seams, `KeptDir` a temp directory). Expected rows are literals. Rows:
  - a merge that commits names the parent's head and its time;
  - a second call whose merge is up to date, with the record's commit held by the parent, leaves a byte-identical row and never calls `FindLanding`;
  - a record whose commit the parent no longer holds is replaced by `FindLanding`'s answer;
  - `FindLanding` answering `LandingNoNetChange` gives a row with no commit and no time carrying that reason;
  - a landing through the pull request records the SHA the fake's `Merge` answers, and the row holds the recorded pull request's URL;
  - `mergeParent` with a merge record another row wrote and no landing record keeps the task tip even though it equals that record's `MergeCommit`;
  - a second merge-in at the earlier `MergeCommit` leaves the kept tip, and so does one at the earlier `TaskHead` of an up-to-date merge record;
  - a task tip the parent holds as an ancestor leaves the kept tip;
  - a fixer commit made after a merge-in moves the kept tip to it;
  - a held landing whose queue entry names its own landed commit records that commit;
  - a beam landing with a fake `BeamRecord` holds the beam's pull request URL in the row;
  - a call that hands over writes no row, and so does one that halts on a failing gate before `pushParent`, as a cancelled run's last Finalize does.
  Adds under 0.4 s to a tier0 run.
- `TestDriftVerdictWord` (tier 0, table over `driftengine.Records` literals): no scope recorded gives "", and the off scope, a deferred check, no check run, a passed check and a failed check give `off`, `deferred`, `not run`, `passed` and `failed`. Adds under 0.01 s.
- `TestFinalize_IndexRowOverRealParents` (tier 1, in `finalize_queue_integration_test.go`, rows over `newQueueHub` with real git and the real `landingDeps` wiring). Each row reads `index-row.json` from the run's kept directory and from the records commit the landing holds:
  - a plain landing: row commit, time, parent branch, handle, title, recipe and kept-record paths match the run, and the row is in the records commit;
  - a resume after another run landed on the parent leaves a byte-identical row;
  - a resume whose merge makes a new commit records that commit;
  - a hand `--no-ff` merge of the task into the parent with another run's commit on top, then Finalize merging that parent into the task itself, names the hand merge;
  - a merge-in whose gate (`recordingGate`) fails and halts the run, then the operator's hand squash of the task into the parent, then a resume, which lands through `landHeld`, names the squash commit (the added entry's criterion; the squash must follow the halt, since a parent already holding the work runs no gate: the unlocked merge returns at once on a held parent, and `actOnOutcome` answers `queueHeld` for a held parent before it reads the queue entry's outcome);
  - a batch of two runs, whose leader lands through `landPrefix` and whose member's own call lands through `landHeld`: each row names that run's own chain commit;
  - an adopter-first squash with another commit on top names the squash;
  - a pull-request `trail` landing through `githubOrigin` with `prkit.API.Script(prkit.MethodMerge, prkit.Answer{MergeSHA: …})`, the test making that squash commit on origin first, names the squash commit and holds the pull request's URL;
  - a task whose commits leave no net change gives a row with no landing commit and no time that says so.

**ImpactSummary:** Finalize gains one record step before each merge-in, one settle step at each of its four landing sites and one row write before its records commit; the new `Deps` seams are set in `landingDeps` alone, every struct-literal test runs with them nil, and envkit's `nilLegal` names them.

**Commit:** 7: Keep the landing record and write the index row at Finalize
