```yaml
lens: code-affected-set
outcome: reported
```

Task: find everything the diff's changes force outside its own lines, and check whether each is still right.

**List: per change, the set found**

1. `spentFixerSeats` is deleted, with its `seatengine` and `shuttleengine` imports.
   - Covered: a search of the repository outside `_lym` finds no reference left.
   - Covered: `docs/research/no-fake-other-modules/loom-landing.md` never listed the type, so no inventory row goes stale.
   - Covered: the comment claiming an exception to the rule is gone from `aFailedBatchBisects`.
2. `queueHub.deps` now sets `FinalizeFixAttempts = 0` and drops the fixer model, the fixer timeout and the fake seats.
   - Callers that end Done on a passing gate, so they read no fixer setting on that path:
     - `aRunLandsAlone`
     - `aFailedEntryRemovalKeepsDone`
     - `aBatchLandsItsRuns`, both the leader and the member
     - `aPullRequestLandingKeepsItsIndexRow`
     - All are covered. In `gateAndFix`, `spent` is now true at 0 turns, but a passed gate goes to `judgeFixerChange` either way, because `FixReview` is empty (`finalize.go:1047-1050`).
   - The first bisect phase: the leader is not the culprit, so `failAsCulprit` is not reached. Covered.
   - The culprit phase: `failAsCulprit` merges the base, records the failure, then ends through `endSpent` with `LandingStopPrefix` (`finalize_batch.go:580-599`). `requireLandingStop` still matches. Covered.
   - Production config refuses 0 (`config.go:292`, `config_test.go:172`). The test sets the struct directly, so no reader breaks. Covered.
   - The doc comment of `deps` matches the new behaviour. Covered.
3. The phase is renamed to `ACulpritLeaderLandsNothingAndStopsOverTheChainBase`.
   - Covered: no filter, doc or baseline outside the file names the old or new name.
4. The assertions on `first`, `base` and the gate runs changed.
   - `recordedLines`, `detachedRuns` and `rev` keep their contracts and their other callers. Covered.
   - The commit's trailer does not cover every changed assertion. Not covered; see the finding.
5. Rule documents.
   - `PATTERN-test-stand-ins`: the diff removes a barred stand-in and adds none. `shedfake.MergeShuttle` stood before and has an inventory row for its kit's use. Covered.
   - `PATTERN-test-speed`: no test or subtest is added. Covered.
   - No PATTERN change is declared, no stencil is touched, and there is no `Pattern-Departure:` trailer. Nothing to check.
   - The production comments on a culprit going to its fixer (`finalize_batch.go:508`, `575`) still describe production. Covered.

**Findings**

1. **LOW, `consistency`**, `internal/loomcli/finalize_queue_bisect_test.go:93`, with the trailer of commit `717dad672`.
   - Summary: the merge-record assertion lost its independent expected value, and the `Loosened-Check:` trailer does not name that.
   - Before, `base` was `q.primeHead()`, the parent's real head read when the fixer started. It is now `q.rev(first + "^1")`, read from the chain commit itself.
   - `leadBatch` passes one `base` value to both `BuildChain` and, through `bisectBatch`, to `failAsCulprit` (`finalize_batch.go:427`, `435`, `484`, `563`, `581`). A leader that read a stale parent head would therefore give matching values on both sides, and the assertion would pass. The old one would have failed.
   - The trailer names only the dropped check that the fixer seats ran.
   - Fix: take `base` from `q.primeHead()` after the stop, since nothing landed, or assert that `first^1` equals it. That restores the old strength and needs no trailer change.

**Tool calls (3)**

1. A repository-wide search for the old names, plus the research inventory's `loomcli` table. My context held only a narrower search and a few inventory rows. The name search failed on a pathspec error; the inventory part worked.
2. The importers of `seatengine` and `shuttleengine` in the `loomcli` tests, the production readers of `Config.Fixer`, and the file's recent history. My context lacked these.
3. The name search again without the bad pathspec, plus docs and comments that mention the attempts key or a culprit going to its fixer. The first attempt had failed.

I created no throwaway repository.
