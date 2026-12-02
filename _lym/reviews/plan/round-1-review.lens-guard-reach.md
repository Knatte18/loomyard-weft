```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal, branch and test row the cards add, I traced whether a real entry point can reach the state it guards.

**Per guard, reachable or not**
- Card 1, `statusCommitPathspec` kept entry when `HoldsFile(KeptDir)`: reachable once any kept copy is written.
- Card 1, `commitRunStatus` staging the kept directory: reachable through `recordHeldLanding` and `pushRecords` → `CommitStatus`.
- Card 1, `PathsOutsideRunRecords` kept entry: reachable. `battencli/wire.go:1006-1019` joins the paths `fab.Status()` returns onto the task worktree, so a kept file shows as a records-side path.
- Card 1, `.tmp-*` row in `TestPathsOutsideRunRecords`: the path is reachable as input, but the exclude line means `Status` never returns it, so the row pins a state the entry point never hands over. Harmless, so no finding.
- Card 1, exclude line at a nested anchor: reachable.
- Card 2, missing record reads as not found: reachable. Unknown key accepted: reachable.
- Card 3, seed when the live record is absent and a copy stands: reachable after an adopt or takeover.
- Card 3, refusal of a copy that does not decode: reachable with a damaged tracked copy.
- Card 3, unchanged sentinel after a seed returns the seeded record: reachable (seed on read, `MarkParentAskPosted` with nothing to change).
- Card 3, failed report copy fails the update: reachable (the test blocks the path with a directory).
- Card 3, live record present but a done ask's live report missing: **not guarded, and the state occurs** (F2).
- Card 4, `judge` copy before the timeout, dirty and report checks: reachable on every judged turn.
- Card 4, skip on unchanged modification time and size: reachable after a dirty re-prompt.
- Card 4, empty `KeptDir` or absent report: reachable.
- Card 4, `runFixReview` copy after the start-failure and run-error returns: reachable on approved, rejected, no-verdict and changed ends.
- Card 4, sequence allocation across a removed attempt record: reachable. The entry comes from the row (`fixerattempts.go:67-82`), not the record.
- Card 5, `settleLanding(sha)` only for a non-empty SHA: reachable. The scripted fakes default the SHA to "".
- Card 6, `FindLanding` ancestry, squash fallback, `LandingNoNetChange` and `LandingNotFound` branches: each reachable through its row.
- Card 7, `keepTaskTip` exception 1 (task tip is an ancestor of the parent): reachable on a retry or resume after a `--ff` merge-in onto a hand merge.
- Card 7, `keepTaskTip` exception 2 (`MergeCommit`, or `TaskHead` when up to date): reachable on the retry pass (`finalize.go:671`) and on resume.
- Card 7, `settleLanding` made set, record kept, and `FindLanding` fallback: each reachable.
- Card 7, `writeIndexRow` placement: reachable from all four landing sites. Handed-over and halted calls write none.
- Card 7, integration row "gate halt, then hand squash, then resume, lands through `landHeld`": **`landHeld` not reached** (F1).
- Card 7, integration row "protected refusal, hand merge, reset, then Finalize run again": **no real entry point re-runs Finalize** (F3).
- Card 9, extract refusals (cwd or an ancestor of it, symlink or non-directory, non-empty, missing parent, existing or symlinked sibling, foreign `--tag`, `--extract` without `--slug`, unknown slug): each reachable.
- Card 9, undecodable index row: reachable.
- Card 9, cancelled run whose Finalize is Stuck: reachable (`readLoomRecords` gives no reason, and the history holds no Done entry).

**Findings**

- **F1 — BLOCKING, consistency.** Location: `_lym/plan/07-finalize-index-row.md`, integration row "a merge-in whose gate (`recordingGate`) fails…".
  - Summary: the row claims the resume lands through `landHeld`, and it reorders the 2026-11-26 criterion (squash, then gate halt, then resume) on the claim that "a parent already holding the work runs no gate". The code disproves both.
  - A failing gate runs `runFixer`, and `keepOutOfBatches` gives the entry the failed outcome. The resume then acts `queueAlone`, never `queueLead`, so it goes through `mergeAndGate` and never reaches `landHeld`.
  - A held parent skips the gate only on the `leads` path. A failed outcome, `atOnce` or a fixer change sends a held parent through the merge-in and the gate. So the record's own order is reachable, and the card dropped it on a false premise.
  - Evidence: `internal/landingshed/finalize.go:1373`, `:1419-1420`, `:633-648`, `:685`; `internal/landingshed/finalize_queue.go:208-226`, `:111-128`.

- **F2 — MEDIUM, design.** Location: `_lym/plan/03-kept-parent-asks.md`, `keepParentAsks`.
  - Summary: the seed guards only a missing live record. `keepParentAsks` reads every done ask's live report on every update, with no branch for a live report that is missing while the record stands.
  - That state already occurs and is handled. The parent seat re-asks after a dropped report of a done ask, a row the shedadapters test drives through `ParentReviewFilesOf`, which card 3 makes set `Kept`.
  - With card 3 the re-ask's `RecordParentAsk` would fail and the round would stop, and the card's ImpactSummary says no caller changes.
  - Evidence: `internal/shedadapters/parentseat_test.go:82`, `:294-297`; `internal/burlerengine/parentreview.go:155-157`, `:204-212`.

- **F3 — BLOCKING, design.** Location: `_lym/plan/07-finalize-index-row.md`, `writeIndexRow` and integration row "a parent push refused as protected… then Finalize run again".
  - Summary: `writeIndexRow` runs before the parent push, so the row first names the local merge, and the records commit the landing holds carries that row.
  - A protected refusal does not fail the landing: `pushParent` reports Done. Its way forward is a hand pull request and `git reset --keep origin/&lt;parent&gt;`, with no `lym loom resume`.
  - No real entry point re-runs Finalize after that, so the row that reaches the archive tag still names the discarded local merge. The test row reaches the corrected row only by calling Finalize again by hand, and D5's protected-branch criterion is not met in a real run.
  - Evidence: `internal/landingshed/finalize.go:1197-1246`; `internal/fabricengine/pushclassified.go:610-618`.

Tool calls:
1. Grepped `landingshed` for `SetOutcome`, `keepOutOfBatches`, the `mergeParent` and `runFixer` callers, the tail of `gateAndFix`, the reads in `ParentCoverageGateEntry` and the `PathsOutsideRunRecords` callers, to trace the queue outcome after a gate failure and who reads the asks; the manifest held none of these.
2. Read `battencli/wire.go` (the dirty-path source) and `fabricengine/pushclassified.go` (the protected-push way forward), to check what feeds the run-records filter and what follows a protected refusal; neither was read before.
3. Read `burlerengine/parentreview_test.go:660-705` and `shedadapters/parentseat_test.go:280-315`, the existing rows that delete a live report, to see whether that state is one the code handles; not read before.

No throwaway repositories were created.
