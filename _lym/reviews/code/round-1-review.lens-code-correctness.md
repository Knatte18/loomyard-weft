```yaml
lens: code-correctness
outcome: reported
```

# code-correctness lens report

The lens owns the correctness of every function, branch and error path the diff adds or changes.

## Cases run

1. **`waitLandedOnOrigin`, tip already held.** The first read is true, so the wait returns with no push and no sleep. Correct.
2. **`waitLandedOnOrigin`, tip off origin, then held** (reads false, false, true). `PushLanded` runs once and sets the deadline. The wait checks the pause, sleeps, reads false (before the deadline), sleeps again, then reads true. Two sleeps. Correct.
3. **`waitLandedOnOrigin`, bound boundary.** The deadline is now plus 10m and each fake sleep is 5s. After 120 sleeps, `!Now().Before(deadline)` holds and the wait ends Stuck with the way forward. Correct.
4. **`waitLandedOnOrigin`, `PushLanded` error.** The wait ends Stuck with "ask for the push…" and never sleeps. Correct.
5. **`waitLandedOnOrigin`, read error on the first or a later read.** The wait ends Stuck with no retry. Correct as written.
6. **`waitLandedOnOrigin`, pause flag read error, or pause requested.** These give Stuck with "read the pause flag" or `pausedReason`, with `paused` set to true. `Call` routes `paused` to `p.pause`. Correct.
7. **`waitLandedOnOrigin`, ctx cancelled around the read or the sleep.** It returns `cancelErr`. Correct.
8. **`deploy`, `Landing()` error, empty `Deploy`, or parent not in `deploy_branches`.** These return early with no wait. Correct.
9. **`deploy`, first `RunDeploy` returns `err != nil` or `TimedOut`.** No retry, and the result is reported unchanged. Correct.
10. **`deploy`, exit code 1 with the tip held after the failure.** No retry, and it reports "exit code 1". Correct.
11. **`deploy`, exit code 1 with the post-failure read in error.** It logs a warning, does not retry, and reports "exit code 1". Correct.
12. **`deploy`, exit code 1 with the tip off origin.** It waits, then runs the deploy exactly once more and reports the second result through the same switch. Correct; there is no loop.
13. **`deploy`, exit code 1 with the tip off origin, then the second wait reaches the bound.** It returns the wait's reason. The first deploy's failure and log appear only in a log line; see finding 2.
14. **`Call` after the `pull`/`deploy` split.** `recordsStop` still flows from `pull` to the later notice. A deploy Stuck returns before the notice, as at the review base. Correct.
15. **`LandedOnOrigin` wiring with `SkipGit` or `SkipPush`.** It reads held. Correct.
16. **`LandedOnOrigin` wiring, `Open` error.** The error surfaces and the row ends Stuck. Correct.
17. **`HeadOnOrigin`, prime with no commits.** `CurrentSHA` returns `ErrNoCommits` and the row ends Stuck.
18. **`HeadOnOrigin`, tracking ref missing.** `merge-base` exits 128, so it returns an error and the row ends Stuck. Acceptable.
19. **`HeadOnOrigin` after the pusher's push.** `PushCommit` → `pushPlainWithRetry` → `recordLandedPush` writes the tracking ref (`internal/gitrepo/push.go:171`, `:178-186`), so the local read sees the push. Correct.
20. **`PushLanded`, ledger `Update` error.** It returns a wrapped error and the row ends Stuck. Correct.
21. **`PushLanded`, `Start` error.** `RestartPusher` logs it and does not fail; the wait then runs to its bound with the way forward. Acceptable.
22. **`recordFailure`, nil recorder.** It returns false and touches no file. Correct.
23. **`recordFailure`, failed run with a tier line.** It writes the record and returns true. Correct.
24. **`recordFailure`, failed run whose tier read fails.** `writeFailure` returns false, `clearFailure` removes the stale record, and it returns false. Correct.
25. **`recordFailure`, timeout, unjudged, budget-only or exit code below 0.** It clears the record. Correct as the board entry asks.
26. **`recordFailure`, pass.** It clears the record, and `checkResult` clears again on the pass. Harmless.
27. **`clearFailure`, no record on disk.** It depends on `RemoveLandingFailure` tolerating a missing file; that is the review-base behaviour at the existing pass path. Correct.
28. **`clearFailure`, removal error.** It is logged and the stale record stays; see finding 3.
29. **`spentGateOf`, empty `result.Log`.** It uses `singleLine(reason)`. In `failAsCulprit` the reason is "", which gives an empty log, the same as at the review base (`singleLine(result.Log)` of ""). Correct.
30. **`spentGateOf`, timed-out result.** `ranNoTest` is false and the old way forward stands. Correct.
31. **`spentGateOf`, unreadable log.** `ranNoTest` is false. Correct.
32. **`spentGateOf`, log with a failed tier line.** `ranNoTest` is false. Correct.
33. **`spentGateOf`, log with only a failed build line.** `FailedTier` matches the build pattern, so `failed` is true and `ranNoTest` is false. Correct.
34. **`spentGateOf`, log with a failed rerun of named tests.** The rerun runs through the gate and prints tier lines. Correct.
35. **`spentGateOf`, log of a gate that refused its config.** There are no summary lines, so `ranNoTest` is true. Correct.
36. **`spentGateOf`, failure from a lint step only.** This happens in a hub that declares no tier, or in a call that planned no tier. There are no tier or build lines, so `ranNoTest` is true, which is wrong; see finding 1.
37. **`causeAndWayForward`, both branches.** The texts are built correctly, and `haltReason` and `endSpent` compose `cause; fixer commits; way forward`. Correct.
38. **`judge`, spent path.** It no longer returns an error from the record read, and `outcome.spent` comes from the judged result. Correct.
39. **`haltSpent` and `align` signature change.** `gateResult` flows from `checkResult`. Correct.
40. **Finalize `gateAndFix` spent case and `runFixer` `fixerEndSpent`.** Both use the judged result or `outcome.spent`. Correct.
41. **Test fake `deployResults` indexing.** `deployedCommands` is appended before the index (`internal/battenshed/land_test.go:105`), so the index is at least 0. Correct.

## Findings

1. **MEDIUM, design, `internal/landingshed/fixerrun.go` (`spentGateOf`).** A gate call whose only failure is a lint step is called "failed before it ran any test", and the halt sends the reader after a config cause when the task branch needs the fix.
   - The test is `!failed && !tierRan`, and only tier and build summary lines count. A lint step prints neither: it is a failed run labelled `lint <name>`, recorded only in the failure report.
   - `internal/gatecli/doc.go:36` says "In a hub that declares no tier at all, a `--gate` call runs the key's lints and no tier". `internal/gatecli/doc.go:604-608` says lints run after the tiers, and a finding is a failed run labelled `lint <name>`.
   - A lint finding in such a call therefore halts with the wrong way forward. The detection should also require that the log holds no failure report listing a run (`gateslot.FailureReportHeader`, `internal/gateslot/runlog.go:473`).
   - Evidence: diff 004, lines 160-170 and 176-182.
2. **LOW, design, `internal/battenshed/land.go` (`deploy` retry).** The retried deploy writes to the same `logPath`, and `RunDeploy` opens it with `os.Create`, so the first failed deploy's output is truncated away.
   - If the second wait then ends Stuck, the reason does not mention that a deploy ran and failed. The first failure survives only in a Warn line.
   - Evidence: `internal/battencli/land.go:211` (`os.Create(logPath)`), and diff 002, lines 147-160.
3. **LOW, design, `internal/landingshed/verifygate.go` (`recordFailure` → `clearFailure`).** When the removal fails, it is only logged and the stale record stays on disk.
   - `failureRecordPath` still finds the stale record by `os.Stat`, and `judge` still hands it to the next fixer turn as "landing failure record: <path>". So the stale record can still be read as the current failure, by the fixer though no longer by the halt.
   - Evidence: `internal/landingshed/fixerrun.go:249-255` and `:443`, and `internal/landingshed/verifygate.go:159-168`.

## Tool calls

1. Grepped `internal/gitrepo/push.go` and `internal/fabricengine/pushclassified.go` push args: the manifest did not show whether a capped landing push updates the prime's tracking ref, which `HeadOnOrigin` reads.
2. Read the Pull wiring in `battencli/land.go` and the deploy fake's append order in `land_test.go`: the fake's indexing needed checking.
3. Read `internal/gitrepo/push.go:140-208` (`pushPlainWithRetry`, `recordLandedPush`, `PushCommit`): this confirms the tracking ref is written after a URL push.

I created no throwaway repositories.
