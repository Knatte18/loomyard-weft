```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changed signatures, outputs and behaviours force outside the lines it touches.

**Per change: the affected set, and whether the diff covers it**

1. **New signatures taking `*RepoHandles`** (`OriginParentHoldsTaskWork`, `ParentHoldsTaskWork`, `OriginRunStatus`, `OriginRunRecordsFile`, `OriginCodeTip`, `FetchedTaskBranchOnOrigin`, `originParkMark`, `hubRunReader`).
   - Callers: battencli `cancelcmd.go`, `codetipsettle.go`, `wire.go`; loomcli `landingdeps.go`, `prepush.go`; runpusher `parentseams.go`; pairteardown `runread.go`, `parkmark.go`; fabriccli `requiredseams_integration_test.go`. All are converted.
   - A grep for the old call shapes finds only the same-named dependency fields in battenshed and landingshed, which are separate symbols.
   - Covered.
2. **`RepoHandles` keeps go-git handles across reads.**
   - `pattern/PATTERN-gitrepo-client-boundary.md:42-48`: stale pack indexes are already handled inside `readGoGit`.
   - `NewRunListing` callers (`battencli/dobbyreads.go:168`, `:387`) build one listing per call.
   - Covered.
3. **`RemoveResult` gains `OwnBranch`, `OwnBranchKeptReason` and four new step names.**
   - Readers: pairteardown passes `RemoveResult` through whole (`pattern/PATTERN-pair-remote.md:124`).
   - fabriccli's `removeFields` (`internal/fabriccli/fabric.go:1079-1124`) builds the `lym fabric remove` envelope by hand. It maps `Steps`, so the new step names reach it, but never `OwnBranch` or `OwnBranchKeptReason`.
   - Tests: `removefields_test.go` has no row for the new keys.
   - Docs: `fabric.go:190-194` help text, the Remove section of `fabriccli/doc.go:75-86`, `docs/overview.md:619-623`.
   - **Not covered** (findings 1 and 3).
4. **`TeardownJob.Then` (JSON key `then`).**
   - Readers: the teardown child (`runRemoteTeardown`), `dropPairRecords` and `teardownFailures`, all converted.
   - `PendingTeardownOf` (`internal/fabriccore/teardownjob.go:190-196`) copies only the top-level job.
   - No markdown doc or spec names the job's fields.
   - **Partly covered** (finding 2).
5. **`Produced.RemoteThen`.** Writer is `runners.go` `finishTeardownHold`, reader is `remove.go:191`. Covered.
6. **`ParentAheadFacts.OtherLandings` and `OtherRunLandings`.** The writer is `fabricengine/handover.go` and the reader is `fabriccore` `handOverParent`. No doc names them. Covered.
7. **Comment change "The origin steps are the teardown child's"** (`verbresults.go`). It matches the new four-step set. Covered.
8. **Commit messages and departures.** No `Pattern-Departure:` or `Loosened-Check:` trailers. The rubric declares no PATTERN changes, so none are owed.

**Findings**

1. **MEDIUM**, design, `internal/fabriccli/fabric.go:1079-1124` (`removeFields`).
   - `lym fabric remove` never shows `own_branch` or `own_branch_kept_reason`.
   - So an own code branch kept by the unlanded-work gate leaves no reason in the command's output.
   - The change description claims `RemoveResult` reports both. Only the struct carries them; the envelope drops them.
   - Evidence: `fabric.go:1079-1124` maps each field by hand and skips both. `verbresults.go` (diff) adds the JSON fields. `PATTERN-pair-remote.md:124` says pairteardown passes `RemoveResult` through whole, so `removeFields` is the only place they would be emitted.
   - Fix: add both keys to `removeFields`, each only when non-empty as `code_branch_kept_reason` is, plus a row in `TestRemoveFields`.
2. **LOW**, consistency, `internal/fabriccore/teardownjob.go:190-196` (`PendingTeardownOf`).
   - The pending-teardown record leaves out the follow-up job.
   - So its comment, "keeps the tips job tagged locally", is no longer true: the follow-up's `WeftTip` tag is not recorded.
   - The listed way forward for an unfinished hand-off names a hand push of the main tip only.
   - Evidence: `teardownjob.go:190-196`; `pendingteardown.go:166-171` reads only `record.WeftTip`.
   - A re-run still pushes the slug's owed archive tags (`teardownchild.go` `owedTags` returns every local archive tag of the slug), so no data is lost.
3. **LOW**, consistency, `internal/fabriccli/doc.go:75-86` and the remove help text at `internal/fabriccli/fabric.go:190-194`.
   - The Remove documentation does not say that a pair left on another slug's branch also loses the slug's own branches, nor name the new envelope keys.
   - The doc lists every other remove outcome and key, so this one is now incomplete.

Throwaway repositories created: none.

Tool calls:
1. Grep for readers of the remove step and kept-reason keys, and for unconverted callers of the changed fabric functions: the manifest had no CLI or doc readers of `RemoveResult`.
2. Read `fabric.go` help text and `removeFields`, `fabriccli/doc.go` Remove section, `docs/overview.md` remove lines and the head of `removefields_test.go`: the envelope mapping was not in context.
3. Read `PendingTeardownOf` and `PendingWayForward`, and checked for docs naming `TeardownJob`: the pending-record mapping was not in context.
4. Read `PATTERN-gitrepo-client-boundary.md` (go-git handle section) and `PATTERN-pair-remote.md` remove lines: needed to judge `RepoHandles` caching and the `RemoveResult` pass-through rule.
