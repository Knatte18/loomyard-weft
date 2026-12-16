```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the amendment (`afd9d64`), covering the changed `checkGatedKindsRunOnTheHost` and steps 3–4 of the broker flow.

**List: each function or branch, the case I ran, and whether it is correct**

- **`checkGatedKindsRunOnTheHost` setup:** the dropped `records` and `recordPath` were read only by the removed abort-to-another-start subtest. `writer`, `other`, `gitDir`, `continueMerge` and `resolveAndContinue` all still have users, and the package builds and passes in tier2. Correct.
- **`ACleanMergeConcludesInTheSameRun`, now the first subtest:** I ran it on a fresh task pair forked from `beam`, with one new commit on the parent and one on the own branch. The tented merge-in commits a merge, and `requireMergeCommit` checks the parents `before` and the parent's tip. The removed fast-forward subtest only advanced both tips, so the clean merge still starts from a valid divergent state. Correct.
- **`AConflictIsStagedAndContinued`:** I ran it with both sides changing `conflict.txt` from the clean-merge tip. The conflict, the continue refusal that lists `unresolved`, the unmerged entries for stages 2 and 3, the markers and `MERGE_HEAD` all hold. Resolve and continue then makes the merge commit. Correct and unchanged.
- **`AnAbortRestoresTheStart`:** the inlined `diverge` writes the same commits as before ("parent two" and "own two"). Before is the own tip, and the conflicting merge-in exits 1. The abort through `requireStep` must exit 0, then the test checks a clean status with the tip back at before. The removed record tampering also removed its restore, so no record is left rewritten on a failure path. The failure branch: a nonzero abort exits through `t.Fatalf`, and the next subtest then starts mid-merge, as the old flow also did. Correct.
- **`AStrandThatIsNotTheWriterRefuses`:** it now follows the abort, not the removed HEAD-switch subtest, whose deferred `symbolic-ref` restore is gone too. `before` is read from a clean own branch, and the refusal and unchanged run count are asserted as before. Correct.
- **Master reset block:** `checkout`, `branch`, `head`, `master`, `bystander`, `reset` and `originTip` are all still used by the two remaining subtests. The removed subtests' deferred force-push and `symbolic-ref` restores are gone together with the changes they undid. `MasterResetsOriginAndTheTaskBranch` checks the local branch and origin at `head`. `AResetFromASessionOtherThanMasterRefuses` checks the refusal and the unchanged state. Correct.
- **Smoke flow step 3 (`smoke_broker_test.go`):** removing the live join by id leaves `run` defined from `runOf(listing, firstOutput)`. Step 3's second start still asserts that a cap exit names `run.ID`, and step 4 still joins `run.ID` after the runner is killed. No variable or step order depends on the removed call. Correct.
- **Doc comment on the flow:** "joined by its output files, found ended by a join of its id when its runner dies" matches steps 3 and 4 as the diff leaves them. Correct.
- **`brokerKeepWarmCap` comment:** this edit is text only, with no code path. Not applicable.

**Findings:** none.

**Tool calls**
1. Read `internal/creelcli/smoke_broker_hostruns_test.go` lines 214–370. My context held only the diff hunks of `checkGatedKindsRunOnTheHost`, not the whole function after the amendment, which I needed to check that every remaining variable has a user and the subtests run in a valid order.

I created no throwaway repositories.
