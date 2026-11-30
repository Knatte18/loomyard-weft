# Card 5 — ended-and-finalize-rules

**Create:**
- `plan:internal/fabriccore#EndedDone` -> `const EndedDone = "done"`
- `plan:internal/fabriccore#EndedRemoved` -> `const EndedRemoved = "removed"`
- `plan:internal/fabriccore#CreatedStampMatches` -> `func CreatedStampMatches(run fabriclayout.LedgerRun, stamp string) bool`
- `plan:internal/fabriccore#JudgeEndedAtTip` -> `func JudgeEndedAtTip(slugs []string, localCreated map[string]string, tip []fabriclayout.LedgerRun) (ended map[string]string, absent []string)`
- `plan:internal/fabriccore#JudgeEndedInHistory` -> `func JudgeEndedInHistory(absent []string, localCreated map[string]string, runs []fabriclayout.LedgerRun, ended map[string]string) []string`
- `plan:internal/fabriccore#FinalizeEnteredByPair` -> `func FinalizeEnteredByPair(how string, rows fabriclayout.RunStatusRows) (entered, askParent bool)`
- `plan:internal/fabriccore#FinalizeEnteredByPrime` -> `func FinalizeEnteredByPrime(rows fabriclayout.RunStatusRows) bool`
- `plan:internal/fabriccore_test#TestEndedRuns` -> `func TestEndedRuns(t *testing.T)`
- `plan:internal/fabriccore_test#TestFinalizeEntered` -> `func TestFinalizeEntered(t *testing.T)`
- `plan:internal/boardengine_test#TestEndedSetOnOrigin` -> `func TestEndedSetOnOrigin(t *testing.T)`
- `plan:internal/shedengine_test#TestReplayFinalizeCheck` -> `func TestReplayFinalizeCheck(t *testing.T)`
- `plan:internal/shedengine_test#TestReplayRefusesAnUnsuppliedCodec` -> `func TestReplayRefusesAnUnsuppliedCodec(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#readEndedSet`
- `internal/fabricengine#finalizeEnteredRead`
- `internal/fabricengine#withoutFinalizeEntered` -> `func withoutFinalizeEntered(l *lymcwd.Location, ended EndedSet) (EndedSet, error)`
- `internal/fabricengine#replayWeft`
- `internal/fabricengine#replayBolt`
- `internal/fabricengine#readOriginEnded`
- `internal/fabricengine#pushClassified`
- `internal/fabricengine#runDirectorySlug`
- `internal/fabricengine#weftRunSlug`
- `internal/fabricengine#Fabric.Pull`
- `internal/fabricengine#landingRunDone`
- `internal/fabricengine/doc.go`
- `internal/fabricengine_test#TestRecordsReplay`
- `plan:internal/fabricengine_test#TestRunRecordVerbs_RefuseAnUnsuppliedSeam`

**Delete:**
- `internal/fabricengine#endedDone`
- `internal/fabricengine#endedRemoved`
- `internal/fabricengine#createdStampMatches`
- `internal/fabricengine#runStatusRows`
- `internal/fabricengine#runStatusRows.names`
- `internal/fabricengine#runStatusRows.historyNames`
- `internal/fabricengine#readRunStatusRows`
- `internal/fabricengine#finalizeRow`
- `internal/fabricengine#raddleFileRow`
- `internal/fabricengine#landRow`
- `internal/fabricengine#worktreeTeardownRow`

**Uses:**
- `internal/fabriccore#RefuseUnsupplied`
- `internal/fabricengine#SetRunRecordPaths`
- `internal/fabricengine#SetStatusCodec`
- `internal/fabricengine#Bolt.Pull`
- `internal/fabricengine#Bolt.PushRecorded`

**Intent:** Move the ended-set rule and the Finalize check of the records replay into `internal/fabriccore`, and cut `replay.go` and `pull.go` off `internal/shedrun` (D6, D13, Delivers).
`EndedSet` and `EndedHandedOver` stay in `internal/fabricengine`, so the origin reconcile and push files that use them do not change.

**Ended set.** `JudgeEndedAtTip` is today's first half of `readEndedSet` over the ledger runs at origin's tip:
a slug held there whose run is ended and whose created stamp matches is `EndedDone`; a slug not held is returned in `absent`, in input order.
`JudgeEndedInHistory` is one step of today's history walk over the runs of one commit, newest first:
each absent slug the commit holds with a matching stamp is set `EndedDone` when that run is ended and `EndedRemoved` otherwise, and the still-absent slugs are returned.
`CreatedStampMatches` is today's `createdStampMatches`.
`readEndedSet` keeps its signature, its reads and its error texts, calling `JudgeEndedAtTip` once and `JudgeEndedInHistory` per commit while any slug is absent, so it reads no more commits than today (D2).
`landingRunDone` compares with `fabriccore.EndedDone` in place of the deleted `endedDone`.

**Finalize check.** `FinalizeEnteredByPair` is today's pair half of `finalizeEnteredRead`:
entered when the history names `Finalize`, or when `how` is `EndedDone` and the current producer is `Raddle-File`;
`askParent` when the current producer is `Finalize` and neither held, so the engine reads whether the parent branch holds the task's work.
`FinalizeEnteredByPrime` is the prime half: entered when the state is `done` or the current producer or a history producer is `Land` or `Worktree-Teardown`.
The row names are unexported constants of the core file, replacing the engine's four.
`finalizeEnteredRead` reads the pair's status at `RunRecordPaths.StatusFile(pairLocation, RunRecordPaths.SelfRunID)` and the prime's at `RunRecordPaths.StatusFile(primeLocation, slug)`, decodes each through `StatusCodec.Rows`, wraps a decode error as today's `decode <path>: <err>`, and asks the two core functions in today's order.
A missing file reads as not found, as today, and `finalizeEntered`'s count-as-entered on a read error is unchanged.

**The seam refusals.**

- `Fabric.Pull` refuses, before its `SkipGit` return and its merge-record check, a process lacking `SeamRunRecordPaths`, through `refuseUnsuppliedSeams`, with nothing read or recorded, as `PushPairAnchored` already refuses its own (`pushanchored.go`).
  Its weft arm reads run directories through `weftRunSlug` and the replay, so the refusal names that seam before either side moves.
  With it, every `weftRunSlug` and `runDirectorySlug` call sits behind a refusal of that seam: the pull's here, the records pushes' in `PushPairAnchored` and `coalescePushSides`, and the origin reconcile's in `fabriccore.OriginJudge`, whose needed seams include `SeamRunRecordPaths` and `SeamStatusCodec` (`originjudge.go`).
- `withoutFinalizeEntered` now returns an error.
  With no slug in `ended` other than an `EndedHandedOver` one, it returns the set unchanged and reads no seam, as today, since such a slug is never checked.
  Otherwise it first refuses, through `refuseUnsuppliedSeams(fabriccore.SeamRunRecordPaths, fabriccore.SeamStatusCodec)`, a process lacking either seam, before `finalizeEntered` reads anything.
  Its callers return that error: `replayWeft` and `replayBolt` before any tag or branch move, and `readOriginEnded`, the origin reconcile's read, where `OriginJudge` has refused such a process first, so there it is a fail-loud wiring guard.
- `pushClassified` returns a `*fabriccore.Refusal` its side's retry returned as it stands, with no failed-push record and no mail, as an up-front seam refusal of a push leaves none: a record of class `other` would name re-running the push, which cannot succeed while the seam stays unset.
  The input that reaches it is a rejected records or board push, with zero machine names and no status codec installed, whose replay carries a local commit of a run origin has ended.

**Paths.** `runDirectorySlug` joins the anchor with `RunRecordPaths.RunDirRel(l, slug)` and `weftRunSlug` with `RunRecordPaths.RunsRootRel()`, in place of `shedrun.RunDirRel` and `shedrun.RunsRootRel`.
`replay.go` and `pull.go` drop their `internal/shedrun` imports, and `internal/fabricengine/doc.go`'s sentence that a replay's Finalize check still uses `internal/shedrun` or `internal/shedengine` becomes one saying it reads the status through the status codec's rows; its `# Required seams` section names the pull's up-front refusal beside the push's.

**Tests.**
`TestEndedRuns` (tier0, parallel) has rows: an ended run at the tip is done; a live run at the tip is not ended; a mismatched created stamp at the tip is not ended; an absent slug is returned absent; a history commit holding the run ended makes it done and one holding it live makes it removed; a history run with a mismatched stamp leaves it absent; an empty stamp matches every run.
`TestFinalizeEntered` (tier0, parallel) has rows for each branch of the two functions: a Finalize history row; Raddle-File current at done and at removed; Finalize current asking the parent; no row; the prime at done, at Land, at Worktree-Teardown in history, and at an earlier row.
Together they add about 0.05 seconds to a tier0 run.

D12 moves, each keeping its tier1 and spelling no bare side name:

- `TestRecordsReplay`'s `EndedSet` group moves whole to `TestEndedSetOnOrigin` (tier1, parallel) in `internal/boardengine`'s external tests, since its ended runs come from the board's run ledger.
  Each of its five rows sets up the ledger on origin through `internal/testkit/boardkit` from a second checkout, as today, and drives the read through the public `(*Bolt).Pull` on a board whose local commit touches the run, asserting whether that commit was set aside under its `set-aside/<slug>/` tag.
  The rows keep pinning the engine's git side: origin's ref and not the local tip is read (the pruned-after-fast-forward row), the ledger's history walk and the created-stamp match.
- The `Weft` subtests whose assertion is a Finalize verdict over a status file, the `finalizeRows` table among them, move to `TestReplayFinalizeCheck` (tier1, parallel) in `internal/shedengine`'s external tests, since the check's outcome rests on shed's codec (D13).
  Each row writes the pair's and the prime's status through shed's own writer, ends the run on origin's ledger through `boardkit`, and drives `(*Fabric).Pull` on a pair whose records side both machines moved, asserting whether the run's local commit was replayed or set aside.
  The rows cover the pair's status at the self run, the prime's status at the slug, the parent-holds-work read, and one more row: a pair status that does not decode counts as entered, so the commit is replayed.
- `TestReplayRefusesAnUnsuppliedCodec` (tier1, sequential) in `internal/shedengine`'s external tests reaches `withoutFinalizeEntered`'s and `pushClassified`'s new branches.
  It builds its hub first, then unsets the status codec through `fabricengine.SetStatusCodec(nil)` and puts it back before it returns, calling no `t.Parallel`.
  Its rows: `(*Bolt).Pull` over a local commit of a run origin's ledger ended returns the refusal naming `status_codec`, with no set-aside tag made and the board's tip unmoved; `(*Bolt).PushRecorded` rejected by origin over such a commit returns that refusal with no failed-push record written.
- `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` gains its pull row: with the run-records paths unset through `fabricengine.SetRunRecordPaths(nil)` and put back, `(*Fabric).Pull` returns the refusal naming `run_record_paths`, with both sides' heads unchanged and an empty mutation record.

`TestRecordsReplay` thereby loses its `EndedSet` group and its Finalize subtests; each moved subtest's new home is named in the change description.

**ImpactSummary:** the ended-set and Finalize rules move into the core; `Fabric.Pull` gains an up-front seam refusal, `pushClassified` passes a retry's seam refusal through unrecorded, one unexported signature gains an error for its three callers, and the ended-set and Finalize tests move to the board and shed modules.

**Commit:** 5: fabric: move the ended-set and Finalize rules into the core and read run records through the seams
