```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each changed function and failure path for one concrete case. I made 8 tool calls, over the limit of 6.

## Cases run

| Function or branch | Case | Result |
|---|---|---|
| `runHostMergeStart`, `writeHostMerge`, `readGuards`/`readDirty` (host) | HEAD detached at an older commit, clean tree | **wrong (F1)** |
| same | HEAD on the own branch; fast-forward, clean, conflicted; a swap or index-write failure | correct |
| `ResetMoving` then `resetTo` | `index.lock` held after the ref moved | **wrong (F2)** |
| `ResetMoving` | held push or refs lock; lost lease; failed swap after the push; floor with a failed origin read | correct |
| `ResetInPlace` | symbolic HEAD, detached HEAD, soft mode | correct |
| `Repo.MergeTree`, tented | diverged commits, result tree used by a later `commit-tree` | **wrong (F3)** |
| `HostResetOwnBranch`, `remoteOnlyCommitsOf` | no origin branch; origin ahead; target off the branch | correct |
| `HostResetOwnBranch` | push skip set | **differs from the in-process reset (F4)** |
| `HostGit.Stage`, `copyIndex`, `replaceIndex` | empty pathspecs; lock held; failed write or rename; gitlink | correct |
| `HostGit.Commit`, `runHostMergeConclude` | stale tip; no `MERGE_HEAD`; `removeMergeState` failing after the commit (a later continue adopts it) | correct |
| `OpenHostGit`, `Close`, stage sweep | missing or unapproved policy; live holder | correct |
| `checkHostRecord`, `hostConcludeAnswer` | rewritten `warp_start`; foreign `warp_source`; missing `MERGE_HEAD` | correct |
| `RunWrapped`, `runAttempt`, `Repo.run` under a wrap | remote subcommand; exit 1; freeze refusal; wrapper env | correct |
| `pushCheckout`, `readSide`, records-only `PushPairAnchored` | named branch; detached records HEAD; rejected push | correct |
| `AuditForksNoFollow`, `LoadStateNoFollow`, `SaveStateNoFollow`, `runActiveNoFollow` | missing file or directory; planted link | correct |
| `wrappedGit`, `reset`/`resetTented`/`ResetForTent` | refusal envelope; empty answer; non-report-head target | correct |
| strandbroker admission and live-run join; `runBrokeredFabricMerge`; `tentedCodeStoreRefusal`; `runMergeStepTented`; `tentConfinement`; `InCodeStore` | empty or unknown step, escaping path, missing git data, host error | correct |

## Findings

**F1. BLOCKING, design. `internal/fabricengine/hostmerge.go` (`runHostMergeStart`, `writeHostMerge`): a tented `merge-in` with a stale HEAD silently reverts own-branch commits in the merge commit.**
- **Cause:** the dirt check compares the index with whatever HEAD names (`readDirty` → `pairDirtyReasonThrough`), while `readGuards` sets `Detached=false` and the merge uses `ReadTreeMove(own.Tip, …)`. Git's two-tree move keeps an index entry wherever `own.Tip` and the target agree.
- **Scenario:** the session runs `git checkout <older commit>` (the tree reads clean) and then `lym fabric merge-in`. A clean merge concludes in the same run from that index, so later own-branch work is undone on the own branch.
- **Confirmed** in a throwaway repository: status was empty and `read-tree -m -u` returned 0. The merged tree had `own.txt=a2`, but the tree written from the index had `a1`.
- **Fast-forward case:** the branch moves and the old content stays staged against it.
- **Untested:** the `ADetachedHeadStillMergesOntoTheOwnBranch` subtest in `broadhostmerge_linux_test.go` detaches at the own tip only.
- **Fix:** judge dirt against `own.Tip`, or refuse unless HEAD resolves to it.

**F2. MEDIUM, design. `internal/fabricengine/hostgit.go` (`ResetMoving`): a failed index or worktree reset leaves the branch (and origin) moved, and a re-run does not converge.**
- **Cause:** `moveOwnRef` runs before `resetTo`, and nothing takes or checks `index.lock` first. A lock held by the session makes `read-tree --reset -u` fail.
- **Misreport:** `internal/webstercli/reset.go` then says it "moved the remote task branch but not the checkout", though the local branch moved too. With no origin branch or with push skip set, it says the reset was "refused".
- **Stuck state:** `state.json` is not saved. A re-run has HEAD at the target with the old content in the index and worktree, so `PlanReset`'s dirty check (`internal/websterengine/reset.go:258`) refuses every such file outside the run's own transcript writes.
- **Fix:** hold `index.lock` across the swap and reset, or move the ref back when the reset fails, and report what actually moved.

**F3. MEDIUM, design. `internal/gitrepo/merge.go:346` (`MergeTree`): the tented private object directory breaks `BuildLandingChain`.**
- **Cause:** `internal/fabricengine/landingchain.go:69` passes the `MergeTree` result to `f.code.WriteCommitTree`. In a tent, the tree and any merged blobs are deleted before `MergeTree` returns.
- **Scenario:** any link whose merged tree does not already exist in the store (a diverged parent, or the second link of a queue batch) makes `commit-tree` fail. A local landing inside a tent is a path `PATTERN-tent-exits` says still lands.
- **Reach:** the caller is `internal/loomcli/landingdeps.go:250`. I did not trace whether every Finalize that reaches it can run tented.
- **Fix:** keep the private directory out of callers that build on the tree (or keep it alive across the commit), or refuse the chain in a tent.

**F4. LOW, design. `internal/fabricengine/hostreset.go` (`HostResetOwnBranch`): the host reset ignores push skip when reading origin.**
- It always runs `ls-remote` and fetch, so under push skip an unreachable or ahead origin refuses the reset.
- The in-process `moveRemoteTaskBranch` passes `opts.SkipPush` to `DecideRemoteReset`, and D10 says to refuse "as `moveRemoteTaskBranch` refuses today". I inferred the skip behaviour from that call; I did not read `DecideRemoteReset`.

## Tool calls (8)
1. `gitexec.go` start branches and `push.go` primitives: the manifest had the diff hunks only.
2. `MergeTree` result consumers: the manifest listed the callers, not their bodies.
3. `claudeengine` `projects` directory paths: needed to judge the no-follow audit, and they were not read.
4. `git init` of the throwaway repository for F1.
5. The `read-tree` check, removal of the repository, and the `BuildLandingChain` callers.
6. `accountenv.go` and `accountregistry.go` link grep: same audit question.
7. `linkSharedEntries` body.
8. `sharedAccountEntries` list: `projects` is not shared, so no finding.

I created one throwaway repository, `.scratch/gitcheck-code-correctness`, and removed it.
