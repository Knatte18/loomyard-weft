```yaml
lens: code-affected-set
outcome: reported
```

Lens task: code-affected-set, covering what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **Three smoke rigs folded into one test.** `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` became `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`. The other two rigs became the step functions `checkGatedKindsRunOnTheHost` and `checkGitReachesTheHostThroughTheShim`.
   - Set: `pattern/PATTERN-strand-broker.md:112` and `pattern/PATTERN-tent-git-writes.md:221-224` now name the new test and steps. Covered.
   - A repo-wide grep finds the old names only in `docs/research/speed/**/*.tsv`. Those are measurement records, exempt under prose's measurement-report rule. Covered.
   - `internal/pattern/check_test.go` checks entry rule text, not the identifiers a background file names, so the step-function names trip no checker. Covered.
2. **`TheShimsFigures` dropped, with `shimFigureRuns`, `timedCommitScript`, `medianOfRuns` and `timedCommit`.**
   - Set: no remaining caller in `internal/creelcli`, the imports were pruned, and no doc quotes the figures (grep for shim median, "brokered … real git" and similar found nothing). Covered.
3. **`brokerPollTick` renamed to `smokePollTick` and moved to `smoke_helpers_test.go`.**
   - Set: `awaitCondition` (`smoke_broker_test.go:608`) and `awaitPane` (`smoke_helpers_test.go`) both use it, and `awaitPane`'s doc comment was updated. No doc names either constant. Covered.
   - `pattern/PATTERN-daemon-wakeups.md:3,14` limits unbounded waits, meaning loops with no deadline. `awaitPane` has the `smokePaneWindow` deadline, so the 200 ms tick does not fall under it. Covered.
4. **`brokerKeepWarmCap` cut from 5 s to 3 s.**
   - Set: the `KeepWarmFloorStamp` ldflag and the `keep_warm_cap` config in `newBrokerHub` (`smoke_broker_test.go:139,176`) both derive from the constant, and no doc quotes 5 s for it.
   - The `brokerLoadedCap` comment at `smoke_broker_test.go:60` says "passes 5 s under a loaded test run". That is an observed commit time, not the short cap's value, so the diff did not change its measured case. Covered.
5. **Precondition moves.** `approveHostGitPolicy` and `loadedCapFor` moved into the one top-level test, which now gives the loaded cap to the writer, Master and driver roles; `startBuiltDaemon` still runs at step 2.
   - Set: the doc comments of both step functions state the hub state they need. The git-shim step counts served operations as differences, because the log now holds earlier steps' lines (`smoke_broker_gitshim_test.go:22,85,110,182`). Covered.
6. **tier0 folds.** These are `TestGoClient`, `TestHubTenting`, `TestHookVerbDecisions` and the subtest added to `TestSlackBridge_RelayPostReady`.
   - Set: no caller, doc or pattern file names the old test names (repo-wide grep). File headers of `goclient_test.go` and `hookread_test.go` were updated; the `tenting_test.go` and `slackbridge_test.go` headers already describe the merged content. Covered.
7. **Commit messages and departures.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
   - Commit 2df4f40 says the shim figures "asserted nothing". `TheShimsFigures` did assert two things: that `command -v git` resolves the shim, and that the daemon served 20 commits.
   - The change description corrects this and names where both are still held: the first git-shim subtest's served-stage and served-commit difference, and the scratch-repository pass-through subtest. A commit message cannot be amended here, and the delivered text is right, so I raise no finding.
8. **Declared PATTERN changes.** The directive declares none, so there is nothing to check.

**Findings:** none.

**Tool calls:**
1. Grep of `pattern/`, `PATTERN.md`, `docs/` and the creelcli tests for the renamed files and constants, "once a second" and "5 s". The manifest held no search of rule documents and comments for these symbols and figures.
2. Grep of `internal/pattern/check_test.go` and `pattern/PATTERN-daemon-wakeups.md`. It checked whether the pattern checker validates identifiers in background files and what scope the wakeups rule has; neither was in context.

No throwaway repositories were created.
