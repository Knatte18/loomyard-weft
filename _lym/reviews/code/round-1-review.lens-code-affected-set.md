```yaml
lens: code-affected-set
outcome: reported
```

Task: `code-affected-set` lens. I looked for what the diff's changes force outside the lines it touches.

**List: each change, the set found, and whether it is covered**

| Change | Set found | Covered? |
|---|---|---|
| `runQueueUpkeep` is now two direct calls; `queueUpkeep`, `upkeepBackstop`, `upkeepPrune` and `queueUpkeepOrder` are gone | Callers `finalize.go:547` and `finalize_mergedbeam.go:46`; comments at `finalize.go:546`, `doc.go:145` and `finalize_queue.go:2` | Yes. Both callers have the same signature and errors, and the comments still hold. |
| Deleted test files and functions | Go code, `pattern/`, guard lists and dated measurement records | Yes. Names remain only in generated or dated records. `docs/benchmarks/test-redundancy.md` is generated output and was already out of date. |
| Fixture trims in `landing_fixture_test.go`, including the dropped `deps.Shuttle` | Fixture users and the stand-in rows in `loom-landing.md` | No for the `shedfake.MergeShuttle` row (finding 3). The `recordingParentMerger` and resolver rows are correct. |
| Research outcomes | `docs/research/README.md`, `no-fake-other-modules.md`, `test-cut-fault-study.md` | Yes. The README and the two reports agree. |
| PATTERN entries | The record's constraints, lines 238–249 | Yes. It says the landing entries keep their meaning, and I found none that the diff makes stale. |
| Stencils, config keys, messages | None changed | Not applicable |
| Removed tests and rows | `Loosened-Check:` trailers and `summary.md` | No (findings 1, 2 and 4) |
| Hub flow named as replacement cover | `finalize_queue_integration_test.go`, `finalize_queue_batch_test.go`, `finalize_queue_bisect_test.go` | No for pre-verify (finding 1). Yes for the failure record's `LogPath`, checked at the end of the culprit phase. |

**Findings**

1. **MEDIUM, consistency: commit `a2ad9497b`, trailer for `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`.**
   - The trailer says "rows the hub flow reaches removed — the hub flow checks them over real git". For the pre-verify rows I found no such cover.
   - Pre-verify gates only while another live run holds the parent lock (`finalize_preverify.go:56-59`). None of the hub phases I read sets up another holder: `aRunLandsAlone`, `aBatchLandsItsRuns`, both bisect phases and the failed removal. A search of `finalize_queue*_test.go` for pre-verify also found nothing. I did not read the pull request phase in full.
   - Three removed rows therefore have no replacement there:
     - a failure fixed and gated again before the lock
     - a failure over a parent that moved during the gate
     - a run landed during the gate, which runs no fixer
   - `summary.md` does not list them as removed either.
   - Fix: restore the rows that guard a D2 risk, or list them in `summary.md` under "What is removed with nothing in its place" with the true reason.

2. **MEDIUM, consistency: commit `a2ad9497b`, trailers that leave out removed checks.** `summary.md` does not name these removals either.
   - `TestFixerRun_Outcomes` names only "session naming, log and kept-report assertions". The diff also removes these rows:
     - a fixed end
     - an escalate that spends no attempt
     - a dirty tree re-prompted with a turn left
     - the over-budget halt
     - the three remote moves that are not a push
     - a failed start that restores the attempt record and is marked transient
   - `TestFinalize_GateAndFixer` does not name these removals:
     - the moved-parent rows
     - the farm rows
     - operator acceptance moving the baseline
     - a rejection answered and then approved
     - clearing `FixReview`
     - the `EscalateStopPrefix` halt
   - `TestFinalizeVerify_FailureRecord` names only two rows. It also loses the `Kind` and `traceFailure` argument assertions (old file, lines 126 and 205–208), and `Tests` is now compared by length only (`finalize_verify_test.go:107`).
   - `TestRunAheadAlign` does not name the removed failed-start case, where the charge is taken back.
   - Fix: list the removals in `summary.md`, each with its cover or reason. The commits cannot be amended, so any corrected trailer goes on the follow-up commit.

3. **LOW, consistency: `docs/research/no-fake-other-modules/loom-landing.md:101`.**
   - The edited `shedfake.MergeShuttle` row now lists `finalize_*_test.go`, `autorun_test.go` and `premerge_test.go`. Only `finalize_integration_test.go:53-54` uses that stand-in.
   - The other files use `shedfake.RequireOutcome`, which is an assertion helper (for example `autorun_test.go:119`, `premerge_test.go:75`).
   - Before the diff the second user was `finalize_gate_test.go:119`, and this change removed that use.
   - Fix: list `finalize_integration_test.go` alone.

4. **LOW, consistency: commit `a2ad9497b`, trailer for `TestGuardedRows_PausedLockWaitHalts`.**
   - Its stated cause is that `TestFinalize_LockRecheckAndLanding` checks the lock is freed. That test drives no pause (`finalize_recheck_test.go:59-112`).
   - No remaining test in `internal/landingshed` names `PauseRequested` or `ErrPaused`, so the halt at `parentguard.go:114-119` has no direct test.
   - `summary.md` does say the paused-wait halt is removed with nothing in its place. Only the trailer is wrong.
   - Fix: give the true cause in the follow-up commit's trailer.

**Tool calls (5; no throwaway repository created)**
1. `loom-landing.md` rows, the head of `test-redundancy.md` and the test file list: the manifest had only the diff of the first and not the others.
2. Users of each stand-in, plus the fixture file: I needed the per-file users to check the rows. The fixture part repeated a file the manifest already lists.
3. Mentions of the changed test files across the repository, plus the commit trailers: I needed the wider search and the exact trailer text.
4. The record's documentation constraints, `MergeShuttle` users before and after, and remaining cover for pause, record fields and pre-verify: none of these was in the manifest. The same call also printed `summary.md`, the research doc diffs and the old `finalize_verify_test.go` assertions, which I ran as a separate command in that message.
5. The hub flow's batch and bisect phases, and the removed pre-verify rows: the manifest held only the shared fixture and two phases.
