```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the range `77ef2fb2f..HEAD`.

**No findings.** HEAD equals `50a312b15` (the first parent of `77ef2fb2f`) apart from comment text in three files, so no executable line is new to the repository. I traced the restored code by reading and ran no tests.

**Functions and branches traced**

| Function or branch | Case run | Correct |
|---|---|---|
| `Repo.Pull` | run error; exit 128; exit 0. The comment change leaves the statement alone. | yes |
| `Repo.Fetch` | plain fetch with origin unset; no refspec under `refs/remotes/`; transport failure on the prune run | yes |
| `resolvePushDestination` | empty remote with no upstream gives `origin` and sets the upstream; unconfigured remote is used as a URL and records nothing | yes |
| `recordPush`, `moveTrackingRef` | nothing to record; empty sha on an absent ref; ref already at a descendant with `keepNewer`; `IsAncestor` failure | yes |
| `endOwnedBeforeSession` | survivors with and without `RefuseWhenBusy`; other error; worktree gone; lock read fails; lock held | yes |
| `EndSession`, `waitQuiet` | gone; checks skipped; zero `QuietWait` still probes once, then refuses or ends the driver | yes |
| `RemovePair`, `clearStray` | `gone` or `landed` read fails, so the claim is left alone; removal error skips the drops; stray kept or pair not found | yes |
| `settleBoardClaim` | entry not found; batten read fails; batten running but its process gone | yes |
| `driverChecksSkipped`, `settledForSessionDown`, `registeredBattenAlive`, `probeQuiet` | nil claim status; failed reads; parked with batten alive; retiring driver strand | yes |
| `refuseAnchorChange`, `refuseForeignOwner`, `refuseUnfinishedRun` | no owner; target equals the upstream marker; prime worktree; failed reads | yes |
| `moveAnchor` failure branches | record unreadable, standing or absent; finish error with no record becomes a push error | yes |
| `remover.run`, `settleGonePair` | gone worktree; reconcile and local read fail before the teardown; `--remote` dropped on a local removal; settle fails | yes |
| `removeVerdict`, `stoppedRemoveRefusal` | unreachable origin; no entry; stopped by its own gone branch; shared busy branch | yes |
| `archiveTagNamespaceAt`, `createTagAt` | no `.git`; bare common directory; unreadable records layout; tag at the tip or elsewhere | yes |
| `resolvePathOwnership`, `resolvePairWarpCheckout`, branch ownership checks | undeclared kind; detached HEAD; empty branch; unreadable primary branch; checked-out branch. Every failed read refuses. | yes |
| `PairComplete`, `CodeWorktrees`, `ReadConfigChanges`, `emptiedDirs`, `writeIgnoreFilesAt` | missing sibling; other stat error; prunable entry; root-level file; symlinked ignore file | yes |
| `hostGitFloor`, `runHostCommit`, `runHostReset`, `runHostRecordsPull` | no parent branch; empty commit; target at own tip; no upstream; diverged | yes |
| `PushRescue`, `rescuedBranch`, tent routes | lock not taken; push rejected; transport failure; detach marker standing; unset worktree variable | yes |
| `Finalize.Call`, `mergeUnlocked`, `landUnderLock` | nil queue; fixer pass back; GitHub merge once; merge-in-required retried once; dirty parent | yes |
| `syncParent`, `pushParent` | work already held; push skipped; ahead by owed tips; unknown relation; `headErr` set | yes |
| `gateAndFix`, `judgeFixerChange`, `endSpent`, `haltReviewCapped` | empty `Baseline`; `Baseline` at HEAD; spent attempts; review rejected, changed or out of rounds; record write fails | yes |
| `landPrefix`, `bisectBatch`, `failAsCulprit` | leader not at its entry head; parent moved; move error clears the mark; no passing prefix | yes |
| `joinQueue`, `landHeld`, `ownLandingCommit`, `keepOutOfBatches`, `mergeNeedsSession` | nil queue; mode read fails; no landing found; entry with an outcome | yes |

**Not traced line by line**
- My filtered view of the `landingshed` diff ended at the start of `parentguard.go`. I did not trace `parentguard.go`, `verifygate.go`, `prreview.go`, `fixerrun.go`, `fixreview.go`, `stuck.go`, `premerge.go`, `aheadalign.go` or the other `finalize_*.go` files.
- In `pairteardown`, I did not trace `cancel.go`, `runread.go`, `originseams.go`, `removal.go`, `followup.go` or `sandboxclear.go`.
- For all of these I rely on the tree being identical to `50a312b15`, and on `go build` and `go vet` passing on the seven packages the parent named.

**Tool calls (6)**
1. `pull.go`, `pushdestination.go` and the diffs of four `pairteardown` files: the context held only fragments of them.
2. The diff of `fabricengine`, `anchor.go`, `remove.go` and `ownerarchive.go`: the context held only its stat.
3. The restored side of six `landingshed` files: the context held only their stat.
4. The saved output of call 1, which was cut off when printed.
5. The saved output of call 2, for the same reason.
6. The saved output of call 3, for the same reason.

I created no throwaway repository.
