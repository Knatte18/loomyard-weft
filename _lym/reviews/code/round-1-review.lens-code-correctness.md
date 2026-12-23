```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code this diff changes. No production Go file changed, so I traced the changed test code.

## Cases run

**`finalize_integration_test.go`**

| Function or step | Case | Result |
|---|---|---|
| `realHubDeps` | `FinalizeFixAttempts` left at zero | Correct: a failing gate reads as attempts spent and starts no fixer. |
| `gateWith` | A second gate on the same tree | Correct: each call gets a fresh `VerifyDir`, so no earlier pass skips the run. |
| `callRealFinalize`, `requireRealDone`, `requireStuckAndParentUnmoved` | An error, a wrong outcome, a moved parent | Correct: each fails the test. |
| `recordLandings` | No record, and an up-to-date landing | Correct: a missing record reads as zero, and the caller checks for an empty commit. |
| `requireConfigNotice` | No notice | Correct: it stops before indexing. |
| `requirePresence` | A missing path, and a stat failure of another kind | Correct for a missing path. Any other `Lstat` failure also reads as absent, which cannot arise in these temp directories. |
| `stepSquashesAResolvedConflict` | No conflict session starts | Correct: it takes the length branch and does not index. |
| `stepLandsOnce` | The second call finds an empty diff against the parent's own head | Correct: `RecordLandedCommit` keeps the earlier `EmptyDiff` for the same commit, so `want` holds. |
| `stepLandsUnsquashedWithPushesOff` | `ApplyLocalPattern` fails | Correct: Done, with the error in the notice. |
| `stepRefusesDirtAndTheGate`, failing gate | The log holds a tier 0 summary line with exit 1 and no failure report | Correct: no rerun, not read as an outage, and it ends as `HaltFixerSpent`. |
| `stepRefusesDirtAndTheGate`, dirtying gate | Exit 0 with `stray.txt` left behind | Correct: refused "after the verify", and the file is removed afterwards. |
| `stepRefusesAnUnsyncedParent` | Ahead with no owed-landing read wired, then diverged | Correct: both are refused in `syncParent`. The diverged call has already merged the upstream commit into the task, and the reset undoes it. |
| `stepGatesTheMovedParent` | The first move at the second fetching read, the second move before the parent-side merge | Correct: two gate runs, and the landed tree is the second one. If the locked merge missed `moved.txt`, the gate exits 1 with no error envelope. That is a plain Stuck, not a retry loop. |
| `stepRemovesIgnoredLeftovers`, landing | A task with no change of its own | Correct: the base file is gone and `EmptyDiff` is true. |
| `stepRemovesIgnoredLeftovers`, resume | A stop for a reason other than the injected one | Correct: the stop itself is checked only as `err == nil`. If the merge never happened, no directory was emptied, `proj/bin/x` stays and the last check fails. |
| `TestFinalize_OverRealHub` loop | A failing step | Correct: later steps do not run. |

**`landing_fixture_test.go`**

| Function | Case | Result |
|---|---|---|
| `recordingParentMerger` | Empty `results`, zero `midMerge` | Correct: an empty result, and `CodeDirtyPaths` clean. No remaining test needs dirty paths from it. |
| `scriptedResolver` | More calls than results | Correct: clamped to the last. An empty list would panic, but no caller passes one. |
| `tipRecordingResolver`, `countingResolver` | Nil `local`, nil `onMerge` | Correct. |
| `fakeVerifyTree`, `newGateFixture`, `fixedGateTiers` | Nil maps, an unknown gate | Correct. |

**Reduced narrow tests**

| Test | Case | Result |
|---|---|---|
| `newOwnerRun`, `ownerRun.handOver`, `requireOwnerHalt` | `configure` wraps the default reconcile | Correct: the default is set before `configure` runs. |
| `TestFinalize_OwnerChecks`, error rows | A transient mark of the wrong class | Not correct: see finding 1. |
| `TestFinalize_LockFirstAndFastForward` | Mid-merge on an equal parent, a refused fast-forward on a behind one | Correct: one merge-in, no parent merge, lock free. |
| `TestFinalize_LockFreePassMergesTheUpstreamTipOfAnAheadParent` | The owed read turns false on the second call | Correct: merges `u0`, then refuses. |
| `TestFinalize_LockFreePassStops` | Nil `wantTips` against no merges | Correct. |
| `TestFinalize_LandCheck`, `TestPreMerge_ClearsOwnParkedMergeIn`, `TestFinalize_StuckReasons`, `TestParentMergeTip` | Empty want lists, nil report, zero state | Correct. |

## Findings

1. **LOW, `consistency`**, `internal/landingshed/finalize_owner_test.go`, the error rows of `TestFinalize_OwnerChecks`
   - Summary: the transient check now accepts any class.
     It reads `shedengine.TransientOf(err) == ""`, where the base compared with `TransientGitTransport`.
     A wrong class on the owner read after the merge, or on an origin lost under the lock, now passes.
   - Evidence: `finalize_owner.go:697` and `finalize_owner.go:806` both mark `TransientGitTransport`.
     The `Loosened-Check:` line for this test in `1732e06e8` names the adopt-command rows and the resume subtest, not this assertion.
     `TestLocalLanding_FlowOverOneHub` (`landlocally_integration_test.go`) asserts the class only for an origin that is unreachable from the start.
   - Fix: compare with `shedengine.TransientGitTransport` again in the existing rows.

2. **NIT, `design`**, `internal/landingshed/landing_fixture_test.go:507`, `:544`, `:559`, `:590`
   - Summary: the new shared file carries fixture code that nothing uses.
     No test sets `resultByCommand`, so its branch in `verify` never runs.
     `closureCalls` is counted and never read, and `gateBaseCall` has no user.
   - Evidence: a search of the package at the base and at HEAD finds only their definitions and that one branch.
     All three were already unused in `verifygate_test.go` before the move.
   - Fix: delete the three.

I found no wrong result, swallowed error or inconsistent state in the flow's seven steps.
I ran no tests, so this rests on reading alone.

## Tool calls

1. `landing_fixture_test.go` and the added lines of the land and autorun tests: their full text was no longer in my context, only a summary.
2. `shedrun/landed.go`, `fabricengine/leftovers.go` and the `gitkit` commit helpers: one hop beyond the manifest, needed for the idempotent landing and the resume.
3. `gateslot` summary-line readers, `gateStop`, `gateAlone`, `settleLanding` and `landsMergeIn`: not in the manifest, needed for the failing gate.
4. `finalize_outage.go` and `failedWithNoFailingRun`: not in the manifest, needed to rule out a retry loop when a gate prints no tier line.
5. A search of fixture symbols at the base and at HEAD: the summary said the base had not been checked.

I created no throwaway repository and changed no file.
